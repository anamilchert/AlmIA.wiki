# Requisitos e histórias de usuário

## Requisitos funcionais

| ID | Requisito |
|---|---|
| RF01 | Receber mensagens de pacientes pelo WhatsApp por webhook. |
| RF02 | Responder automaticamente pela IA, com base nas configurações da clínica. |
| RF03 | Reconhecer o paciente pelo telefone e chamá-lo pelo nome. |
| RF04 | Cadastrar o paciente durante a conversa (nome e data de nascimento) quando for agendar. |
| RF05 | Consultar horários livres por data, especialidade e médico. |
| RF06 | Agendar consulta pela IA, como particular ou por convênio, validando os convênios aceitos. |
| RF07 | Classificar o assunto de cada conversa (agendamento, convênios, valores, entre outros). |
| RF08 | Detectar casos que exigem humano (sintomas físicos, emergências, reclamações) e encaminhar a conversa. |
| RF09 | Notificar no dashboard as conversas aguardando atendente. |
| RF10 | Permitir que o atendente responda a conversa pelo painel. |
| RF11 | Encerrar conversas fora do escopo da clínica e bloquear novas mensagens por 24 horas. |
| RF12 | Bloquear números configurados (ex.: cobranças) no webhook. |
| RF13 | Listar, buscar, criar e excluir conversas. |
| RF14 | Listar, criar, importar por planilha e excluir pacientes, com histórico (timeline, conversas e agendamentos). |
| RF15 | Listar, criar, alterar status e excluir agendamentos. |
| RF16 | Configurar a clínica: dados gerais, horários, convênios, especialidades, médicos (valor da consulta e convênios aceitos), preparo de exames e mensagens do bot. |
| RF17 | Exibir métricas no dashboard: conversas do dia, percentual resolvido pela IA, handoffs, tempo médio de resposta, volume por hora e assuntos da semana. |
| RF18 | Finalizar automaticamente agendamentos vencidos. |

## Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF01 | Aplicação publicada em ambiente público, com HTTPS. |
| RNF02 | Arquitetura em camadas no back-end (rotas, controllers, services, models, utils). |
| RNF03 | Segredos e credenciais somente em variáveis de ambiente. |
| RNF04 | Cobertura de testes de 75% no back-end e 25% no front-end. |
| RNF05 | Pipeline de CI/CD com testes, análise estática e deploy automático do front-end. |
| RNF06 | Falha da IA ou do classificador não pode deixar o paciente sem atendimento: a conversa vai para humano. |
| RNF07 | Política de privacidade pública, em conformidade com a LGPD. |
| RNF08 | Interface responsiva, com feedback de carregamento e de erro. |

## Histórias de usuário

| ID | História | Critério de aceite |
|---|---|---|
| HU01 | Como paciente, quero tirar dúvidas sobre horários e convênios pelo WhatsApp, para não precisar ligar. | A IA responde com os dados cadastrados da clínica. |
| HU02 | Como paciente, quero marcar consulta pelo WhatsApp, para agendar sem esperar atendimento. | A IA oferece horários livres, confirma e o agendamento aparece na agenda. |
| HU03 | Como paciente, quero informar meu convênio, para saber se meu médico o atende. | A IA só aceita convênios cadastrados e informa os do médico. |
| HU04 | Como paciente com sintoma, quero falar com uma pessoa, para ter atenção adequada. | A conversa é encaminhada a humano sem interromper o diálogo. |
| HU05 | Como recepcionista, quero ver as conversas que aguardam atendente, para responder primeiro os casos urgentes. | O dashboard lista os handoffs com motivo e urgência. |
| HU06 | Como recepcionista, quero responder o paciente pelo painel, para continuar a conversa no mesmo canal. | A mensagem do atendente chega ao WhatsApp do paciente. |
| HU07 | Como recepcionista, quero consultar o histórico do paciente, para atendê-lo com contexto. | A tela mostra timeline, conversas e agendamentos. |
| HU08 | Como gestor da clínica, quero cadastrar médicos, valores e convênios, para a IA informar dados corretos. | A alteração vale na próxima resposta da IA. |
| HU09 | Como gestor, quero ver métricas do atendimento, para avaliar o ganho da automação. | O dashboard mostra os indicadores do dia e da semana. |
| HU10 | Como recepcionista, quero importar pacientes por planilha, para não digitar um a um. | Os pacientes da planilha são criados e listados. |