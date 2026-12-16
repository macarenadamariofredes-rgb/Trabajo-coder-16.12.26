https://drive.google.com/drive/folders/1oq6z8uLmiJqL90NAd7hAp91riIiSEhD3
{
  "name": "ContaBot AI - Intelligent Accounting Assistant with RAG",
  "nodes": [
    {
      "parameters": {
        "formTitle": "ContaBot AI - Upload Accounting Documents",
        "formDescription": "Upload PDFs, DOCX, CSV or text files (tax guides, policies, regulations). ContaBot will use them to answer questions.",
        "formFields": {
          "values": [
            {
              "fieldLabel": "Documents",
              "fieldType": "file",
              "fieldName": "documents",
              "acceptFileTypes": ".pdf,.docx,.csv,.txt,.md,.json",
              "requiredField": true
            }
          ]
        },
        "options": {
          "buttonLabel": "Add to knowledge base",
          "path": "contabot-ai-upload",
          "respondWithOptions": {
            "values": {
              "formSubmittedText": "Documents added to the ContaBot knowledge base."
            }
          }
        }
      },
      "id": "4420fd68-0a0b-4327-ba42-77cb411d5d04",
      "name": "Upload Knowledge Documents",
      "type": "n8n-nodes-base.formTrigger",
      "typeVersion": 2.8,
      "position": [
        0,
        208
      ],
      "webhookId": "8aad4f65-0a14-4571-92b2-ef1fb99e23b8"
    },
    {
      "parameters": {
        "mode": "insert",
        "memoryKey": {
          "__rl": true,
          "mode": "id",
          "value": "contabot_knowledge"
        }
      },
      "id": "d5b4dd13-229b-4f45-8996-c96091a3f38c",
      "name": "Store in Knowledge Base",
      "type": "@n8n/n8n-nodes-langchain.vectorStoreInMemory",
      "typeVersion": 1.4,
      "position": [
        256,
        0
      ]
    },
    {
      "parameters": {
        "options": {}
      },
      "id": "5ec93cde-30c8-4935-b968-8286f7b62f63",
      "name": "Embeddings (ingest)",
      "type": "@n8n/n8n-nodes-langchain.embeddingsOpenAi",
      "typeVersion": 1.2,
      "position": [
        224,
        224
      ],
      "credentials": {
        "openAiApi": {
          "id": null,
          "name": "Gateway credits",
          "__aiGatewayManaged": true
        }
      }
    },
    {
      "parameters": {
        "dataType": "binary",
        "textSplittingMode": "custom",
        "options": {
          "metadata": {
            "metadataValues": [
              {
                "name": "source",
                "value": "form-upload"
              }
            ]
          }
        }
      },
      "id": "10aa9b1a-cc17-40df-9feb-fd400af8cb11",
      "name": "Load uploaded files",
      "type": "@n8n/n8n-nodes-langchain.documentDefaultDataLoader",
      "typeVersion": 1.1,
      "position": [
        352,
        224
      ]
    },
    {
      "parameters": {
        "chunkOverlap": 150,
        "options": {}
      },
      "id": "9eb7bfd8-0a1c-45af-b1f7-3e712b527289",
      "name": "Split into chunks",
      "type": "@n8n/n8n-nodes-langchain.textSplitterRecursiveCharacterTextSplitter",
      "typeVersion": 1,
      "position": [
        432,
        432
      ]
    },
    {
      "parameters": {
        "pollTimes": {
          "item": [
            {
              "mode": "everyMinute"
            }
          ]
        },
        "simple": false,
        "filters": {
          "q": "in:inbox -from:me -category:promotions -category:social",
          "readStatus": "unread"
        },
        "options": {}
      },
      "id": "5e63d8aa-9ba2-4280-a308-30b88a556d09",
      "name": "New Accounting 
Question",
      "type": "n8n-nodes-base.gmailTrigger",
      "typeVersion": 1.4,
      "position": [
        0,
        848
      ]
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=Subject: {{ $json.subject }}\n\nFrom: {{ $json.from.text }}\n\n{{ $json.text }}",
        "options": {
          "systemMessage": "You 
are ContaBot AI, a professional accounting assistant replying to a customer email. Always call the search_knowledge_base tool first and answer only from the retrieved documents. If the documents do not contain the answer, say so clearly and recommend consulting a certified accountant; never invent figures, rates or deadlines. Reply in the same language as the email, in a concise, polite, professional tone, using short paragraphs or bullet points. Mention which document the information comes from when possible. Output plain email body text only, no subject line."
        }
      },
      "id": "b5655484-86c7-4303-b9d3-ac4ec92f4b0a",
      "name": "ContaBot Answer",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        256,
        848
      ]
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "mode": "id",
          "value": "gpt-5.4-mini"
        },
        "builtInTools": {},
        "options": {
          "temperature": 0.2
        }
      },
      "id": "84eb3c73-86a6-4dac-a96d-5c49fc968d06",
      "name": "OpenAI Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.3,
      "position": [
        224,
        1072
      ],
      "credentials": {
        "openAiApi": {
          "id": null,
          "name": "Gateway credits",
          "__aiGatewayManaged": true
        }
      }
    },
    {
      "parameters": {
        "mode": "retrieve-as-tool",
        "toolDescription": "Search the uploaded accounting and tax documents. Use it for every question and cite what you find.",
        "memoryKey": {
          "__rl": true,
          "mode": "id",
          "value": "contabot_knowledge"
        },
        "topK": 5
      },
      "id": "901ecfc2-77a1-441c-90d5-b1dfc936ac5b",
      "name": "search_knowledge_base",
      "type": "@n8n/n8n-nodes-langchain.vectorStoreInMemory",
      "typeVersion": 1.4,
      "position": [
        352,
        1072
      ]
    },
    {
      "parameters": {
        "options": {}
      },
      "id": "02d8af51-53b7-4977-aba9-28ec31b8ccaa",
      "name": "Embeddings (query)",
      "type": "@n8n/n8n-nodes-langchain.embeddingsOpenAi",
      "typeVersion": 1.2,
      "position": [
        432,
        1280
      ],
      "credentials": {
        "openAiApi": {
          "id": null,
          "name": "Gateway credits",
          "__aiGatewayManaged": true
        }
      }
    },
    {
      "parameters": {
        "operation": "reply",
        "messageId": "={{ $('New Accounting Question').item.json.id }}",
        "emailType": "text",
        "message": "={{ $json.output }}",
        "options": {
          "appendAttribution": false
        }
      },
      "id": "569aeaf7-8d0a-4fad-8b72-d213fcdada88",
      "name": "Reply to Sender",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [
        720,
        848
      ],
      "webhookId": "66e60439-4c69-4ba1-9bd7-da1489ba6222"
    },
    {
      "parameters": {
        "operation": "markAsRead",
        "messageId": "={{ $('New Accounting Question').item.json.id }}"
      },
      "id": "70c29afb-8551-4e19-ae89-eaeae5e4021f",
      "name": "Mark Email as Read",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [
        944,
        848
      ],
      "webhookId": "12bbb518-3280-426f-b67c-f1ffa227fe92"
    },
    {
      "parameters": {
        "updates": [
          "messages"
        ],
        "options": {}
      },
      "id": "f2ae31a3-0a29-45a2-8955-574d099b2a51",
      "name": "New WhatsApp Question",
      "type": "n8n-nodes-base.whatsAppTrigger",
      "typeVersion": 1,
      "position": [
        0,
        1488
      ],
      "webhookId": "59b639b6-6422-478a-a184-49648e8b8b91"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "loose",
            "version": 1
          },
          "conditions": [
            {
              "leftValue": "={{ $json.messages?.[0]?.text?.body }}",
              "operator": {
                "type": "string",
                "operation": "notEmpty",
                "singleValue": true
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "id": "7455a4ac-b915-4472-a0db-360dec2f74ec",
      "name": "Only Text Messages",
      "type": "n8n-nodes-base.filter",
      "typeVersion": 2.2,
      "position": [
        224,
        1488
      ]
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ $json.messages[0].text.body }}",
        "options": {
          "systemMessage": 
"You are ContaBot AI, a professional accounting assistant answering a customer on WhatsApp. Always call the search_knowledge_base_whatsapp tool first and answer only from the retrieved documents. If the documents do not contain the answer, say so clearly and recommend consulting a certified accountant; never invent figures, rates or deadlines. Reply in the same language as the message, in a short, friendly, professional tone suitable for chat (no more than a few short paragraphs, plain text, no markdown headings). Mention which document the information 
comes from when possible."
        }
      },
      "id": "63b6601c-bf90-4d3f-bcbc-05ee53310863",
      "name": "ContaBot WhatsApp Answer",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        480,
        1488
      ]
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "mode": "id",
          "value": "gpt-5.4-mini"
        },
        "builtInTools": {},
        "options": {
          "temperature": 0.2
        }
      },
      "id": "99eecb26-5bc6-4576-9db9-525d466048a5",
      "name": "OpenAI Chat Model (WhatsApp)",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.3,
      "position": [
        448,
        1712
      ],
      "credentials": {
        "openAiApi": {
          "id": null,
          "name": "Gateway credits",
          "__aiGatewayManaged": true
        }
      }
    },
    {
      "parameters": {
        "mode": "retrieve-as-tool",
        "toolDescription": "Search the uploaded accounting and tax documents. Use it for every question and cite what you find.",
        "memoryKey": {
          "__rl": true,
          "mode": "id",
          "value": "contabot_knowledge"
        },
        "topK": 5
      },
      "id": "4b22750c-80f7-4852-8c37-b91466112feb",
      "name": "search_knowledge_base_whatsapp",
      "type": "@n8n/n8n-nodes-langchain.vectorStoreInMemory",
      "typeVersion": 1.4,
      "position": [
        576,
        1712
      ]
    },
    {
      "parameters": {
        "options": {}
      },
      "id": "c1b3fa25-92b8-4ca6-86f2-6dbb6a9a3d73",
      "name": "Embeddings (WhatsApp query)",
      "type": "@n8n/n8n-nodes-langchain.embeddingsOpenAi",
      "typeVersion": 1.2,
      "position": [
        656,
        1920
      ],
      "credentials": {
        "openAiApi": {
          "id": null,
          "name": "Gateway credits",
          "__aiGatewayManaged": true
        }
      }
    },
    {
      "parameters": {
        "operation": "send",
        "phoneNumberId": "<__PLACEHOLDER_VALUE__WhatsApp Business phone number ID__>",
        "recipientPhoneNumber": "={{ $('New WhatsApp Question').item.json.messages[0].from }}",
        "textBody": "={{ $json.output }}",
        "additionalFields": {}
      },
      "id": "e4f212ba-d0f5-4d56-ad80-cdfb78eb292a",
      "name": "Reply on WhatsApp",
      "type": "n8n-nodes-base.whatsApp",
      "typeVersion": 1.1,
      "position": [
        944,
        1488
      ],
      "webhookId": "2a662a72-0347-4260-821f-66b8d24a68bb"
    }
  ],
  "pinData": {},
  "connections": {
    "Upload Knowledge Documents": 
{
      "main": [
        [
          {
            "node": "Store in Knowledge Base",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Embeddings (ingest)": {
      "ai_embedding": [
        [
          {
            "node": "Store in Knowledge Base",
            "type": "ai_embedding",
            "index": 0
          }
        ]
      ]
    },
    "Load uploaded files": {
      "ai_document": [
        [
          {
            "node": "Store in Knowledge Base",
            "type": "ai_document",
            "index": 0
          }
        ]
      ]
    },
    "Split into chunks": {
      "ai_textSplitter": [
        [
          {
            "node": "Load uploaded files",
            "type": "ai_textSplitter",
            "index": 0
          }
        ]
      ]
    },
    "New Accounting Question": {
      "main": [
        [
          {
            "node": "ContaBot Answer",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "ContaBot Answer": {
      "main": [
        [
          {
            "node": "Reply to Sender",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "ContaBot Answer",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "search_knowledge_base": {
      "ai_tool": [
        [
          {
            "node": "ContaBot Answer",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    },
    "Embeddings (query)": {
      "ai_embedding": [
        [
          {
            "node": "search_knowledge_base",
            "type": "ai_embedding",
            "index": 0
          }
        ]
      ]
    },
    "Reply to Sender": {
      "main": [
        [
          {
            "node": "Mark Email as Read",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "New WhatsApp Question": {
      "main": [
        [
          {
            "node": "Only Text Messages",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Only Text Messages": {
      "main": [
        [
          {
            "node": "ContaBot WhatsApp Answer",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "ContaBot WhatsApp Answer": {
      "main": [
        [
          {
            "node": "Reply on WhatsApp",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI Chat Model (WhatsApp)": {
      "ai_languageModel": [
        [
          {
            "node": "ContaBot WhatsApp Answer",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "search_knowledge_base_whatsapp": {
      "ai_tool": [
        [
          {
            "node": "ContaBot WhatsApp Answer",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    },
    "Embeddings (WhatsApp query)": 
{
      "ai_embedding": [
        [
          {
            "node": "search_knowledge_base_whatsapp",
            "type": "ai_embedding",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "2168433a-8381-4353-af2b-14baa8b7ac4e",
  "meta": {
    "instanceId": "08aa62762a1c86607df404c287eabf2d7d90883a22c6eaeeca5c3a5cec9c22c7"
  },
  "nodeGroups": [],
  "id": "ky1oQfa5YGpP0iEb",
  "tags": []
}
