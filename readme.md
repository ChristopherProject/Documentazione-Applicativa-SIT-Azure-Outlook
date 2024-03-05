# Documentazione dell'integrazione con Azure Outlook

## Introduzione
Questo documento fornisce istruzioni dettagliate sull'integrazione dell'applicazione con il servizio di Azure Outlook per leggere e inviare email. È necessario seguire attentamente i passaggi descritti di seguito per configurare correttamente l'applicazione e ottenere le autorizzazioni necessarie.

## Requisiti preliminari
Prima di iniziare, assicurati di soddisfare i seguenti requisiti:
- Possedere un account Azure e accesso al portale di Azure.
- Avere un'applicazione registrata in Azure Active Directory (AAD).
- Generare un client secret per l'applicazione.
- Abilitare le autorizzazioni necessarie per l'applicazione, inclusa l'accesso ai servizi di Outlook.

## Configurazione dell'applicazione in Azure
1. Accedi al [portale di Azure](https://portal.azure.com/).
2. Seleziona la tua directory di Azure Active Directory.
3. Naviga fino alla sezione "App registration" (Registrazione app) e aggiungi una nuova applicazione, se non ne hai già una.
4. Assicurati di configurare correttamente i permessi per l'applicazione. È necessario abilitare l'accesso ai servizi di Outlook e altre autorizzazioni necessarie per leggere e inviare email.
5. Genera un client secret per l'applicazione e assicurati di memorizzarlo in un luogo sicuro.
6. Copia anche i valori clientId e tenant (NOTA: Il tenant non è altro che il dominio nella tua organizzazione in sostanza un uid di essa)

## Configurazione dell'applicazione
Una volta completata la configurazione nell'Azure portal, è necessario configurare l'applicazione per utilizzare le credenziali e le autorizzazioni appropriate.

### Passaggi per la configurazione:
1. Assicurati di avere accesso al client ID e al client secret generati durante la registrazione dell'applicazione in Azure.
2. Utilizza le credenziali dell'applicazione per autenticarti e ottenere l'accesso ai servizi di Outlook.
3. Implementa la logica dell'applicazione per leggere e inviare email utilizzando le API di Azure Outlook.

## Esempi di codice
Di seguito sono riportati alcuni esempi di codice per illustrare come utilizzare le API di Azure Outlook nell'applicazione.

### Autenticazione dell'applicazione:
```curl
curl --location 'https://login.microsoftonline.com/{YOUR_TENANT_ID}/oauth2/v2.0/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'client_id={YOUR_CLIENT_ID}' \
--data-urlencode 'scope=https://graph.microsoft.com/.default' \
--data-urlencode 'client_secret={YOUR_CLIENT_SECRET} \
--data-urlencode 'grant_type=client_credentials'
```
NOTA: Questa chiamata ritornerà un json simile a questo:

```json
{
    "token_type": "Bearer",
    "expires_in": 3599,
    "ext_expires_in": 3599,
    "access_token": "eyJ0eXAiOiJKV1QiLCJub25jZSI6IjAwTTdkRXkxdUE5eHFseHVST0xnRXJLclp2cG42TE5KV0c5Wl9HaHRhZmsiLCJhbGciOiJSUzI1NiIsIng1dCI6ImtXYmthYTZxczh3c1RuQndpaU5ZT2hIYm5BdyIsImtpZCI6ImtXYmthYTZxczh3c1RuQndpaU5ZT2hIYm5BdyJ9.eyJhdWQiOiJodHRwczovL2dyYXBoLm1pY3Jvc29mdC5jb20iLCJpc3MiOiJodHRwczovL3N0cy53aW5kb3dzLm5ldC84ODg5NTFkMC0yNzc3LTQ0YTEtOWQzYi0yNmM4M2IzMTQ5MGYvIiwiaWF0IjoxNzA4NDM0NzYxLCJuYmYiOjE3MDg0MzQ3NjEsImV4cCI6MTcwODQzODY2MSwiYWlvIjoiRTJOZ1lFaWFYSjkrc2xxL3ZPWHRqN2ozNjd6dUFRQT0iLCJhcHBfZGlzcGxheW5hbWUiOiJncmFwaGVtYWlsYXBwIiwiYXBwaWQiOiJlYmE1OTI1Yy04N2NjLTQ1ODgtYmUyMS03ODU0ODdmNTljMzgiLCJhcHBpZGFjciI6IjEiLCJpZHAiOiJodHRwczovL3N0cy53aW5kb3dzLm5ldC84ODg5NTFkMC0yNzc3LTQ0YTEtOWQzYi0yNmM4M2IzMTQ5MGYvIiwiaWR0eXAiOiJhcHAiLCJvaWQiOiI0M2NhODgyYS0xMWQxLTQ2NWItOTNjMi0wMDUzMTI5NGUyYjUiLCJyaCI6IjAuQVRrQTBGR0ppSGNub1VTZE95YklPekZKRHdNQUFBQUFBQUFBd0FBQUFBQUFBQUE1QUFBLiIsInJvbGVzIjpbIk1haWwuUmVhZFdyaXRlIiwiTWFpbC5SZWFkIiwiTWFpbC5TZW5kIl0sInN1YiI6IjQzY2E4ODJhLTExZDEtNDY1Yi05M2MyLTAwNTMxMjk0ZTJiNSIsInRlbmFudF9yZWdpb25fc2NvcGUiOiJFVSIsInRpZCI6Ijg4ODk1MWQwLTI3NzctNDRhMS05ZDNiLTI2YzgzYjMxNDkwZiIsInV0aSI6IkV4MmlRbEwyZ2tXdV9MS2tsWXczQUEiLCJ2ZXIiOiIxLjAiLCJ3aWRzIjpbIjA5OTdhMWQwLTBkMWQtNGFjYi1iNDA4LWQ1Y2E3MzEyMWU5MCJdLCJ4bXNfdGNkdCI6MTU0ODI4NzI2MSwieG1zX3RkYnIiOiJFVSJ9.kKjReTwFBGuBDoxv96CXs7qiyB8i1-exNFOvq0NSA7MH7IjD877bedQUitNBUmjfowdfVT-3iqh9Okq1RTywQxGWLlTplGSA-HWeiM2NDR27z12TKUvMpJCkM1isjkfYfoFTcifqwmCEtO94yyIMtbAxScsCjs_aMTvvS_DWJZ_sQIzUFpnva3vy8Q0HfcjrAeWerqblWNYablMo6SMebFveRn_-6Di3n5VBCQTOmYsrf3LlKFU8tP3N_gA9Z38hVH1nQ7qzeudgkhlbRTkyG9VAb6egxutb9-k9rBHz4b38jIVq0B8ZJw7LKOoVoSU2uc6lgfjWaY4coz-eHDVkgQ"
}
```

### Come mandare una mail
```curl
curl --location 'https://graph.microsoft.com/v1.0/users/{SENDER_EMAIL_ADDRESS}/sendMail' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {YOUR_ACCESS_TOKEN_JWT}' \
--data-raw '{
  "message": {
    "subject": "{MAIL_SUBJECT}",
    "body": {
      "contentType": "Text",
      "content": "{MAIL_CONTENT}"
    },
    "toRecipients": [
      {
        "emailAddress": {
          "address": "{RECIVER_EMAIL_ADDRESS}"
        }
      }
    ]
  },
  "saveToSentItems": "false"
}'
```
Quest EndPoint ritornerà un codice 202 se la mail viene mandata correttamente
NOTA: il body di questa richiesta sarà vuoto e solo in caso di errori conterrà eventuali messaggi


### Come leggere i messaggi di un utente
```curl
curl --location 'https://graph.microsoft.com/v1.0/users/{YOUR_TARGET_EMAIL_ADDRESS}/messages' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {YOUR_ACCESS_TOKEN_JWT}'
```

Quest EndPoint ritornerà un array json contentente tutti i messaggi del utente, come da esempio sottostante:

```json
{
    "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users('job%40sit-web.it')/messages",
    "value": [
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtm2\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEKAAAGu-CdwT8kRqVxPazNnEi9AATCCs8gAAA=",
            "createdDateTime": "2024-02-20T13:45:21Z",
            "lastModifiedDateTime": "2024-02-20T13:53:14Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtm2",
            "categories": [],
            "receivedDateTime": "2024-02-20T13:45:21Z",
            "sentDateTime": "2024-02-20T13:45:19Z",
            "hasAttachments": false,
            "internetMessageId": "<DB4P250MB100823A6CE4B61E6DC79F12B9D502@DB4P250MB1008.EURP250.PROD.OUTLOOK.COM>",
            "subject": "EUREKA",
            "bodyPreview": "un piccolo passo per l'uomo un grande passo per l'umanità.",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBCgAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQANFw03PjWHlMo5MrCjw0UV4=",
            "conversationIndex": "AQHaZAML0XDTc+NYeUyjkysKPDRRXg==",
            "isDeliveryReceiptRequested": false,
            "isReadReceiptRequested": false,
            "isRead": true,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEKAAAGu%2FCdwT8kRqVxPazNnEi9AATCCs8gAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "text",
                "content": "un piccolo passo per l'uomo un grande passo per l'umanità."
            },
            "sender": {
                "emailAddress": {
                    "name": "job sit",
                    "address": "job@sit-web.it"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "job sit",
                    "address": "job@sit-web.it"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtm7\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEKAAAGu-CdwT8kRqVxPazNnEi9AATCCs8hAAA=",
            "createdDateTime": "2024-02-20T13:09:25Z",
            "lastModifiedDateTime": "2024-02-20T13:53:14Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtm7",
            "categories": [],
            "receivedDateTime": "2024-02-20T13:09:25Z",
            "sentDateTime": "2024-02-20T13:09:22Z",
            "hasAttachments": false,
            "internetMessageId": "<PAXP250MB0517811D69985A3E2DCE75A3C8502@PAXP250MB0517.EURP250.PROD.OUTLOOK.COM>",
            "subject": "EUREKA",
            "bodyPreview": "un piccolo passo per l'uomo un grande passo per l'umanità.",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBCgAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAOCqR0dIe5BIi0ZmpC8s96A=",
            "conversationIndex": "AQHaY/4F4KpHR0h7kEiLRmakLyz3oA==",
            "isDeliveryReceiptRequested": false,
            "isReadReceiptRequested": false,
            "isRead": true,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEKAAAGu%2FCdwT8kRqVxPazNnEi9AATCCs8hAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "text",
                "content": "un piccolo passo per l'uomo un grande passo per l'umanità."
            },
            "sender": {
                "emailAddress": {
                    "name": "Roberto Parco",
                    "address": "roberto.parco@sit-web.it"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "Roberto Parco",
                    "address": "roberto.parco@sit-web.it"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtnC\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEKAAAGu-CdwT8kRqVxPazNnEi9AATCCs8iAAA=",
            "createdDateTime": "2024-02-20T13:08:50Z",
            "lastModifiedDateTime": "2024-02-20T13:53:16Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtnC",
            "categories": [],
            "receivedDateTime": "2024-02-20T13:08:50Z",
            "sentDateTime": "2024-02-20T13:08:49Z",
            "hasAttachments": false,
            "internetMessageId": "<DB4P250MB100869798424075AAFAEB7AA9D502@DB4P250MB1008.EURP250.PROD.OUTLOOK.COM>",
            "subject": "EUREKA",
            "bodyPreview": "un piccolo passo per l'uomo un grande passo per l'umanità.",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBCgAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAHLlFXuUcgVPofBY4zuPIJo=",
            "conversationIndex": "AQHaY/3ycuUVe5RyBU+h8FjjO48gmg==",
            "isDeliveryReceiptRequested": false,
            "isReadReceiptRequested": false,
            "isRead": true,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEKAAAGu%2FCdwT8kRqVxPazNnEi9AATCCs8iAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "text",
                "content": "un piccolo passo per l'uomo un grande passo per l'umanità."
            },
            "sender": {
                "emailAddress": {
                    "name": "job sit",
                    "address": "job@sit-web.it"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "job sit",
                    "address": "job@sit-web.it"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtW/\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEMAAAGu-CdwT8kRqVxPazNnEi9AATCCjCOAAA=",
            "createdDateTime": "2024-02-20T13:08:25Z",
            "lastModifiedDateTime": "2024-02-20T13:08:26Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAtW/",
            "categories": [],
            "receivedDateTime": "2024-02-20T13:08:25Z",
            "sentDateTime": "2024-02-20T13:08:23Z",
            "hasAttachments": false,
            "internetMessageId": "<DB4P250MB10080161357415C98CB597209D502@DB4P250MB1008.EURP250.PROD.OUTLOOK.COM>",
            "subject": "EUREKA",
            "bodyPreview": "un piccolo passo per l'uomo un grande passo per l'umanità.",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBDAAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQADu_-hp6Eo5MjXUxiyX8KFw=",
            "conversationIndex": "AQHaY/3iO77+GnoSjkyNdTGLJfwoXA==",
            "isDeliveryReceiptRequested": false,
            "isReadReceiptRequested": false,
            "isRead": true,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEMAAAGu%2FCdwT8kRqVxPazNnEi9AATCCjCOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "text",
                "content": "un piccolo passo per l'uomo un grande passo per l'umanità."
            },
            "sender": {
                "emailAddress": {
                    "name": "job sit",
                    "address": "job@sit-web.it"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "job sit",
                    "address": "job@sit-web.it"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAqEE\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEMAAAGu-CdwT8kRqVxPazNnEi9AATCCjCNAAA=",
            "createdDateTime": "2024-02-19T12:31:54Z",
            "lastModifiedDateTime": "2024-02-19T12:37:13Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAAqEE",
            "categories": [],
            "receivedDateTime": "2024-02-19T12:31:54Z",
            "sentDateTime": "2024-02-19T12:31:48Z",
            "hasAttachments": true,
            "internetMessageId": "<20240219123148.7ABF614239@mail1.bakeca.it>",
            "subject": "Antonio Liuzzi ha risposto al tuo annuncio su Bakeca.it:  Responsabile Digital Marketing e Comunicazione",
            "bodyPreview": "Se non visualizzi correttamente questa mail clicca qui.\r\n\r\n\r\n\r\n\r\n\r\nCiao job@sit-web.it,\r\nQualcuno ha risposto al tuo annuncio su Bakeca.it!\r\n\r\nResponsabile Digital Marketing e Comunicazione\r\n\r\nLa risposta contiene un allegato, puoi scaricarlo sul tuo comp",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBDAAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAKBa5ty6wERIlcAWNdKE-Zo=",
            "conversationIndex": "AQHaYy+eoFrm3LrAREiVwBY10oT9mg==",
            "isDeliveryReceiptRequested": null,
            "isReadReceiptRequested": false,
            "isRead": false,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEMAAAGu%2FCdwT8kRqVxPazNnEi9AATCCjCNAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "html",
                "content": "<html><head>\r\n<meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\"><meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\"><meta name=\"robots\" content=\"NOINDEX, NOFOLLOW\"><style>\r\n<!--\r\ntable\r\n\t{border-collapse:collapse}\r\nimg\r\n\t{border:0}\r\n*\r\n\t{}\r\n.imgFulllogoPartner\r\n\t{max-width:205px;\r\n\tfloat:right}\r\n.partnerMotto\r\n\t{color:#000;\r\n\tfont-size:15px;\r\n\tfont-weight:unset;\r\n\tfloat:left;\r\n\tpadding-top:15px;\r\n\ttext-align:center}\r\n@media (max-width: 768px) {\r\ntable[id=wrapper]\r\n\t{width:95%!important;\r\n\tborder:0!important}\r\ntable[id=wrapper] img\r\n\t{border:0}\r\ntable[id=wrapper] .imgFull\r\n\t{width:100%!important;\r\n\tmax-width:auto!important;\r\n\theight:auto!important;\r\n\tdisplay:block!important}\r\ntable[id=wrapper] .hidearea\r\n\t{width:0!important;\r\n\tdisplay:none!important}\r\ntable[id=wrapper] .vedi\r\n\t{width:12px!important}\r\ntable[id=wrapper] .altura30\r\n\t{height:30px!important}\r\ntable[id=wrapper] .altura10\r\n\t{height:10px!important}\r\ntable[id=wrapper] .altura5\r\n\t{height:5px!important}\r\ntable[id=wrapper] .ancho10\r\n\t{width:5px!important}\r\ntable[id=wrapper] .ancho15\r\n\t{width:70%!important}\r\ntable[id=wrapper] .margleft\r\n\t{width:10%!important}\r\ntable[id=wrapper] .naranja\r\n\t{width:173px!important}\r\ntable[id=wrapper] .anuncios\r\n\t{width:200px!important}\r\ntable[id=wrapper] .ancho30\r\n\t{width:150px!important}\r\ntable[id=wrapper] .ancho75\r\n\t{width:75%!important}\r\ntable[id=wrapper] .ancho5\r\n\t{width:5%!important}\r\ntable[id=wrapper] .borde5\r\n\t{width:5%!important;\r\n\theight:1px!important}\r\ntable[id=wrapper] .borde15\r\n\t{width:15%!important;\r\n\theight:1px!important}\r\ntable[id=wrapper] .altura5\r\n\t{height:5px!important;\r\n\twidth:5px!important}\r\ntable[id=wrapper] .padbot\r\n\t{padding-bottom:35px!important}\r\ntable[id=wrapper] .paddings\r\n\t{padding-left:15px!important;\r\n\tpadding-right:15px!important}\r\ntable[class=devicewidth]\r\n\t{width:100%!important;\r\n\ttext-align:center!important;\r\n\theight:auto!important}\r\ntable[id=wrapper] .margright\r\n\t{width:35px!important}\r\n\r\n\t}\r\n@media (max-width: 479px) {\r\ntable[id=wrapper]\r\n\t{width:95%!important;\r\n\tborder:0!important}\r\ntable[id=wrapper] img\r\n\t{border:0}\r\ntable[id=wrapper] .imgFull\r\n\t{width:100%!important;\r\n\tmax-width:auto!important;\r\n\theight:auto!important;\r\n\tdisplay:block!important}\r\ntable[id=wrapper] .imgFulllogo\r\n\t{width:100%!important;\r\n\tmax-width:auto!important;\r\n\theight:auto!important;\r\n\tdisplay:block!important}\r\ntable[id=wrapper] .imgFix\r\n\t{width:95px!important;\r\n\theight:72px!important;\r\n\tdisplay:block!important}\r\ntable[id=wrapper] .hidearea\r\n\t{width:0!important;\r\n\tdisplay:none!important}\r\ntable[id=wrapper] .text12\r\n\t{font-size:12px!important;\r\n\tletter-spacing:0px!important}\r\ntable[id=wrapper] .text10\r\n\t{font-size:10px!important;\r\n\tletter-spacing:0px!important}\r\ntable[id=wrapper] .altura30\r\n\t{height:30px!important}\r\ntable[id=wrapper] .altura10\r\n\t{height:10px!important}\r\ntable[id=wrapper] .altura5\r\n\t{height:5px!important}\r\ntable[id=wrapper] .ancho10\r\n\t{width:5px!important}\r\ntable[id=wrapper] .margleft\r\n\t{width:10%!important}\r\ntable[id=wrapper] .ancho15\r\n\t{width:50%!important}\r\ntable[id=wrapper] .ancho30\r\n\t{width:30px!important}\r\ntable[id=wrapper] .ancho75\r\n\t{width:75%!important}\r\ntable[id=wrapper] .ancho5\r\n\t{width:5%!important}\r\ntable[id=wrapper] .borde5\r\n\t{width:5%!important;\r\n\theight:1px!important}\r\ntable[id=wrapper] .borde15\r\n\t{width:15%!important;\r\n\theight:1px!important}\r\ntable[id=wrapper] .altura5\r\n\t{height:5px!important;\r\n\twidth:5px!important}\r\ntable[id=wrapper] .ancho\r\n\t{width:25%!important}\r\ntable[id=wrapper] .padbot\r\n\t{padding-bottom:35px!important}\r\ntable[id=wrapper] .paddings\r\n\t{padding-left:15px!important;\r\n\tpadding-right:35px!important}\r\ntable[class=devicewidth]\r\n\t{width:100%!important;\r\n\ttext-align:center!important;\r\n\theight:auto!important}\r\ntable[id=wrapper] .naranja\r\n\t{width:auto!important}\r\ntable[id=wrapper] .anuncios\r\n\t{width:auto!important}\r\ntable[id=wrapper] .vedi\r\n\t{width:auto!important}\r\ntable[id=wrapper] .marg80\r\n\t{width:25px!important}\r\ntable[id=wrapper] .margright\r\n\t{width:35px!important}\r\n.imgFulllogoPartner\r\n\t{max-width:none}\r\n.partnerMotto\r\n\t{float:none;\r\n\tpadding:0}\r\n.logoSection td, .partnerMotto\r\n\t{display:block}\r\n\r\n\t}\r\n-->\r\n</style><style type=\"text/css\">\r\n<!--\r\n.ReadMsgBody\r\n\t{width:100%}\r\n.ExternalClass\r\n\t{width:100%}\r\n-->\r\n</style></head><body align=\"center\" style=\"background:#ffffff; margin:0; padding:0\"><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\" width=\"100%\" align=\"center\"><tbody><tr><td align=\"left\" valign=\"top\" id=\"bodyCell\"><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\" id=\"wrapper\" style=\"max-width:600px!important; margin:0 auto!important\"><tbody><tr><td align=\"center\" style=\"background-color:#ffffff; color:#000000; font-family:Arial,Helvetica,sans-serif; font-size:11px; padding:8px\">Se non visualizzi correttamente questa mail <a href=\"https://www.bakeca.it/email/comunicazioni/render-comunicazione/id/141598385/k/b977eac3de4a3af6b47584d25e29931e\" style=\"color:#ff8500; text-decoration:none\">clicca qui</a>. </td></tr><tr><td class=\"imgFull\" bgcolor=\"#ffffff\" align=\"center\" style=\"color:#000001; font-size:14px; text-align:center; font-family:Arial,Helvetica,sans-serif\"><a href=\"https://www.bakeca.it/\" target=\"_blank\" style=\"color:#000001; font-size:14px; text-align:center; font-family:Arial,Helvetica,sans-serif\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_line.jpg\" height=\"1\" width=\"100%\" class=\"imgFull\" style=\"max-width:600px!important; margin:0 auto!important\"> </a></td></tr><tr><td><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\" align=\"center\" class=\"devicewidth logoSection\"><tbody><tr><td style=\"text-decoration:none; border:none; color:#19a4de; font-family:Arial,Helvetica,sans-serif; font-size:25px; text-decoration:none; font-weight:bold\"><a href=\"https://www.bakeca.it/\" target=\"_blank\" style=\"text-decoration:none; border:none; color:#19a4de; font-family:Arial,Helvetica,sans-serif; font-size:25px; text-decoration:none; font-weight:bold; text-align:center\"><img src=\"https://static.bakeca.it/asset/img/logo-bakeca.min.png\" border=\"0\" alt=\"BAKECA\" class=\"imgFulllogo\" style=\"border:0 none; outline:none; text-decoration:none; height:auto; line-height:100%; width:auto\"> </a></td></tr></tbody></table></td></tr><tr><td class=\"imgFull\" align=\"center\" style=\"\"><a href=\"https://www.bakeca.it/\" target=\"_blank\" style=\"text-decoration:none\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_line.jpg\" height=\"1\" width=\"100%\" class=\"imgFull\" style=\"max-width:600px!important; margin:0 auto!important\"> </a></td></tr><tr><td style=\"\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"15\" class=\"altura10\" style=\"\"> </td></tr></tbody></table></td></tr></tbody></table><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\" width=\"100%\"><tbody><tr><td align=\"center\"><table align=\"center\" align=\"center\" width=\"100%\" id=\"wrapper\" style=\"max-width:600px!important; margin:0 auto!important\"><tbody><tr><td bgcolor=\"#ffffff\" style=\"background-color:#ffffff; color:#6a6a6a; font-family:Arial,Helvetica,sans-serif; font-size:16px\"><p style=\"margin-top:10px; margin-right:0; margin-bottom:10px; margin-left:0; line-height:17px; font-family:Arial,Helvetica,sans-serif; font-size:14px\">Ciao job@sit-web.it, <br>Qualcuno ha risposto al tuo annuncio su Bakeca.it! <br><br><strong>Responsabile Digital Marketing e Comunicazione </strong></p></td></tr><tr><td bgcolor=\"#ffffff\" style=\"background-color:#ffffff; color:#6a6a6a; font-family:Arial,Helvetica,sans-serif; font-size:16px\"><p style=\"margin-top:10px; margin-right:0; margin-bottom:10px; margin-left:0; line-height:17px; font-family:Arial,Helvetica,sans-serif; font-size:14px\">La risposta contiene un allegato, puoi scaricarlo sul tuo computer <br>oppure direttamente a questo link: <br><a href=\"https://static.bakeca.it/doc/9de64a405d53433e9d567f2e164e22ql\" style=\"color:#006cae; text-decoration:none\"><strong style=\"color:#ff8500; text-decoration:none\">Scarica l'allegato</strong></a><br><br></p><p style=\"margin-top:10px; margin-right:0; margin-bottom:10px; margin-left:0; line-height:17px; font-family:Arial,Helvetica,sans-serif; font-size:14px\"><strong>Lo Staff di Bakeca.it</strong></p></td></tr><tr><td class=\"margright\" width=\"120\" bgcolor=\"#ffffff\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"35\" class=\"margright\"> </td></tr><tr><td height=\"35\" bgcolor=\"#ebebeb\" align=\"center\" style=\"color:#000001; padding-left:20px; font-family:Arial,Helvetica,sans-serif; font-size:14px; text-align:left\"><span style=\"\">Questo è il messaggio: </span></td></tr><tr><td bgcolor=\"#ffffff\"><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\"><tbody><tr><td bgcolor=\"#ffffff\" class=\"ancho10\" width=\"17\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"17\" height=\"1\" class=\"ancho10\"> </td><td class=\"padbot\" bgcolor=\"#ffffff\" valign=\"top\" align=\"left\"><p style=\"margin-top:10px; margin-right:0; margin-bottom:10px; margin-left:0; line-height:17px; font-family:Arial,Helvetica,sans-serif; font-size:14px\">Vorrei maggiori informazioni riguardo l'annuncio in oggetto</p></td></tr></tbody></table></td></tr><tr><td class=\"margright\" width=\"120\" bgcolor=\"#ffffff\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"15\" class=\"margright\"> </td></tr><tr><td height=\"35\" bgcolor=\"#ebebeb\" align=\"center\" style=\"color:#000001; padding-left:20px; font-family:Arial,Helvetica,sans-serif; font-size:14px; text-align:left\"><span style=\"\">Per rispondere all'utente: </span></td></tr><tr><td bgcolor=\"#ffffff\"><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\"><tbody><tr><td bgcolor=\"#ffffff\" class=\"ancho10\" width=\"17\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"17\" height=\"1\" class=\"ancho10\"> </td><td class=\"padbot\" bgcolor=\"#ffffff\" valign=\"top\" align=\"left\">puoi usare il tasto &quot;Rispondi&quot; del tuo programma di posta elettronica (se ne usi uno) oppure usare questo indirizzo: <i>aaantonio.liuzzi@gmail.com</i> <p></p></td></tr></tbody></table></td></tr><tr><td class=\"margright\" width=\"120\" bgcolor=\"#ffffff\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"15\" class=\"margright\"> </td></tr><tr><td class=\"margright\" width=\"120\" bgcolor=\"#ffffff\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"1\" class=\"margright\"> </td></tr><tr><td height=\"35\" bgcolor=\"#ebebeb\" align=\"center\" style=\"color:#000001; padding-left:20px; font-family:Arial,Helvetica,sans-serif; font-size:14px; text-align:left\"><span style=\"\">I dati dell'utente sono: </span></td></tr><tr><td bgcolor=\"#ffffff\"><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\"><tbody><tr><td bgcolor=\"#ffffff\" class=\"ancho10\" width=\"17\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"17\" height=\"1\" class=\"ancho10\"> </td><td class=\"padbot\" bgcolor=\"#ffffff\" valign=\"top\" align=\"left\"><strong>Nome: </strong>Antonio<p></p><p style=\"margin-top:10px; margin-right:0; margin-bottom:10px; margin-left:0; line-height:17px; font-family:Arial,Helvetica,sans-serif; font-size:14px\"><strong>Cognome: </strong>Liuzzi</p><p style=\"margin-top:10px; margin-right:0; margin-bottom:10px; margin-left:0; line-height:17px; font-family:Arial,Helvetica,sans-serif; font-size:14px\"><strong>Telefono: </strong>3497663020</p><p style=\"margin-top:10px; margin-right:0; margin-bottom:10px; margin-left:0; line-height:17px; font-family:Arial,Helvetica,sans-serif; font-size:14px\"><strong>Cap: </strong>24060</p></td></tr></tbody></table></td></tr><tr><td class=\"margright\" width=\"120\" bgcolor=\"#ffffff\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"15\" class=\"margright\"> </td></tr><tr><td height=\"35\" bgcolor=\"#ebebeb\" align=\"center\" style=\"color:#000001; padding-left:20px; font-family:Arial,Helvetica,sans-serif; font-size:14px; text-align:left\"><span style=\"\">Annuncio: </span></td></tr><tr><td class=\"margright\" width=\"120\" bgcolor=\"#ffffff\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"15\" class=\"margright\"> </td></tr><tr><td bgcolor=\"#ffffff\"><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\"><tbody><tr><td bgcolor=\"#ffffff\" class=\"ancho10\" width=\"17\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"17\" height=\"114\" class=\"ancho10\"> </td><td width=\"149\" class=\"padbot\" bgcolor=\"#ffffff\" valign=\"top\" align=\"center\" style=\"color:#19a4de; font-size:17px; text-align:center; font-family:Arial,Helvetica,sans-serif\"><a href=\"https://bergamo.bakeca.it/dettaglio/marketing-comunicazione-grafica/responsabile-digital-marketing-e-comunicazione-sbmj270719946\"><span style=\"color:#19a4de; font-size:17px; text-align:center; font-family:Arial,Helvetica,sans-serif\"><img src=\"https://static.bakeca.it/immagini/a3e/a3efd418458f51d636f81a8da93ab5jl_210_175_fitnoalpha.jpg\" width=\"149\" height=\"114\" style=\"display:block\"> </span></a></td><td bgcolor=\"#ffffff\" class=\"ancho10\" width=\"15\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"15\" height=\"114\" class=\"ancho10\"> </td><td width=\"100%\" class=\"imgFull\" bgcolor=\"#ffffff\" valign=\"top\"><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\"><tbody><tr><td width=\"213\" bgcolor=\"#ffffff\" style=\"text-decoration:none; color:#000001; font-size:14px; text-align:left; font-family:Arial,Helvetica,sans-serif\"><span class=\"text12\" style=\"text-decoration:none; color:#000001; font-size:14px; text-align:left; font-family:Arial,Helvetica,sans-serif\"><a href=\"https://bergamo.bakeca.it/dettaglio/marketing-comunicazione-grafica/responsabile-digital-marketing-e-comunicazione-sbmj270719946\" target=\"_blank\" class=\"text12\" style=\"text-decoration:none; color:#000001; font-size:14px; text-align:left; font-family:Arial,Helvetica,sans-serif\"><span style=\"color:#006cae\"><strong>Responsabile Digital Marketing e Comunicazione</strong></span><br>SIT srl, Soluzioni Inf <br><br></a></span></td></tr></tbody></table></td></tr></tbody></table></td></tr><tr><td class=\"margright\" width=\"120\" bgcolor=\"#ffffff\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" width=\"1\" height=\"30\" class=\"margright\"> </td></tr><tr><td class=\"imgFull\" style=\"color:#000001; font-size:14px; text-align:center; font-family:Arial,Helvetica,sans-serif; text-decoration:none\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_line.jpg\" width=\"100%\" height=\"7\" class=\"imgFull\" style=\"max-width:600px\"> </td></tr></tbody></table></td></tr></tbody></table><table border=\"0\" cellspacing=\"0\" cellpadding=\"0\" bgcolor=\"#ffffff\" width=\"100%\" width=\"100%\"><tbody><tr><td align=\"center\"><table align=\"center\" align=\"center\" id=\"wrapper\" style=\"max-width:600px!important; margin:0 auto!important\"><tbody><tr><td><table width=\"100%\"><tbody><tr><td class=\"marg80\" bgcolor=\"#ffffff\" width=\"13%\" height=\"15\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" bgcolor=\"#ffffff\" width=\"13%\" height=\"15\" class=\"marg80\" style=\"\"> </td><td align=\"center\" style=\"background-color:#ffffff; color:#6a6a6a; font-family:Arial,Helvetica,sans-serif; font-size:11px\">Questa email ti è stata inviata da <a href=\"https://www.bakeca.it/\" style=\"color:#006cae; text-decoration:none\"><span style=\"color:#ff8500; text-decoration:none\">Bakeca.it</span></a> in accordo con le regole della privacy. Se hai ricevuto questa email per errore <a href=\"https://www.bakeca.it/info/contattaci/\" style=\"color:#006cae; text-decoration:none\"><span style=\"color:#ff8500; text-decoration:none\">contattaci</span></a>.<br>Ti preghiamo di non rispondere a questo indirizzo.<br>Copyright © 2024 Bakeca S.r.l. Tutti i diritti riservati. Via Vincenzo Monti 43/A, 10126 Torino - P.I. 09239540017<br><br></td><td class=\"marg80\" bgcolor=\"#ffffff\" width=\"13%\" height=\"15\" style=\"line-height:15px; font-size:15px\"><img src=\"https://static.bakeca.it/zf/skins/email/img/bk_pixel.gif\" bgcolor=\"#ffffff\" width=\"13%\" height=\"15\" class=\"marg80\" style=\"\"> </td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table></body></html>"
            },
            "sender": {
                "emailAddress": {
                    "name": "Bakeca.it",
                    "address": "risposteannuncio@bakeca.it"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "Bakeca.it",
                    "address": "risposteannuncio@bakeca.it"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [
                {
                    "emailAddress": {
                        "name": "aaantonio.liuzzi@gmail.com",
                        "address": "aaantonio.liuzzi@gmail.com"
                    }
                }
            ],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAApVP\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEUAAAGu-CdwT8kRqVxPazNnEi9AATCCkYOAAA=",
            "createdDateTime": "2024-02-19T08:17:48Z",
            "lastModifiedDateTime": "2024-02-19T08:17:48Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAApVP",
            "categories": [],
            "receivedDateTime": "2024-02-19T08:17:48Z",
            "sentDateTime": "2024-02-19T08:17:40Z",
            "hasAttachments": false,
            "internetMessageId": "<20240219081740.7cd005b504f4d3c7@m1.corona-borealis.com>",
            "subject": "Re: Customized V Zigzag S-TYPE LED Strip LED Strip",
            "bodyPreview": "Dear job,\r\n\r\nStrike Lucky！\r\n\r\nThis is Vicky from COXO company (www.coxotech.com).we are led linear light manufacturer with 14+years experience.\r\n\r\nI'd like to recommend a type of LED STRIP to you: V Zigzag S-TYPE LED Strip.\r\nThe following is a brief intro",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBFAAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAOYIVeaf4_JLuuaRBIfWTlo=",
            "conversationIndex": "AQHaYwwf5ghV5p/j4ku65pEEh9ZOWg==",
            "isDeliveryReceiptRequested": null,
            "isReadReceiptRequested": false,
            "isRead": false,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEUAAAGu%2FCdwT8kRqVxPazNnEi9AATCCkYOAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "html",
                "content": "<html><head>\r\n<meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\"></head><body><div><div id=\"Edit_Edm_Tpl_area\"><div style=\"color:#000000; font-family:Verdana,Helvetica,'Microsoft Yahei',arial,sans-serif; font-size:14px; white-space:normal\"><p><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Dear job,</span></p><p><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Strike Lucky！</span></p><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">This is Vicky from COXO company (<a href=\"https://track.m1.corona-borealis.com/c/eJw8kN9vmzAQx_8a8wY6zhjjBx6aUJSoy5YmgXV9icDmh1PAmYF22V8_kW2V7nT31d1H90PFIOpCKKeKfQ4RpRCG4LQx5xw5lqKmZcR5KBQVpZSCKS6jqArA0TECBoC-gMjnAXhcKgBWMgjqQFHJSQC970ljzVC4pbFV0enRk6Z3uridpiuhDwRTguk7-93O2lsaZttB6ElJMJ1sId8IprZS2lZyGglNR90MhCb75GG9_aHS7Ge_OxJkmGp2D4cnPi_JqjOizf3yqd4RDHtCEz_k6IdBJChHwZz-5r4XNiZ8RRBf3NPtWrnboTYE8b4W9oXumnk4F1d9_nvCubHFbanj-s6s53EyfWXdrfqkCF2rSzY_Z-nqn3ffvkvx5e2_ZrrY7GB_ZIt-PnX59nWjID_BnckeWf5CG8xPzSdz8NvssEm_7o_sUg7t9PpBaLJYANL8MlMl2-WnhD4u83ni2PhiShLAqCf3oyo9Pf0JAAD__wpKjvE\" target=\"_blank\" rel=\"noopener noreferrer\" style=\"text-decoration-line:underline; outline-style:none\">www.coxotech.com</a>).we are led linear light manufacturer with 14+years experience.</span></div><div>&nbsp;</div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">I'd like to recommend a type of LED STRIP to you:&nbsp;<strong>V Zigzag S-TYPE LED Strip.</strong><br></span></div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">The following is a brief introduction to this product:</span></div><ul><li style=\"line-height:1.5\"><strong><span style=\"font-family:'times new roman',times; font-size:20px\">S shape, bendable and extrmely flexible, suitable for signs and special lighting projects</span></strong></li><li style=\"line-height:1.5\"><span style=\"font-family:'times new roman',times; font-size:20px\">Ra&gt;80</span></li><li style=\"line-height:1.5\"><span style=\"font-family:'times new roman',times; font-size:20px\">2 OZ &nbsp;FPC,with special design strong package</span></li><li style=\"line-height:1.5\"><span style=\"font-family:'times new roman',times; font-size:20px\">LED with LM-80 Test approval</span></li><li style=\"line-height:1.5\"><span style=\"font-family:'times new roman',times; font-size:20px\">Energy-saving and environment-friendly</span></li><li style=\"line-height:1.5\"><span style=\"font-family:'times new roman',times; font-size:20px\">Customized service available, customized MOQ&gt;1000M</span></li><li style=\"line-height:1.5\"><strong><span style=\"font-family:'times new roman',times; font-size:20px\">2 Years Warranty</span></strong></li></ul><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">The following is detail pictures of&nbsp;<strong style=\"color:#000000; font-family:arial,helvetica,sans-serif; font-size:16px; white-space:normal\">V Zigzag S-TYPE LED Strip</strong>.</span></div><div>&nbsp;</div><div><img id=\"insert_img_1708329360289\" class=\"mail_inner_img\" src=\"https://v4client.oss-cn-hangzhou.aliyuncs.com/mail-inline/img/56329934/431f33fe188b8a833712b08cab1f5e31fac850e3b6721965bd067fedd7994d2f.jpg\" width=\"710\" height=\"auto\" data-mce-file-size=\"1327800\" data-mce-file-id=\"16720769234699\" data-mce-file-status=\"1\" style=\"\"><br><img id=\"insert_img_1708329389162\" class=\"mail_inner_img\" src=\"https://v4client.oss-cn-hangzhou.aliyuncs.com/mail-inline/img/56329934/286b3e074ea14e22be716b35e51e9cdeb7a05b6f9350317072b3c47ca6612550.jpg\" width=\"710\" height=\"auto\" data-mce-file-size=\"243359\" data-mce-file-id=\"16720790959601\" data-mce-file-status=\"1\" style=\"\"><br><img id=\"insert_img_1708329427489\" class=\"mail_inner_img\" src=\"https://v4client.oss-cn-hangzhou.aliyuncs.com/mail-inline/img/56329934/fc37f38608c87f3e90d002824229e4fb8cabc57f4ce9da94e70a357b25fcddfa.jpg\" width=\"710\" height=\"auto\" data-mce-file-size=\"1020225\" data-mce-file-id=\"16720811625261\" data-mce-file-status=\"1\" style=\"\"><br>&nbsp;</div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">---<br></span><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">If you are interested in our products or want to learn more about us, please telI me in this week and I will send you our catalog and price list for your reference.</span></div></div><div style=\"color:#000000; font-family:Verdana,Helvetica,'Microsoft Yahei',arial,sans-serif; font-size:14px; white-space:normal\"><div>&nbsp;</div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Looking forward to your sooner reply!</span></div><div><br><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Thanks &amp; Best Regards,</span><br><br></div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Yours sincerely,</span></div><div>&nbsp;</div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\"><strong>Vicky</strong></span><br><br><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Mobile:+86 151-7235-3414&nbsp; &nbsp;Mail: f5@coxotech.com</span></div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Instagram:&nbsp;<a href=\"https://track.m1.corona-borealis.com/c/eJw8kMmOozAQhp_G3EB22WY5cJgsKGn1dDYgUV8isA04zRIZ0z2Zpx-RmWmp6vCr6lN9KhnjqCoi6aiYBDikFPs-dpqYESpKUrIyxJIDqagKJPhKVLKsQh4yR8eAgWEgEQ5JwLAXCIkxLzlmFZNUBIjhjnhiMENfuOVgVNHq0RND57RxY-0d0R8IEgTJJ__dTNqbFybT4tATAkFiTSE-ECRGSW2UsCOiyajrHtHV-niwJ3bZv73cz8dL02XRLn1ZAKvz1_S8owqB3yG6In4AxGdhRAOIuNM93M_CxChYIICLmz7uyt321YAAnirQFbqtp_5a3PX1r_a1NsVjnsPyySyn0Q6dMu5WflOILuUtmw5ZsvjX7e4soteP_5nrYvMT7098zoe0zbfvG4nzFD-ZbM3zC60hT-tv5kia7LhJ3vYnfiv7xr5_Ibqai2Ex_BqsEs38R0TX8_1g5Zj4NpSI4VFb90uVnrZ_AgAA__-6To0n\" target=\"_blank\" rel=\"noopener noreferrer\" style=\"text-decoration-line:underline; outline-style:none\">https://www.instagram.com/v_icky792/</a></span></div><div><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Facebook:<a href=\"https://track.m1.corona-borealis.com/c/eJw8kMtu2zwQhZ-G2kkY8WoutPh90W8Hbep7nWwM3mzRkSyDopI6T1_IbQPMAHMw82EOji1AnpS0iStyASNCgHNIqoJxqYUVmpyY41aCVlpzO5JAc2k4l4kvMGAKOJcwygWFTBgLwDQDeqKWGIEoNHlm2tBeVarb4FTtu8y0TVIXVYw3RP5DuES4fGefVe-z4aAPNZDMGITLGJR5Q7gMzvrgTOwQKTt_viIyna1XcUMPy-en8PIy5ggzXCr3_2MY7_ziafZpjK3uCPMGkWnOBc45HUkisGRJc0_fVSiQGCOMD-n2fnPp4npqEcYPS7hRvj7316O6-eMf-8dzUPdhjycPZtJ3sW1cSBf2i0JkYi-7frUrx3-7_vHTyG9v_zTzav4dlhs26NW23i9e5xb2W3gwuxnbH8gZ77fnL2adV7v1vHxebthFX6v4-oHIdCgKpv3VRmeqIU9EZsN_MU1CcWk1otD5mH44nfn4OwAA__80Qo7W\" target=\"_blank\" rel=\"noopener noreferrer\" style=\"text-decoration-line:underline; outline-style:none\">https://www.facebook.com/profile.php?id=100093564714275</a></span><br><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">________________________________________________</span><br><br><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\"><img src=\"https://v4client.oss-cn-hangzhou.aliyuncs.com/mail-inline/img/55328498_c829289c-1c3f-4bf0-af21-a9bdc83a7038.png\" width=\"52\" height=\"16\" data-mce-file-status=\"1\" data-mce-file-id=\"14393907029520\" data-mce-file-size=\"88734\" style=\"border-width:0px\"><strong>&nbsp;Be Professional. Be dedicated.</strong></span><br><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">SHENZHEN COXO TECHNOLOGY CO.,LIMITED</span><br><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">Factory Address： 5F, Building 27, Shancheng Industrial Zone, Shiyan Street, Bao'an District, Shenzhen</span><br><span style=\"font-family:arial,helvetica,sans-serif; font-size:16px\">T: +86-755-2874 9719 I F: +86-755-28746520 I&nbsp;<a href=\"https://track.m1.corona-borealis.com/c/eJw8kN9vmzAQx_8a8wY6zhjjBx6aUJSoy5YmgXV9icDmh1PAmYF22V8_kW2V7nT31d1H90PFIOpCKKeKfQ4RpRCG4LQx5xw5lqKmZcR5KBQVpZSCKS6jqArA0TECBoC-gMjnAXhcKgBWMgjqQFHJSQC970ljzVC4pbFV0enRk6Z3uridpiuhDwRTguk7-93O2lsaZttB6ElJMJ1sId8IprZS2lZyGglNR90MhCb75GG9_aHS7Ge_OxJkmGp2D4cnPi_JqjOizf3yqd4RDHtCEz_k6IdBJChHwZz-5r4XNiZ8RRBf3NPtWrnboTYE8b4W9oXumnk4F1d9_nvCubHFbanj-s6s53EyfWXdrfqkCF2rSzY_Z-nqn3ffvkvx5e2_ZrrY7GB_ZIt-PnX59nWjID_BnckeWf5CG8xPzSdz8NvssEm_7o_sUg7t9PpBaLJYANL8MlMl2-WnhD4u83ni2PhiShLAqCf3oyo9Pf0JAAD__wpKjvE\" target=\"_blank\" rel=\"noopener noreferrer\" style=\"text-decoration-line:underline; outline-style:none\">www.coxotech.com</a></span></div></div></div></div><div class=\"mail_signature\">&nbsp;</div><br><p><font style=\"color:#CCCCCC; font-size:11px\">.......................................................................................<br>If you no longer wish to receive these emails, click on the following link: </font><a href=\"https://track.m1.corona-borealis.com/u/eJw8z8lug0AMBuCnGW4gY2Ygc-CQVYnUJQvQKJdoFpZJgYkIaZq3r0jbSPbhl_XZso6BF4Jrp4pHyEMqGBQSRejnklMZRn4RBiHXyCLpmBgBKaDPYeRHFLxIaQAmGdCC6kBFhELje8p2thWutF0uanPxlG2c5u5-iS4m0YQg7t3kfs7dVVtYgkiCMUFshKnLa3sUZ3P8XXAsO3Ef5jh9mOn10tsm79yVfioSTPUpvW7SxeSv6_cPxV8-_zMzYvkK6x0b8iaps9VhqSFL4GHSOcv2QYlZUj7N1q_S7XLxtt6xk2yr_nAjwWwoCsp-2z5X1fARCebD_WjmdPHJSkLhYnr3lkvP9E4fExz_BAAA__9-5mcp\" style=\"color:#CCCCCC; font-size:11px\">unsubscribe</a></p><img width=\"1px\" height=\"1px\" alt=\"\" src=\"https://track.m1.corona-borealis.com/o/eJw8z8tuqzAQBuCnMTvQYGNsFixObkqk0zYXoFE2kW-AU8ARIU3z9hVpG2lm8Wv0zWh0CkkpEu2ZNGTACYE4Bq9OeWK44ForrrmRBMoyTOISU0lYGGPGPJtiwBHgMAEesggCpjQAlRSiMtJEMRRBGwbK9a4TvnS9EY29BMq1Xnv3P0WfIjZBGO_97H42_qorHcIYkX8I41bYprp2R3G2x58Fx6oX93GOpw8zvV4G15reX-mnQmSqT_l1ky8mv928vavk_8dfplYsX2C9o2PeZE2xOiw1FBk8TD6nxZ5UuMiqp9mGdb5dLl7XO3qSXT0cbojMxopAuS83GFWPHyEyH--zmdenJydRBBc7-DcjAzt8BwAA__9-Imj1\"></body></html>"
            },
            "sender": {
                "emailAddress": {
                    "name": "f5@m1.corona-borealis.com",
                    "address": "f5@m1.corona-borealis.com"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "Vicky",
                    "address": "f5@m1.corona-borealis.com"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [
                {
                    "emailAddress": {
                        "name": "f5@coxotech.com",
                        "address": "f5@coxotech.com"
                    }
                }
            ],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAApNl\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEMAAAGu-CdwT8kRqVxPazNnEi9AATCCjCMAAA=",
            "createdDateTime": "2024-02-19T06:38:10Z",
            "lastModifiedDateTime": "2024-02-19T06:43:29Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATAApNl",
            "categories": [],
            "receivedDateTime": "2024-02-19T06:38:11Z",
            "sentDateTime": "2024-02-19T06:38:07Z",
            "hasAttachments": false,
            "internetMessageId": "<202402190738068183.640666.147168.97970@emailsp.net> ",
            "subject": "Corsi Salute e Sicurezza 2024 💻🦺",
            "bodyPreview": "Se non leggi correttamente questo messaggio, clicca qui\r\n\r\n Lavoropiù può supportarti come partner per la formazione obbligatoria dei tuoi dipendenti.\r\n\r\nÈ disponibile il nuovo programma mensile dei corsi interaziendali\r\ndi formazione e aggiornamento sui ",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBDAAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAKUPKEcmXIlKt-EJ9Pf_Crs=",
            "conversationIndex": "AQHaYv40pQ8oRyZciUq38Qn09/4Kuw==",
            "isDeliveryReceiptRequested": null,
            "isReadReceiptRequested": false,
            "isRead": false,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEMAAAGu%2FCdwT8kRqVxPazNnEi9AATCCjCMAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "html",
                "content": "<html lang=\"en\"><head>\r\n<meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\"><meta name=\"viewport\" content=\"width=device-width,initial-scale=1\"><style>\r\n<!--\r\n*\r\n\t{box-sizing:border-box}\r\nbody\r\n\t{margin:0;\r\n\tpadding:0}\r\na[x-apple-data-detectors]\r\n\t{color:inherit!important;\r\n\ttext-decoration:inherit!important}\r\n#MessageViewBody a\r\n\t{color:inherit;\r\n\ttext-decoration:none}\r\np\r\n\t{line-height:inherit}\r\n.desktop_hide, .desktop_hide table\r\n\t{display:none;\r\n\tmax-height:0;\r\n\toverflow:hidden}\r\n.image_block img + div\r\n\t{display:none}\r\n@media (max-width:655px){\r\n.social_block.desktop_hide .social-table\r\n\t{display:inline-block!important}\r\n.image_block div.fullWidth\r\n\t{max-width:100%!important}\r\n.mobile_hide\r\n\t{display:none}\r\n.row-content\r\n\t{width:100%!important}\r\n.stack .column\r\n\t{width:100%;\r\n\tdisplay:block}\r\n.mobile_hide\r\n\t{min-height:0;\r\n\tmax-height:0;\r\n\tmax-width:0;\r\n\toverflow:hidden;\r\n\tfont-size:0}\r\n.desktop_hide, .desktop_hide table\r\n\t{display:table!important;\r\n\tmax-height:none!important}\r\n\r\n\t}\r\n-->\r\n</style></head><body style=\"background-color:#ededed; margin:0; padding:0\"><img alt=\"\" src=\"https://lavoropiu.musvc3.net/e/c?q=4%3dJZWXK%26E%3dO%26E%3dBURXCc%26C%3dWEcTWG2l4y%26A%3dUZF44TCb-TVIZ-R7DX-W5BZ-14p5S3qcS6pZ%267J%3dBWURGa%262%3dD6LJ4D.G3K%265%3d-TQWHZVXIbU&amp;mupckp=mupAtu4m8OiX0wt\" width=\"1\" height=\"1\" border=\"0\" style=\"display:none!important; min-height:1px!important; width:1px!important; border-width:0!important; margin-top:0!important; margin-bottom:0!important; margin-right:0!important; margin-left:0!important; padding-top:0!important; padding-bottom:0!important; padding-right:0!important; padding-left:0!important\"><p style=\"font-size:12px; vertical-align:middle; color:#666666; font-family:Arial,Helvetica,sans-serif; text-align:center\"><a href=\"https://lavoropiu.musvc3.net/e/r?q=Jv%3dEvJwP_tqZw_51_yxUp_9C_tqZw_46pdkW5.Bo1pIuF.jLo_HXzR_RmC_tqZw_46yKn.1zMz_HXzR_Rm_OSsW_ZhDqH_tqZw_546W5O_6bg.Br_OSsW_ZfMAAn-_HXzR_SkTyM_yxUp_9CwTA_OSsW_Y86D0g_HXzR_Sk8jX_yxUp_9cz_HXzR_SkMr_HXzR_RCW50iH9F_yxUp_9cBVjJ42GJ_tqZw_543T_tqZw_461_OSsW_YhQUjNm%26j%3df9YDg%26f%3dC2Px30.KgJ%26pP%3d3TDX8X%26s%3dX%26p%3dQ9a9RG%26L%3d8TGc8V%261%3d-X31h8cVAXAYAgB&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\" name=\"showInBrowser\" style=\"font-size:12px; vertical-align:middle; color:#666666; font-family:Arial,Helvetica,sans-serif; text-align:center\">Se non leggi correttamente questo messaggio, clicca qui</a></p><table class=\"nl-container\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"background-color:#ededed\"><tbody><tr><td><table class=\"row row-1\" align=\"center\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td><table class=\"row-content stack\" align=\"center\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"635\" style=\"background-color:#fff; border-radius:0; color:#000; width:635px; margin:0 auto\"><tbody><tr><td class=\"column column-1\" width=\"100%\" style=\"font-weight:400; text-align:left; padding-bottom:5px; padding-top:5px; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"image_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\" style=\"width:100%; padding-right:0; padding-left:0\"><div class=\"alignment\" align=\"center\" style=\"line-height:10px\"><div class=\"fullWidth\" style=\"max-width:635px\"><a href=\"https://lavoropiu.musvc3.net/e/tr?q=7%3dEb9aF%26G%3d1%26H%3d7W4a8e%26o%3dZ0e6ZB%26P%3dhNzK_ruYu_3e_xvSt_8k_ruYu_2jV0r_LWxP_VAW0MiJpLoMe_LWxP_VAW0Fk_MQwV_W5VF9aNk_MQwV_W5VF9eFr0_ruYu_2Y8epLuNsCs0_ruYu_2Y8ee8oUiItD_ruYu_2Y8ee_LWxP_VAW0520r9_xvSt_8Z2ds6gAoJrC_xvSt_8Z2doIfIxHaToJnC_xvSt_8Z2dxDsJkOtI_xvSt_8Z2dr_MQwV_W7IlAeLz6_ruYu_2Y8efIxHaNoQa_LWxP_VAW08o_MQwV_W5VFqa5g6aPuMoJo_MQwV_h3_LWxP_fE_MQwV_XA_LWxP_VAW00uMm56DoHk.8oGs0r7o6l9_xvSt_0el52JrIvDu.Cz%269%3dmOyQcW.t0t%26Cy%3dV4a7a8%26Ny%3dW0V0e2UEe6WDe7%26B%3dEW3WBa49Fe16hW7bg058B61VF6aVgW06C8cVEAeYDXf98ccUi01VD81a7c0dhZdV&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\" tabindex=\"-1\" style=\"outline:0\"><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/1/corsi%20di%20sicurezza.png\" width=\"635\" alt=\"Scopri la proposta formativa di Lavoropiù\" title=\"Scopri la proposta formativa di Lavoropiù\" style=\"display:block; height:auto; border:0; width:100%\"></a></div></div></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table><table class=\"row row-2\" align=\"center\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td><table class=\"row-content stack\" align=\"center\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"635\" style=\"background-color:#fff; border-radius:0; color:#000; width:635px; margin:0 auto\"><tbody><tr><td class=\"column column-1\" width=\"100%\" style=\"font-weight:400; text-align:left; padding-bottom:5px; padding-top:5px; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"heading_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\" style=\"padding-top:10px; text-align:center; width:100%\"><h1 style=\"margin:0; color:#e1007a; direction:ltr; font-family:Tahoma,Verdana,Segoe,sans-serif; font-size:23px; font-weight:700; letter-spacing:normal; line-height:120%; text-align:center; margin-top:0; margin-bottom:0\">&nbsp;<strong>Lavoropiù può supportarti come partner </strong><strong>per la formazione obbligatoria dei tuoi dipendenti.</strong></h1></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table><table class=\"row row-3\" align=\"center\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td><table class=\"row-content stack\" align=\"center\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"635\" style=\"background-color:#fff; border-radius:0; color:#000; width:635px; margin:0 auto\"><tbody><tr><td class=\"column column-1\" width=\"100%\" style=\"font-weight:400; text-align:left; padding-bottom:5px; padding-top:5px; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"text_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"word-break:break-word\"><tbody><tr><td class=\"pad\" style=\"padding-bottom:5px; padding-left:25px; padding-right:25px\"><div style=\"font-family:Tahoma,Verdana,sans-serif\"><div class=\"\" style=\"font-size:12px; font-family:Tahoma,Verdana,Segoe,sans-serif; color:#000; line-height:1.5\"><p style=\"margin:0; font-size:16px; text-align:center\">È disponibile il nuovo programma mensile dei corsi interaziendali<br>di formazione e aggiornamento sui temi della<strong> SALUTE E SICUREZZA.</strong></p></div></div></td></tr></tbody></table><table class=\"text_block block-2\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"word-break:break-word\"><tbody><tr><td class=\"pad\" style=\"padding-bottom:5px; padding-left:25px; padding-right:25px\"><div style=\"font-family:Tahoma,Verdana,sans-serif\"><div class=\"\" style=\"font-size:12px; font-family:Tahoma,Verdana,Segoe,sans-serif; color:#000; line-height:1.5\"><p style=\"margin:0; text-align:center\"><u>I corsi sono erogati in aula virtuale e/o in presenza e realizzati in collaborazione</u></p><p style=\"margin:0; text-align:center\"><u>con docenti accreditati secondo l'accordo Stato-Regione.</u></p></div></div></td></tr></tbody></table><table class=\"divider_block block-3\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\" style=\"padding-bottom:10px; padding-left:25px; padding-right:25px; padding-top:10px\"><div class=\"alignment\" align=\"center\"><table border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"100%\" style=\"\"><tbody><tr><td class=\"divider_inner\" style=\"font-size:1px; line-height:1px; border-top:1px solid #bbb\"><span> </span></td></tr></tbody></table></div></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table><table class=\"row row-4\" align=\"center\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td><table class=\"row-content stack\" align=\"center\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"635\" style=\"background-color:#fff; border-radius:0; color:#000; width:635px; margin:0 auto\"><tbody><tr><td class=\"column column-1\" width=\"50%\" style=\"font-weight:400; text-align:left; padding-bottom:5px; padding-top:5px; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"heading_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\" style=\"text-align:center; width:100%\"><h1 style=\"margin:0; color:#000; direction:ltr; font-family:Tahoma,Verdana,Segoe,sans-serif; font-size:17px; font-weight:700; letter-spacing:normal; line-height:120%; text-align:center; margin-top:0; margin-bottom:0\"><span style=\"color:#000\"><strong><span class=\"tinyMce-placeholder\">CORSI DI FORMAZIONE</span></strong></span></h1></td></tr></tbody></table><table class=\"paragraph_block block-2\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"word-break:break-word\"><tbody><tr><td class=\"pad\" style=\"padding-bottom:10px; padding-left:25px; padding-right:25px; padding-top:10px\"><div style=\"color:#000; direction:ltr; font-family:Tahoma,Verdana,Segoe,sans-serif; font-size:12px; font-weight:400; letter-spacing:0; line-height:120%; text-align:center\"><p style=\"margin:0; margin-bottom:6px\"><strong>FORMAZIONE DIRIGENTI </strong>(16 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>FORMAZIONE GENERALE </strong>(4 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>FORMAZIONE PREPOSTI </strong>(4 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>LAVORATORI - RISCHIO ALTO </strong>(12 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>LAVORATORI - RISCHIO BASSO </strong>(4 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>LAVORATORI - RISCHIO MEDIO </strong>(8 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>RAPPRESENTANTE DEI LAVORATORI PER LA SICUREZZA </strong>(32 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>ANTINCENDIO LIVELLO 1, 2, 3&nbsp; </strong>(4, 8, 16 ore)</p><p style=\"margin:0\"><strong>PRIMO SOCCORSO GRUPPO A, B-C</strong> (16, 12 ore)</p></div></td></tr></tbody></table></td><td class=\"column column-2\" width=\"50%\" style=\"font-weight:400; text-align:left; padding-bottom:5px; padding-top:5px; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"heading_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\" style=\"text-align:center; width:100%\"><h1 style=\"margin:0; color:#555; direction:ltr; font-family:Tahoma,Verdana,Segoe,sans-serif; font-size:17px; font-weight:700; letter-spacing:normal; line-height:120%; text-align:center; margin-top:0; margin-bottom:0\"><span class=\"tinyMce-placeholder\" style=\"color:#000\">CORSI DI AGGIORNAMENTO</span></h1></td></tr></tbody></table><table class=\"paragraph_block block-2\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"word-break:break-word\"><tbody><tr><td class=\"pad\" style=\"padding-bottom:10px; padding-left:25px; padding-right:25px; padding-top:10px\"><div style=\"color:#000; direction:ltr; font-family:Tahoma,Verdana,Segoe,sans-serif; font-size:12px; font-weight:400; letter-spacing:0; line-height:120%; text-align:center\"><p style=\"margin:0; margin-bottom:6px\"><strong>FORMAZIONE DIRIGENTI </strong>(6 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>FORMAZIONE PREPOSTI</strong> (6 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>FORMAZIONE LAVORATORI </strong>(6 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>RAPPRESENTANTE DEI LAVORATORI PER LA SICUREZZA</strong> (4 oppure 8 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>RSPP - RISCHIO ALTO</strong> (14 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>RSPP - RISCHIO MEDIO</strong> (10 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>RSPP - RISCHIO BASSO</strong> (6 ore)</p><p style=\"margin:0; margin-bottom:6px\"><strong>ANTINCENDIO LIVELLO 1,2,3&nbsp; </strong>(2, 5, 8 ore)</p><p style=\"margin:0\"><strong>PRIMO SOCCORSO GRUPPO A, B-C </strong>(6, 4 ore)</p></div></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table><table class=\"row row-5\" align=\"center\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td><table class=\"row-content stack\" align=\"center\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"635\" style=\"background-color:#fff; border-radius:0; color:#000; width:635px; margin:0 auto\"><tbody><tr><td class=\"column column-1\" width=\"100%\" style=\"font-weight:400; text-align:left; padding-bottom:5px; padding-top:5px; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"button_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"10\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\"><div class=\"alignment\" align=\"center\"><a href=\"https://lavoropiu.musvc3.net/e/tr?q=5%3dCZFYD%26E%3d8%26F%3d5UAY6c%26v%3dX8cCX0%26N%3doLxIz_JUvW_UE_KXuT_UM_JUvW_TJP4O.p43GvHwAy.B1_JUvW_TJAvEi%267%3dtMwOjU.r81%26Aw%3dTAY5YE%26Lw%3dU3e4hGT8c9SCcCUBcD%260%3d85lSh6lU6T08BTGXi8CSiYhZ5Yl4hVAV06h308E7f7G3D4kV7VES6aASBTB6CX8U&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\" style=\"text-decoration:none; display:inline-block; color:#fff; background-color:#009ee0; border-radius:4px; width:auto; border-top:0 solid transparent; font-weight:400; border-right:0 solid transparent; border-bottom:0 solid transparent; border-left:0 solid transparent; padding-top:5px; padding-bottom:5px; font-family:Tahoma,Verdana,Segoe,sans-serif; font-size:17px; text-align:center; word-break:keep-all\"><span style=\"padding-left:20px; padding-right:20px; font-size:17px; display:inline-block; letter-spacing:normal\"><span style=\"word-break:break-word; line-height:34px\"><strong>NON SOLO SALUTE E SICUREZZA, </strong><strong>MA UN PARTNER PER </strong></span><span style=\"word-break:break-word; line-height:34px\"><br><strong>LA FORMAZIONE HARD E SOFT DELLA TUA AZIENDA</strong></span></span></a></div></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table><table class=\"row row-6\" align=\"center\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"background-color:#e9e9e9\"><tbody><tr><td><table class=\"row-content stack\" align=\"center\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"635\" style=\"background-color:#fff; color:#333; width:635px; margin:0 auto\"><tbody><tr><td class=\"column column-1\" width=\"100%\" style=\"font-weight:400; text-align:left; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"paragraph_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"word-break:break-word\"><tbody><tr><td class=\"pad\" style=\"padding-bottom:10px; padding-left:10px; padding-right:10px\"><div style=\"color:#000; direction:ltr; font-family:Tahoma,Verdana,Segoe,sans-serif; font-size:14px; font-weight:400; letter-spacing:0; line-height:120%; text-align:center\"><p style=\"margin:0\">Per scoprire le date delle <strong>prossime edizioni</strong> e avere maggiori informazioni rispetto<br>l'<strong>offerta formativa</strong> di Lavoropiù: <strong><a href=\"https://lavoropiu.musvc3.net/e/tr?q=9%3dSYKcT%26D%3dC%26J%3dKTFcLb%261%3dbNbHbP%26M%3dtPDH5_Nkub_YU_Jcyj_TR_Nkub_XZDmR9J1L3M.yQCNoY.876_Nkub_XZ7_4wmr_DlDJ_4wmr_ElA_Jcyj_UPb_Bsev_LWE0o5R6p_Jcyj_TGXPj_4wmr_DaM6J_Nkub_XOTHm_Bsev_LWE0gyP5l3_4wmr_DaLX8_Nkub_XOUp3p1N6_Bsev_LWDba_Jcyj_TGYxfCsVq_AP9N_L0_XOlO_hD_AP9N_KERYEnXm9ha.kDrbaL.mKr_AP9N_KEK_pjR6_zYsX_pjR6_1Yp_XOlO7u3m_iBT_q7Qi_1k1wNC8xO_XOlO_h3K5r_pjR6_zN2J6_AP9N_K4h4e_q7Qi_1k1wFF3uO7_pjR6_zN1ln_AP9N_K4ibrN82tM_XOlO_h3K51_pjR6_zN2Jgk9vr_ifYO_tP_xPJe_8E_ifYO_sUrZm4xngx1.ll82bt.3ks_ifYO_sUk_qHhV_179_xPJe_9Eh_7WRG_ZGYtHJ7_ifYO_sJ9c7pYa8_7WRG_GA1wU_xPJe_84tsT_qHhV_1vGBH_ifYO_sJ9cyjTUzs_xPJe_84sKE_qHhV_1vHjU4oRa_ifYO_sJ85wwAts_7WRG_GA2UV1CjcE_LOBp_WYOELkJPCmW5.7mVC9pL95jN_HuQ9_TdjJLIpXFCs.RJ_qHhV_1vGB8_ifYO_sJ9ckdooJaIPal.D9r_7WRG_GA1wRI_qHhV_1vHjU1kZY8_7WRG_GBZd5_xPJe_9Ad0vbb5_xPJe_9Cd0v0k00lydoW1Bz_pjR6_zN1lc_AP9N_K4ibd0yuTH.tdk_q7Qi_1kzOxy_pjR6_zN2JztK0zw_q7Qi_1kzO9y_pjR6_zN2J11G99vF79zOCzw_q7Qi_1kzOw_XOlO_h3LcA3WFidwH8duK09WJj2ztjZRJE6uq99RIh4UGFeUt0exsizzuD3xOAdUpg7TO08sG_XOlO_h46tVa4o_XOlO_iB6tV9CtjkQNOVSvZ_Jcyj_TGXPb_4wmr_DaM66tYtv2.TcC_Nkub_XOTHhY_Jcyj_TGYxyL6i1Q_Nkub_XOTHsY_Jcyj_TGYxzS1i8O9gyLzg3Q_Nkub_XOTHg_Bsev_LWE0o3M4oYS4L3K7JyL1h5L2J5J5Lbt4gzv2H4x1G6M2g7y6k1wZkZK5k6Qdm4RZoYLe_Bsev_LXyQ05wL_Bsev_MfyQ0c6QNEJu3zLSD%266%3dyQCNoY.876%26EC%3dSFcKXJ%26PC%3dTLXNbDWSbHYRbI%26D%3dSYGYS3CXxarYzTn7xYoXKWnbQ5HXL3o8OSIezXoBSTrXKbLZQ3E8T4IcxYp0Kbqe&amp;mupckp=mupAtu4m8OiX0wt\" style=\"text-decoration:underline; color:#0068a5\">formazione.commerciale@lavoropiu.it</a></strong></p></div></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table><table class=\"row row-7\" align=\"center\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"background-color:#e9e9e9\"><tbody><tr><td><table class=\"row-content stack\" align=\"center\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" width=\"635\" style=\"background-color:#fff; color:#000; width:635px; margin:0 auto\"><tbody><tr><td class=\"column column-1\" width=\"100%\" style=\"font-weight:400; text-align:left; vertical-align:top; border-top:0; border-right:0; border-bottom:0; border-left:0\"><table class=\"image_block block-1\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\" style=\"width:100%\"><div class=\"alignment\" align=\"center\" style=\"line-height:10px\"><div style=\"max-width:635px\"><a href=\"https://lavoropiu.musvc3.net/e/tr?q=8%3dIZVbJ%26E%3dN%26I%3dAUQbBc%26B%3daDcSaF%26N%3d5O4I_Evcs_Pf_2tpu_Bi_Evcs_Ok7PJ.GkOBMyI6P.sM_Evcs_Ok%26n%3dFHN66P.IoM%266N%3dAWTVFa%26GN%3dBcOYJU6k4xNdJYPcJZ%265%3d7n9OWpcxdpbUVocV7IX1cpbQWATT7pTUVmWW7GZ2ZD616JTy6kbTaJX39kcObl8O&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\" tabindex=\"-1\" style=\"outline:0\"><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/1/Lavoropi%C3%B9(0).jpg\" width=\"635\" alt=\"Lavoropiù\" title=\"Lavoropiù\" style=\"display:block; height:auto; border:0; width:100%\"></a></div></div></td></tr></tbody></table><table class=\"social_block block-2\" width=\"100%\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"\"><tbody><tr><td class=\"pad\" style=\"padding-bottom:5px; padding-left:10px; padding-right:10px; text-align:center\"><div class=\"alignment\" align=\"center\"><table class=\"social-table\" width=\"138px\" border=\"0\" cellpadding=\"0\" cellspacing=\"0\" role=\"presentation\" style=\"display:inline-block\"><tbody><tr><td style=\"padding:0 7px 0 7px\"><a href=\"https://lavoropiu.musvc3.net/e/tr?q=8%3dWeTbX%26J%3dL%26I%3dOZObPh%260%3daRhQaT%26S%3d3OHND_Mo1k_XY_Plxn_Za_Mo1k_WdUHR.49x0zM0F.1M8_Mo1k_WdJvQCP0K7SDKy%26B%3d8PGTxX.BCE%26DG%3dYOb6y9vOdS%26OG%3dZUWRhMVWhQXVhR%26C%3dQYUZSCTX3c1XPCx73hU94eLaVZO0PcN9WYw0RZM94fwXzdy01BvcyhwVVCPVSDOA&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\"><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/social/circle-color/facebook.png\" width=\"32\" height=\"32\" alt=\"Facebook\" title=\"Facebook\" style=\"display:block; height:auto; border:0\"></a></td><td style=\"padding:0 7px 0 7px\"><a href=\"https://lavoropiu.musvc3.net/e/tr?q=7%3dPXSaQ%26C%3dK%26H%3dHSNaIa%269%3dZKaPZM%26L%3d2NAGC_Lhtj_WR_Ikwg_SZ_Lhtj_VW08MA21LrD.wI4_Ikwg_SZFrM9L6G3O0Gu%268%3d4LCPtT.89A%260C%3dUKXKZO5r2u%26KC%3dVQSNdIRSdMTRdN%269%3dydKYxaN5QUIYKcIVvaIVvUIauWtUP0KWuYK4u0OUN8P2MXLXv5MRzUtVvXs6ubI3&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\"><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/social/circle-color/instagram@2x.png\" width=\"32\" height=\"32\" alt=\"Instagram\" title=\"Instagram\" style=\"display:block; height:auto; border:0\"></a></td><td style=\"padding:0 7px 0 7px\"><a href=\"https://lavoropiu.musvc3.net/e/tr?q=9%3dUYWcV%26D%3dO%26J%3dMTRcNb%26C%3dbPbTbR%26M%3d6PFHG_Nmun_YW_Joyl_Td_Nmun_XbAH.H5F9AzAB.9AE_Fwor_PlyGALwFM_Nmun_XbDyRAJCL5-KD7%26z%3dEIO7w3yH5Q.J1L%267O%3dMVUWRZ%26HO%3dNbPZVTOeVXQdVY%266%3dXPTW9O4WZxVzbPb2ZSXPWMYUARbVf2YzWMUQ9U5QdwV1aUWXZ13XfNWXezWOYT7Q&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\"><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/social/circle-color/linkedin@2x.png\" width=\"32\" height=\"32\" alt=\"LinkedIn\" title=\"LinkedIn\" style=\"display:block; height:auto; border:0\"></a></td></tr></tbody></table></div></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table></td></tr></tbody></table><table align=\"center\" bgcolor=\"#ffffff\" border=\"0\" cellpadding=\"5\" cellspacing=\"0\" width=\"100%\" class=\"\"><tbody><tr><td><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/footer/trans.gif\" alt=\" \" border=\"0\" height=\"20\" style=\"display:block\"></td></tr><tr><td align=\"center\"><table border=\"0\" cellpadding=\"0\" cellspacing=\"0\"><tbody><tr><td align=\"center\" valign=\"middle\" style=\"font-size:12px; font-weight:normal; color:#999999; font-family:Arial,sans-serif\"><a href=\"https://lavoropiu.musvc3.net/e/r?q=Kr%3dA3KsL_1rVs_B2_utbq_59_1rVs_A7lZrX1.8v2lE2G.fHv_ITvY_Si91FqMnEg_KZtS_UoGu8o6u8w4h6nEw81.2vI7_ITvY_TiBm_ITvY_TgYCa9YE_ITvY_S9BmClL3_ITvY_TgT_1rVs_AWl7wC_utbq_670S7ZAa_utbq_5Yq2vA_1rVs_B50bD2iVAZ-9XGX-79BV-B70X-f6n385oa2d4j88nX%26f%3dbFZ0c%26m%3dDxL546.GnK%26lL%3d0U0TEY%26o%3dT%26w%3dR5WFSC%26H%3dEUCYEW%26w%3dT0X0WHW5XI&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\" style=\"text-decoration:underline; color:#999999; font-weight:bold; font-family:Arial,sans-serif; font-size:12px\">Gestisci la tua iscrizione</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href=\"https://lavoropiu.musvc3.net/e/r?q=Ot%3dB2OuM_zvXt_A6_wuau_70_zvXt_0Anaqb3.9u6nF1K.hIu_MVwX_Wk0_zvXt_0AtI3.6xJ6_MVwX_Wk_LYxU_Wn7E_LYxU_Wl_R9_S_08_wuau_85k7oH_zvXt_A91Vjem9_zvXt_A9yQ5V2UB_MVwX_WAR_zvXt_A9uP_zvXt_0aEF_zvXt_0a3_LYxU_WlK1_LYxU_VD_MVwX_Xi_LYxU_Vn_MVwX_Wk_c_zvXt_A63OAa4T_9a2_LYxU_VDS_wuau_88xQ_wuau_7Z4_a_wuau_70_zvXt_A6yUDd_wuau_7Z_zvX6f5it_0a_wuau_7Z8c_wuau_7Z6_MVwX_XiJ4_MVwX_WAU_-_zvXt_0a_wuau_70VhQq%26k%3ddBcEe%26i%3dG3N17A.IjN%26qN%3d6XEVAb%26t%3dV%26s%3dU0YBVH%26J%3dAXHaAZ%262%3dV6XGd9YDa0&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\" style=\"text-decoration:underline; color:#999999; font-weight:bold; font-family:Arial,sans-serif; font-size:12px\">Cancella iscrizione</a> </td></tr><tr><td><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/footer/trans.gif\" alt=\" \" border=\"0\" height=\"20\" style=\"display:block\"></td></tr><tr><td align=\"center\" valign=\"middle\" style=\"font-size:12px; font-weight:normal; color:#999999; font-family:Arial,sans-serif; line-height:16px\">Ricevi questo messaggio perché hai autorizzato Lavoropiù a inviarti comunicazioni via mail.<br>Lavoropiù SpA, Piazza San Martino 1, Bologna, 40126 IT Bologna<br>www.lavoropiu.it Tutti i nostri recapiti sono disponibili su lavoropiu.it </td></tr><tr><td><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/footer/trans.gif\" alt=\" \" border=\"0\" height=\"20\" style=\"display:block\"></td></tr><tr><td align=\"center\" valign=\"middle\" style=\"font-size:12px; font-weight:normal; color:#999999; font-family:Arial,sans-serif\">Messaggio inviato con&nbsp;<a href=\"https://lavoropiu.musvc3.net/e/tr?q=4%3dVcBXW%26H%3d4%26E%3dNX7XOf%26r%3dWQf9WS%26Q%3dkKGL_urpv_6b_EwVq_Ol_urpv_5g6clXK.Ap26HvG.zKp_InyS_ScN%26g%3dDHOy4P.JhK%266O%3d4UTW9Y%26GO%3d5aOZ2x7dCSNeCWPdCX%265%3d89VQeh4yX5RQXi7yc04NXh5UeeSRbB2RYiVPfgVP977S8B2TZiaN0A3VeeTUahZV&amp;mupckp=mupAtu4m8OiX0wt\" target=\"_blank\" style=\"text-decoration:none; font-size:12px; color:#999999; font-family:Arial,sans-serif; font-weight:bold\">MailUp<sup>®</sup></a> </td></tr></tbody></table></td></tr><tr><td><img src=\"https://lavoropiu.img.musvc3.net/static/97970/images/footer/trans.gif\" alt=\" \" border=\"0\" height=\"20\" style=\"display:block\"></td></tr></tbody></table></body></html>"
            },
            "sender": {
                "emailAddress": {
                    "name": "Lavoropiù",
                    "address": "aboutus@lavoropiu.it"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "Lavoropiù",
                    "address": "aboutus@lavoropiu.it"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [
                {
                    "emailAddress": {
                        "name": "aboutus@lavoropiu.it",
                        "address": "aboutus@lavoropiu.it"
                    }
                }
            ],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AAS9h5Hm\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEMAAAGu-CdwT8kRqVxPazNnEi9AAS-jeR_AAA=",
            "createdDateTime": "2024-02-17T09:03:06Z",
            "lastModifiedDateTime": "2024-02-17T09:03:08Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AAS9h5Hm",
            "categories": [],
            "receivedDateTime": "2024-02-17T09:03:07Z",
            "sentDateTime": "2024-02-17T09:02:27Z",
            "hasAttachments": false,
            "internetMessageId": "<PAXP250MB0517C8FC7B93FCED283C4701C8532@PAXP250MB0517.EURP250.PROD.OUTLOOK.COM>",
            "subject": "R: Posizione lavorativa GRAPHIC DESIGNER – GRAFICO WEB & DIGITAL MARKETING MANAGER",
            "bodyPreview": "Buongiorno Andrea\r\nle propongo un colloquio conoscitivo, presso la nostra sede, per il prossimo lunedì 19/02, alle ore 18:00\r\n\r\naspetto cortese conferma\r\n\r\nsaluti\r\n\r\n\r\nRoberto Parco\r\n\r\nCEO & Founder\r\n\r\n+39 035 343039 | +39 340 7880955\r\nroberto.parco@sit-w",
            "importance": "high",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBDAAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAJooPK_gCCBHmRQsS-4HuTs=",
            "conversationIndex": "AQHaYMg2mig8r6AIIEeZFCxL/ge5O7EOPn6A",
            "isDeliveryReceiptRequested": false,
            "isReadReceiptRequested": false,
            "isRead": false,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEMAAAGu%2FCdwT8kRqVxPazNnEi9AAS%2FjeR%2BAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "html",
                "content": "<html><head>\r\n<meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\"><style type=\"text/css\" style=\"display:none\">\r\n<!--\r\np\r\n\t{margin-top:0;\r\n\tmargin-bottom:0}\r\n-->\r\n</style></head><body dir=\"ltr\"><div class=\"elementToProof\" style=\"font-family:Verdana,Geneva,sans-serif; font-size:12pt; color:rgb(0,0,0)\">Buongiorno Andrea</div><div class=\"elementToProof\" style=\"font-family:Verdana,Geneva,sans-serif; font-size:12pt; color:rgb(0,0,0)\">le propongo un colloquio conoscitivo, presso la nostra sede, per il prossimo lunedì 19/02, alle ore 18:00</div><div class=\"elementToProof\" style=\"font-family:Verdana,Geneva,sans-serif; font-size:12pt; color:rgb(0,0,0)\"><br></div><div class=\"elementToProof\" style=\"font-family:Verdana,Geneva,sans-serif; font-size:12pt; color:rgb(0,0,0)\">aspetto cortese conferma</div><div class=\"elementToProof\" style=\"font-family:Verdana,Geneva,sans-serif; font-size:12pt; color:rgb(0,0,0)\"><br></div><div class=\"elementToProof\" style=\"font-family:Verdana,Geneva,sans-serif; font-size:12pt; color:rgb(0,0,0)\">saluti</div><div class=\"elementToProof\" style=\"font-family:Verdana,Geneva,sans-serif; font-size:12pt; color:rgb(0,0,0)\"><br></div><div id=\"Signature\"><div id=\"divtagdefaultwrapper\" dir=\"ltr\" style=\"font-size:12pt; color:#000000; font-family:Verdana,Geneva,sans-serif\"><table style=\"direction:ltr; background-color:rgb(255,255,255)\"><tbody><tr><td style=\"direction:ltr; word-break:break-word\"><div style=\"direction:ltr\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><br></span></div></td></tr><tr><td style=\"direction:ltr; word-break:break-word\"><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; word-break:break-word; width:30px\"></td><td style=\"direction:ltr; vertical-align:top; word-break:break-word\"><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; text-align:center; word-break:break-word\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><img width=\"100\" src=\"https://www.sit-web.it/images/firme-html/email-roberto.png\" style=\"width:100px; max-width:100px; display:block\"></span></td></tr><tr><td style=\"direction:ltr; word-break:break-word; height:30px\"></td></tr><tr><td style=\"direction:ltr; text-align:center; word-break:break-word\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><a href=\"https://www.sit-web.it\"><img width=\"100\" src=\"https://www.sit-web.it/images/firme-html/sit-soluzioni-informatiche.png\" style=\"width:100px; max-width:100px; display:block\"></a></span></td></tr></tbody></table></td><td style=\"direction:ltr; word-break:break-word; width:40px\"></td><td style=\"direction:ltr; vertical-align:middle; word-break:break-word\"><h3 style=\"direction:ltr; margin:0px; letter-spacing:0.3px; font-size:19px; color:rgb(30,43,45)\"><span style=\"font-family:Poppins,Arial,sans-serif\">Roberto Parco&nbsp;</span></h3><p style=\"direction:ltr; line-height:22px; margin:0px; font-size:16px; color:rgb(30,43,45)\"><span style=\"font-family:Poppins,Arial,sans-serif\">CEO &amp; Founder</span></p><table style=\"direction:ltr; width:274.766px\"><tbody><tr><td style=\"direction:ltr; word-break:break-word; height:20px\"></td></tr><tr><td style=\"direction:ltr; border-bottom:2px solid rgb(238,124,25); word-break:break-word; color:rgb(242,84,125); width:274.766px; height:2px\"></td></tr><tr><td style=\"direction:ltr; word-break:break-word; height:20px\"></td></tr></tbody></table><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; vertical-align:middle; word-break:break-word; width:30px\"><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; vertical-align:bottom; word-break:break-word\"><div style=\"direction:ltr; width:11px; display:block; color:rgb(242,84,125)\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><img width=\"15\" src=\"https://www.sit-web.it/images/firme-html/phone.png\" style=\"width:15px; display:block\"></span></div></td></tr></tbody></table></td><td style=\"direction:ltr; word-break:break-word; color:rgb(30,43,45)\"><div style=\"direction:ltr\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:14px; color:rgb(0,0,0)\">+39 035 343039</span><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\">&nbsp;|&nbsp;</span><span style=\"font-family:Poppins,Arial,sans-serif; font-size:14px; color:rgb(0,0,0)\">+39 340 7880955</span></div></td></tr><tr><td style=\"direction:ltr; vertical-align:middle; word-break:break-word; width:30px\"><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; vertical-align:bottom; word-break:break-word\"><div style=\"direction:ltr; width:11px; display:block; color:rgb(242,84,125)\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><img width=\"15\" src=\"https://www.sit-web.it/images/firme-html/mail.png\" style=\"width:15px; display:block\"></span></div></td></tr></tbody></table></td><td style=\"direction:ltr; word-break:break-word\"><div style=\"direction:ltr\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:14px; color:rgb(30,43,45)\">roberto.parco@sit-web.it</span></div></td></tr><tr><td style=\"direction:ltr; vertical-align:middle; word-break:break-word; width:30px\"><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; vertical-align:bottom; word-break:break-word\"><div style=\"direction:ltr; width:11px; display:block; color:rgb(242,84,125)\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><img width=\"15\" src=\"https://www.sit-web.it/images/firme-html/link.png\" style=\"width:15px; display:block\"></span></div></td></tr></tbody></table></td><td style=\"direction:ltr; word-break:break-word\"><div style=\"direction:ltr\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:14px; color:rgb(30,43,45)\">www.sit-web.it</span></div></td></tr><tr><td style=\"direction:ltr; vertical-align:middle; word-break:break-word; width:30px\"><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; vertical-align:bottom; word-break:break-word\"><div style=\"direction:ltr; width:11px; display:block; color:rgb(242,84,125)\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><img width=\"15\" src=\"https://www.sit-web.it/images/firme-html/location.png\" style=\"width:15px; display:block\"></span></div></td></tr></tbody></table></td><td style=\"direction:ltr; word-break:break-word\"><div style=\"direction:ltr\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:14px; color:rgb(30,43,45)\">Via G. Carducci, 3 - Ranica (BG)</span></div></td></tr></tbody></table></td><td style=\"direction:ltr; word-break:break-word; width:10px\"></td></tr></tbody></table></td></tr><tr><td style=\"direction:ltr; word-break:break-word; height:20px\"></td></tr><tr><td style=\"direction:ltr; word-break:break-word\"><table style=\"direction:ltr\"><tbody><tr><td style=\"direction:ltr; word-break:break-word; height:18px\"></td></tr><tr><td style=\"direction:ltr; word-break:break-word; width:16px\"></td><td style=\"direction:ltr; text-align:center; word-break:break-word\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><a href=\"https://www.agonweb.it\" class=\"ContentPasted0\"><img height=\"50\" src=\"https://www.sit-web.it/images/firme-html/agon-erp-multigestione.png\" style=\"height:50px\"></a></span></td><td style=\"direction:ltr; word-break:break-word; width:16px\"></td><td style=\"direction:ltr; text-align:center; word-break:break-word\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><a href=\"https://www.polosuite.com\" class=\"ContentPasted0\"><img height=\"50\" src=\"https://www.sit-web.it/images/firme-html/polosuite.png\" style=\"height:50px\"></a></span></td><td style=\"direction:ltr; word-break:break-word; width:18px\"></td><td style=\"direction:ltr; text-align:center; word-break:break-word\"><span style=\"font-family:Poppins,Arial,sans-serif; font-size:12pt\"><a href=\"https://www.assistanceweb.it\" class=\"ContentPasted0\"><img height=\"40\" src=\"https://www.sit-web.it/images/firme-html/assistanceweb.png\" style=\"height:40px\"></a></span></td><td style=\"direction:ltr; word-break:break-word; width:16px\"></td></tr><tr><td style=\"direction:ltr; word-break:break-word; height:18px\"></td></tr></tbody></table></td></tr><tr><td style=\"direction:ltr; word-break:break-word; height:20px\"></td></tr></tbody></table><div style=\"direction:ltr\"><br></div></div></div><div id=\"appendonsend\"></div><hr tabindex=\"-1\" style=\"display:inline-block; width:98%\"><div id=\"divRplyFwdMsg\" dir=\"ltr\"><font face=\"Calibri, sans-serif\" color=\"#000000\" style=\"font-size:11pt\"><b>Da:</b> Andrea Piscioneri &lt;andrypiscioneri@gmail.com&gt;<br><b>Inviato:</b> venerdì 16 febbraio 2024 12:06<br><b>A:</b> job sit &lt;job@sit-web.it&gt;<br><b>Oggetto:</b> Posizione lavorativa GRAPHIC DESIGNER – GRAFICO WEB &amp; DIGITAL MARKETING MANAGER</font> <div>&nbsp;</div></div><div><div dir=\"ltr\">Buongiorno mi chiamo Andrea vorrei candidarmi per la posizione di Graphic design. Sono laureato in graphic design e attualmente sono studente nella magistrale di digital design and communication&nbsp;all'accademia di belle arti LABA dove sto imparando il ramo marketing. <div>Allego il mio CV e rispettivi link per visionare il portfolio con i miei migliori progetti.</div><div>Se vi posso essere utile non esitate a contattarmi!</div><div>Andrea</div><div><br></div></div></div></body></html>"
            },
            "sender": {
                "emailAddress": {
                    "name": "Roberto Parco",
                    "address": "roberto.parco@sit-web.it"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "Roberto Parco",
                    "address": "roberto.parco@sit-web.it"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "Andrea Piscioneri",
                        "address": "andrypiscioneri@gmail.com"
                    }
                }
            ],
            "ccRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "bccRecipients": [],
            "replyTo": [],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AAS9h2MD\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEMAAAGu-CdwT8kRqVxPazNnEi9AAS-jeR9AAA=",
            "createdDateTime": "2024-02-16T11:06:38Z",
            "lastModifiedDateTime": "2024-02-16T11:06:38Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AAS9h2MD",
            "categories": [],
            "receivedDateTime": "2024-02-16T11:06:38Z",
            "sentDateTime": "2024-02-16T11:06:20Z",
            "hasAttachments": true,
            "internetMessageId": "<CABqteC+=QZQ11dSy-ADfRerEp6nrj4Ma=NGfdqQ6nvCmaCEe6g@mail.gmail.com>",
            "subject": "Posizione lavorativa GRAPHIC DESIGNER – GRAFICO WEB & DIGITAL MARKETING MANAGER",
            "bodyPreview": "Buongiorno mi chiamo Andrea vorrei candidarmi per la posizione di Graphic design. Sono laureato in graphic design e attualmente sono studente nella magistrale di digital design and communication all'accademia di belle arti LABA dove sto imparando il ramo ",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBDAAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAJooPK_gCCBHmRQsS-4HuTs=",
            "conversationIndex": "AQHaYMg2mig8r6AIIEeZFCxL/ge5Ow==",
            "isDeliveryReceiptRequested": null,
            "isReadReceiptRequested": false,
            "isRead": false,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEMAAAGu%2FCdwT8kRqVxPazNnEi9AAS%2FjeR9AAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "html",
                "content": "<html><head>\r\n<meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\"></head><body><div dir=\"ltr\">Buongiorno mi chiamo Andrea vorrei candidarmi per la posizione di Graphic design. Sono laureato in graphic design e attualmente sono studente nella magistrale di digital design and communication&nbsp;all'accademia di belle arti LABA dove sto imparando il ramo marketing.<div>Allego il mio CV e rispettivi link per visionare il portfolio con i miei migliori progetti.</div><div>Se vi posso essere utile non esitate a contattarmi!</div><div>Andrea</div><div><br></div></div></body></html>"
            },
            "sender": {
                "emailAddress": {
                    "name": "Andrea Piscioneri",
                    "address": "andrypiscioneri@gmail.com"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "Andrea Piscioneri",
                    "address": "andrypiscioneri@gmail.com"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "job sit",
                        "address": "job@sit-web.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [],
            "flag": {
                "flagStatus": "notFlagged"
            }
        },
        {
            "@odata.etag": "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AAS9hzn6\"",
            "id": "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEUAAAGu-CdwT8kRqVxPazNnEi9AAS-jiEhAAA=",
            "createdDateTime": "2024-02-15T15:19:55Z",
            "lastModifiedDateTime": "2024-02-15T15:19:55Z",
            "changeKey": "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AAS9hzn6",
            "categories": [],
            "receivedDateTime": "2024-02-15T15:19:55Z",
            "sentDateTime": "2024-02-15T15:09:44Z",
            "hasAttachments": false,
            "internetMessageId": "<61825823L13634413S71413063Z43144283Y@idehmusns>",
            "subject": "Cuscino Derila #1 in Italia",
            "bodyPreview": "Derila - Cuscino #1 in Italia, ti libera dai disturbi da russamento, muscolari e mal di testa.\r\n\r\n\r\nCuscino Derila #1 in Italia",
            "importance": "normal",
            "parentFolderId": "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBFAAAAA==",
            "conversationId": "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAGvDbNYykP5PqnurXzi6hCs=",
            "conversationIndex": "AQHaYCJta8Ns1jKQ/k+qe6tfOLqEKw==",
            "isDeliveryReceiptRequested": null,
            "isReadReceiptRequested": false,
            "isRead": false,
            "isDraft": false,
            "webLink": "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEUAAAGu%2FCdwT8kRqVxPazNnEi9AAS%2FjiEhAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
            "inferenceClassification": "focused",
            "body": {
                "contentType": "html",
                "content": "<html><head>\r\n<meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\"></head><body bgcolor=\"#77bafe\" background=\"\" style=\"\"><div align=\"center\">&nbsp;</div><div align=\"center\"><table cellspacing=\"2\" cellpadding=\"2\" width=\"716\" border=\"0\"><tbody><tr><td><div><font size=\"2\" face=\"Arial\"><div align=\"center\"><font color=\"#ffffff\" size=\"6\" face=\"Calibri\"><strong><a href=\"https://sec.noklomasst.de/i54/\" style=\"text-decoration:none\"><font color=\"#ffffff\">Derila - Cuscino #1 in Italia, ti libera dai disturbi da russamento, muscolari e mal di testa.</font></a></strong></font></div></font></div></td></tr></tbody></table></div><div align=\"center\">&nbsp;</div><div align=\"center\"><img border=\"0\" hspace=\"0\" alt=\"\" src=\"cid:e933d01da6031dc557075063ff3fab@ehmusns\" width=\"716\" height=\"660\"></div><div align=\"center\">&nbsp;</div><div align=\"center\"><font color=\"#ffffff\" size=\"5\" face=\"Calibri\"><strong><a href=\"https://sec.noklomasst.de/i55/\" style=\"text-decoration:none\"><font color=\"#ffffff\">Cuscino Derila #1 in Italia</font></a></strong></font></div><div align=\"center\">&nbsp;</div></body></html>"
            },
            "sender": {
                "emailAddress": {
                    "name": "Derila",
                    "address": "ehmusns@exemen.shop.tl"
                }
            },
            "from": {
                "emailAddress": {
                    "name": "Derila",
                    "address": "ehmusns@exemen.shop.tl"
                }
            },
            "toRecipients": [
                {
                    "emailAddress": {
                        "name": "amministrazione@sergiovezzoni.it",
                        "address": "amministrazione@sergiovezzoni.it"
                    }
                }
            ],
            "ccRecipients": [],
            "bccRecipients": [],
            "replyTo": [
                {
                    "emailAddress": {
                        "name": "Derila",
                        "address": "ehmusns@exemen.shop.tl"
                    }
                }
            ],
            "flag": {
                "flagStatus": "notFlagged"
            }
        }
    ],
    "@odata.nextLink": "https://graph.microsoft.com/v1.0/users/job@sit-web.it/messages?%24top=10&%24skip=10"
}
```

### Come leggere l'ultimo messaggio di un utente
```curl
curl --location 'https://graph.microsoft.com/v1.0/users/{YOUR_TARGET_EMAIL_ADDRESS}/mailFolders/inbox/messages?%24filter%3DreceivedDateTime+ge+2024-03-05T08%3A04%3A58Z%24orderby%3DreceivedDateTime+desc%26%24top%3D1' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {YOUR_ACCESS_TOKEN_JWT}'
```

Quest EndPoint ritornerà un array json contentente tutti i messaggi ricevuti dopo quello specifico tempo, come da esempio sottostante:

```json
{
  "@odata.etag" : "W/\"CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATH0aff\"",
  "id" : "AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu-CdwT8kRqVxPazNnEi9AAAAAAEMAAAGu-CdwT8kRqVxPazNnEi9AATJ2-e_AAA=",
  "createdDateTime" : "2024-03-05T08:44:01Z",
  "lastModifiedDateTime" : "2024-03-05T08:44:03Z",
  "changeKey" : "CQAAABYAAAAGu/CdwT8kRqVxPazNnEi9AATH0aff",
  "categories" : [ ],
  "receivedDateTime" : "2024-03-05T08:44:02Z",
  "sentDateTime" : "2024-03-05T08:44:00Z",
  "hasAttachments" : false,
  "internetMessageId" : "<DB4P250MB1008A1B38166625E57FC37A49D222@DB4P250MB1008.EURP250.PROD.OUTLOOK.COM>",
  "subject" : "EUREKA",
  "bodyPreview" : "un piccolo passo per l'uomo un grande passo per l'umanità.",
  "importance" : "normal",
  "parentFolderId" : "AQMkADM2OTFlNTg4AC1kOGY1LTQ3Y2UtYjI2OS0zOGQwNTAzMWU1MDkALgAAA54x1-J9-kZApaikPRELmSYBAAa78J3BPyRGpXE9rM2cSL0AAAIBDAAAAA==",
  "conversationId" : "AAQkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQAQAOMR_IjaQfxGkAkVuOwQ-Wk=",
  "conversationIndex" : "AQHabtlE4xH4iNpB/EaQCRW47BD9aQ==",
  "isDeliveryReceiptRequested" : false,
  "isReadReceiptRequested" : false,
  "isRead" : false,
  "isDraft" : false,
  "webLink" : "https://outlook.office365.com/owa/?ItemID=AAMkADM2OTFlNTg4LWQ4ZjUtNDdjZS1iMjY5LTM4ZDA1MDMxZTUwOQBGAAAAAACeMdfyff5GQKWopD0RC5kmBwAGu%2FCdwT8kRqVxPazNnEi9AAAAAAEMAAAGu%2FCdwT8kRqVxPazNnEi9AATJ2%2Fe%2BAAA%3D&exvsurl=1&viewmodel=ReadMessageItem",
  "inferenceClassification" : "focused",
  "body" : {
    "contentType" : "text",
    "content" : "un piccolo passo per l'uomo un grande passo per l'umanità."
  },
  "sender" : {
    "emailAddress" : {
      "name" : "job sit",
      "address" : "job@sit-web.it"
    }
  },
  "from" : {
    "emailAddress" : {
      "name" : "job sit",
      "address" : "job@sit-web.it"
    }
  },
  "toRecipients" : [ {
    "emailAddress" : {
      "name" : "job sit",
      "address" : "job@sit-web.it"
    }
  } ],
  "ccRecipients" : [ ],
  "bccRecipients" : [ ],
  "replyTo" : [ ],
  "flag" : {
    "flagStatus" : "notFlagged"
  }
}
```

# Configure Callbacks Events

## Configurare gli URI di reindirizzamento:

- specificare l'URL di richiamata (endpoint di notifica) a cui l'API Microsoft Graph invierà le notifiche.
- Questa operazione in genere può essere eseguita nel portale di Azure durante la configurazione delle impostazioni di autenticazione dell'app.

## Sottoscrizione degli eventi: 

-utilizza l'API Microsoft Graph per creare un abbonamento per gli eventi desiderati (ad esempio, nuovi messaggi) e specifica l'URL di richiamata durante la creazione dell'abbonamento.

## Crea una sottoscrizione del tuo URI di reindirizzamento per i tuoi eventi: 

- utilizza il token di accesso per inviare una richiesta POST all'endpoint delle sottoscrizioni ( https://graph.microsoft.com/v1.0/subscriptions) con i dettagli della tua sottoscrizione.
- ciò include la specifica della risorsa (ad esempio, /me/mailfolders/inbox/messages), l'URL dell'endpoint di notifica (l'URL dell'endpoint Flask) e altri parametri rilevanti.

```curl
curl -X POST "https://graph.microsoft.com/v1.0/subscriptions" \
  -H "Authorization: Bearer {YOUR_ACCESS_TOKEN_JWT}" \
  -H "Content-Type: application/json" \
  -d '{
    "changeType": "created",
    "notificationUrl": "https://your-domain-app.com/callback",
    "resource": "/me/mailfolders/inbox/messages",
    "expirationDateTime": "2024-12-31T00:00:00Z",
    "clientState": "secretClientValue"
  }'
```

NOTA: Questo invierà una notifica direttamente nel URI di callback ogni volta che riceverete un nuovo messaggio.

