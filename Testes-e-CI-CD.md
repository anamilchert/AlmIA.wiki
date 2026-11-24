# Testes e CI/CD

## Testes

| Camada | Ferramenta | Meta de cobertura | Comando |
|---|---|---|---|
| Back-end | Jest | 75% | `npm run test:coverage` (em `server/`) |
| Front-end | Vitest e Testing Library | 25% | `npm run test:coverage` (em `client/`) |

O back-end tem 18 suítes e mais de 200 testes, com cobertura acima de 90% de linhas. Os testes exercitam regras de negócio: bloqueio de números, convênio e particular no agendamento da IA, marcadores de encaminhamento a humano e de encerramento, contexto enviado à IA, métricas do dashboard, entre outras. As chamadas externas (OpenAI e WhatsApp) são simuladas com mocks.

## Pipeline (GitHub Actions)

Arquivo: `.github/workflows/ci.yml`, executado em pull requests e em push na `main`.

| Job | O que faz |
|---|---|
| Back-end | Instala dependências, roda os testes com cobertura e publica o relatório |
| Front-end | Roda os testes com cobertura, gera o build com `VITE_API_URL` e publica o `dist` |
| SonarCloud | Análise estática e de segurança dos dois projetos, usando a cobertura dos jobs anteriores |
| Deploy do front-end | Somente na `main`: envia o `dist` para a Hostinger |

Um teste que falha interrompe o job e impede a análise do Sonar. O deploy do front-end depende apenas do job Front-end.

## Análise estática

SonarCloud, projeto `anamilchert_AlmIA`, com Quality Gate exigindo cobertura mínima no código novo e nota A em segurança. A configuração está em `sonar-project.properties`.

## Fluxo de trabalho no Git

- Branches `feature/*`, `fix/*`, `chore/*` e `test/*`, integradas por pull request com revisão.
- Commits no formato Conventional Commits: `tipo(escopo): descrição`.