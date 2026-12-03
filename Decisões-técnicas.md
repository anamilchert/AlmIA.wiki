# Decisões técnicas

| Decisão | Motivo |
|---|---|
| Monorepo com `client/` e `server/` | Um único repositório, um pipeline, histórico unificado. |
| Back-end em camadas (rotas, controllers, services, models) | Separação de responsabilidades e facilidade de teste. |
| MongoDB Atlas | Conversas guardam listas de mensagens; documentos aninhados combinam com esse modelo. |
| Front-end e back-end na Hostinger | Os dois no mesmo provedor, dentro do plano de hospedagem contratado (Web Apps com Node.js e Express). O back-end foi migrado do Railway em dezembro de 2026. Vercel e Netlify estão vetadas pelas diretrizes do curso. |
| n8n apenas como porta de entrada do WhatsApp | Facilita a verificação do webhook da Meta; toda a regra de negócio permanece no back-end. |
| Prompt da IA dentro do `openaiService.js` | Mantém o prompt junto das ferramentas de agenda que ele usa. |
| A IA sempre responde e não se identifica como IA | Decisão de produto validada com a clínica: a conversa deve fluir como atendimento normal. |
| Encaminhamento a humano em silêncio | O paciente não é interrompido; o dashboard avisa a equipe. |
| Marcadores `[HUMANO]` e `[ENCERRAR]` na resposta da IA | A IA sinaliza que não sabe responder ou que o assunto está fora do escopo; o back-end interpreta e age. |
| Encerramento definitivo por 24 horas em conversas fora de escopo | Evita uso do número como assistente genérico e spam. |
| Todos os médicos atendem particular; convênios por médico | Reflete a operação real da clínica parceira. |
| Bloqueio de números por variável de ambiente | Ignora cobranças e números indesejados sem mexer no código. |
| Autenticação adiada | Foco inicial nos fluxos de negócio; um identificador fixo do proprietário (`OWNER_ID_TESTE`) isola os dados até a implantação de login. |
| Cobertura mínima de 75% no back-end | Exigência da linha Web Apps, verificada no CI. |