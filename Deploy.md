# Deploy

## Variáveis de ambiente

### Back-end (Railway)

| Variável | Uso |
|---|---|
| `MONGODB_URI` | Conexão com o MongoDB Atlas |
| `OPENAI_API_KEY` | Chave da OpenAI |
| `OPENAI_MODEL_CONVERSA` | Modelo usado nas conversas |
| `OPENAI_MODEL_CLASSIFICADOR` | Modelo do classificador |
| `OPENAI_BASE_URL` | Endpoint da OpenAI (opcional) |
| `WHATSAPP_TOKEN` | Token permanente do usuário do sistema da Meta |
| `WHATSAPP_PHONE_ID` | Identificador do número no WhatsApp Cloud API |
| `WHATSAPP_VERIFY_TOKEN` | Token de verificação do webhook |
| `NUMEROS_BLOQUEADOS` | Lista de números ignorados, separados por vírgula |

### Front-end

| Variável | Uso |
|---|---|
| `VITE_API_URL` | URL do back-end; fixada no build pelo pipeline |

### Secrets do GitHub Actions

`SONAR_TOKEN`, `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`, `FTP_DIR`.

## Rodar localmente

```bash
git clone https://github.com/anamilchert/AlmIA.git
cd AlmIA/server
npm install
npm run dev
```

```bash
cd AlmIA/client
npm install
npm run dev
```

Crie `server/.env` com as variáveis do back-end e `client/.env` com `VITE_API_URL=http://localhost:5000`. O back-end sobe na porta 5000.

## Back-end no Railway

1. Conectar o repositório ao serviço no Railway, com o diretório raiz `server`.
2. Cadastrar as variáveis de ambiente da tabela acima.
3. O Railway executa `npm start` (`node server.js`) a cada push na `main`.
4. Conferir `GET /api/health`, que deve responder `{"status":"ok"}`.

## Front-end na Hostinger

O deploy é automático pelo GitHub Actions, no job **Deploy do front-end (Hostinger)**:

1. O job `client` roda testes e `npm run build`, com `VITE_API_URL` apontando para o Railway.
2. O artefato `dist` é enviado por FTP para a pasta `public_html` (`FTP_DIR=./`).
3. O arquivo `.htaccess` redireciona as rotas do React para o `index.html`.

O deploy só roda em push na `main`.

## WhatsApp

1. App criado na Meta for Developers, publicado em modo ativo, com a política de privacidade em `https://almia.pro/privacidade.html`.
2. Webhook da Meta apontado para o n8n, com o token de verificação.
3. No n8n, o workflow responde ao desafio da Meta (GET) e repassa as mensagens (POST) ao `/api/whatsapp/webhook` do back-end.
4. O back-end responde ao paciente pela Graph API, usando `WHATSAPP_TOKEN` e `WHATSAPP_PHONE_ID`.

## Reverter uma versão com problema

- **Back-end:** no Railway, em Deployments, escolher o deploy anterior e clicar em Redeploy.
- **Front-end:** reverter o commit na `main` (`git revert`) e dar push; o pipeline publica a versão anterior.