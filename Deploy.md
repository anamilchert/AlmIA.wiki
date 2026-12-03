## Variáveis de ambiente adicionadas (autenticação, CORS e monitoramento)

Configuradas na Hostinger (Sites → Web Apps → app do back-end → Variáveis de ambiente).

| Variável | Obrigatória | Descrição | Exemplo |
|---|---|---|---|
| `JWT_SECRET` | Sim | Segredo de assinatura dos tokens de login. Mínimo de 16 caracteres; recomendado 32 ou mais. Sem ele (ou com valor curto), o login retorna erro 500. | (gerado, ver abaixo) |
| `WHATSAPP_OWNER_ID` | Sim | Clínica (`ownerId`) à qual o webhook do WhatsApp atribui as mensagens recebidas. | `owner-teste-001` |
| `CORS_ORIGINS` | Não | Origens autorizadas a chamar a API, separadas por vírgula. Se ausente, usa `https://almia.pro`, `https://www.almia.pro` e `http://localhost:5173`. | `https://almia.pro,https://www.almia.pro` |
| `NEW_RELIC_LICENSE_KEY` | Não* | Chave INGEST - LICENSE do New Relic. Sem ela, o agente de monitoramento não é iniciado. | (chave de 40 caracteres) |
| `NEW_RELIC_APP_NAME` | Não* | Nome do app no painel do New Relic. | `almia-api` |
| `NEW_RELIC_NO_CONFIG_FILE` | Não* | Configura o agente apenas por variáveis de ambiente. | `true` |
| `NEW_RELIC_LOG` | Não* | Envia o log do agente para a saída padrão (visível nos logs de execução da Hostinger). | `stdout` |

\* Necessárias apenas para ativar o monitoramento. O agente exige Node.js 22.16 ou superior; em versões anteriores ele não inicia (o erro aparece nos logs, mas a API continua no ar).

### Gerar o `JWT_SECRET`
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Variável do front-end (build)
| Variável | Descrição |
|---|---|
| `VITE_API_URL` | URL pública do back-end (`https://almia.almia.pro`), incorporada ao bundle na hora do build. Precisa ter o mesmo valor em três lugares: `client/.env.production`, o passo de build do `ci.yml` e as variáveis de ambiente do app `almia.pro` na Hostinger. Se estiver errada, o login não funciona. |

### Primeiro acesso
Não há cadastro pela interface. O primeiro usuário gestor é criado por script, com acesso ao banco:

```bash
cd server
node scripts/criarUsuario.js "Nome" email@exemplo.com "senha-com-8-ou-mais" gestor
```

Para redefinir uma senha:

```bash
node scripts/redefinirSenha.js email@exemplo.com "nova-senha"
```

### Verificação pós-deploy
1. `GET https://almia.almia.pro/api/health` retorna `200` com `"banco": "conectado"`.
2. O login em `almia.pro` funciona.
3. O app `almia-api` aparece em APM & Services no New Relic.

### Back-end (Hostinger)

Não é necessário cadastrar `PORT`.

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
| `VITE_API_URL` | URL do back-end (`https://almia.almia.pro`); fixada no build, nos três lugares descritos acima |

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

## Back-end na Hostinger

1. Em Sites → Web Apps → Criar site, escolher Web App e importar o repositório do GitHub (branch `main`), com o domínio `almia.almia.pro`.
2. Configurar a compilação: predefinição Express, Node.js 22.x, diretório raiz `server`, gerenciador `npm` e arquivo de entrada `server.js`.
3. Cadastrar as variáveis de ambiente das tabelas acima.
4. Conferir se o MongoDB Atlas aceita conexões da Hostinger (Network Access).
5. A cada push na `main`, a Hostinger reimplanta o back-end. Depois de alterar uma variável, usar Reimplantar em Implantações para ela valer.
6. Conferir `GET /api/health`, que deve responder `{"status":"ok","banco":"conectado"}`.
7. Atualizar no n8n a URL do webhook para `https://almia.almia.pro/api/whatsapp/webhook`.

## Front-end na Hostinger

O deploy é automático pelo GitHub Actions, no job **Deploy do front-end (Hostinger)**:

1. O job `client` roda testes e `npm run build`, com `VITE_API_URL` apontando para `https://almia.almia.pro`.
2. O artefato `dist` é enviado por FTP para a pasta `public_html` (`FTP_DIR=./`).
3. O arquivo `.htaccess` redireciona as rotas do React para o `index.html`.
4. O app `almia.pro` na Hostinger também está ligado ao GitHub e reconstrói o front-end a cada push na `main` (raiz `client`, Vite, `npm run build`), lendo `VITE_API_URL` das variáveis do próprio app.

O deploy só roda em push na `main`.

## WhatsApp

1. App criado na Meta for Developers, publicado em modo ativo, com a política de privacidade em `https://almia.pro/privacidade.html`.
2. Webhook da Meta apontado para o n8n, com o token de verificação.
3. No n8n, o workflow responde ao desafio da Meta (GET) e repassa as mensagens (POST) ao `/api/whatsapp/webhook` do back-end.
4. O back-end responde ao paciente pela Graph API, usando `WHATSAPP_TOKEN` e `WHATSAPP_PHONE_ID`.

## Reverter uma versão com problema

- **Back-end e front-end:** reverter o commit na `main` (`git revert`) e dar push; a Hostinger reimplanta a versão anterior do back-end e o pipeline publica a do front-end.