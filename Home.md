# Almia

CRM com inteligência artificial para clínicas. Recebe as mensagens dos pacientes pelo WhatsApp, responde e agenda consultas com IA, e passa a conversa para um atendente humano quando necessário.

**Produção:** https://almia.pro
**API:** https://almia-production-e21b36f4.up.railway.app
**Repositório:** https://github.com/anamilchert/AlmIA

## Problema

Clínicas médias perdem pacientes por demora no atendimento pelo WhatsApp: perguntas repetitivas sobre horários, convênios e valores, e agendamentos feitos à mão. O Almia automatiza o que é repetitivo e mantém o humano nos casos que exigem atenção, como o atendimento por telefone e o presencial.

## Validação

Projeto validado com a clínica parceira Clínica Doutor Ortopedia.

## Páginas

- [Requisitos e histórias de usuário](Requisitos-e-historias-de-usuario)
- [Fluxos de negócio](Fluxos-de-negocio)
- [Arquitetura](Arquitetura)
- [Deploy](Deploy)
- [Testes e CI/CD](Testes-e-CI-CD)
- [Decisões técnicas](Decisoes-tecnicas)
- [Segurança, monitoramento e limitações](Seguranca-monitoramento-e-limitacoes)

## Stack

| Camada | Tecnologia |
|---|---|
| Front-end | React, Vite, react-router-dom, lucide-react |
| Back-end | Node.js, Express 5 |
| Banco de dados | MongoDB Atlas, Mongoose |
| IA | OpenAI (modelo de conversa e modelo classificador) |
| Mensageria | WhatsApp Cloud API (Meta), n8n |
| Testes | Jest (back-end), Vitest e Testing Library (front-end) |
| Qualidade | GitHub Actions, SonarCloud |
| Hospedagem | Hostinger (front-end), Railway (back-end) |
