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

Quest EndPoint ritornerà un array json contentente tutti i messaggi del utente


