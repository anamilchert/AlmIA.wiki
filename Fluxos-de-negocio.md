# Fluxos de negócio

## Fluxo 1: atendimento e agendamento pelo WhatsApp

1. O paciente envia uma mensagem ao número da clínica.
2. A Meta entrega o evento ao n8n, que o repassa ao endpoint `/api/whatsapp/webhook` do back-end.
3. O back-end verifica se o número está bloqueado; se estiver, ignora a mensagem.
4. O back-end localiza ou cria a conversa e reconhece o paciente pelo telefone.
5. Na primeira mensagem, o classificador registra o assunto da conversa.
6. A IA responde usando o contexto da clínica; ao agendar, consulta os horários livres, pede nome e data de nascimento se o paciente for novo, pergunta particular ou convênio quando o médico atende convênio, e confirma data, horário e médico.
7. O agendamento é gravado e aparece na tela de Agendamentos.
8. A resposta é enviada ao paciente pela Graph API do WhatsApp.

```mermaid
sequenceDiagram
    participant P as Paciente
    participant M as Meta WhatsApp
    participant N as n8n
    participant B as Back-end
    participant O as OpenAI
    participant D as MongoDB
    P->>M: mensagem
    M->>N: webhook
    N->>B: POST /api/whatsapp/webhook
    B->>D: busca ou cria conversa
    B->>O: gera resposta com ferramentas de agenda
    O-->>B: resposta e agendamento
    B->>D: grava mensagem e agendamento
    B->>M: envia resposta
    M->>P: resposta
```

## Fluxo 2: encaminhamento para atendente humano

1. A IA e o classificador analisam cada mensagem.
2. Se há sintoma físico, emergência, reclamação ou a IA não sabe responder, a conversa passa para o status `humano`, com motivo e urgência.
3. A IA para de responder naquela conversa, sem avisar o paciente.
4. O dashboard destaca a conversa em "handoffs aguardando".
5. O atendente abre a conversa e responde pelo painel; a mensagem sai pelo WhatsApp.
6. Ao final, o atendente conclui a conversa.

Se a própria IA falhar ou o classificador ficar fora do ar, a conversa também vai para humano, com o motivo `falha_ia`.

## Fluxo 3: configuração da clínica que alimenta a IA

1. O gestor preenche a tela Clínica: dados gerais, horários, convênios, especialidades, médicos com valor da consulta e convênios aceitos, preparo de exames e mensagens do bot.
2. O back-end salva a configuração.
3. A cada conversa, o back-end monta o contexto da IA a partir dessa configuração.
4. A IA passa a informar valores, convênios e horários corretos, e a agenda respeita os horários de funcionamento e os convênios de cada médico.