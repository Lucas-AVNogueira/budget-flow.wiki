# Budget Flow API

API REST para controle financeiro compartilhado entre pessoas.
Inclui o código da API e uma suíte completa de testes cobrindo integração, segurança e performance.

> Frontend separado: https://github.com/Lucas-AVNogueira/budget-flow-frontend

---

## Visão Geral

Inspirada em planilhas financeiras reais, a API permite identificar o **responsável** por cada lançamento — possibilitando saber exatamente quanto cada membro contribuiu para receitas ou gerou em despesas no mês.

Desenvolvida com **Node.js 18+ + Express 4**, autenticação via **JWT** (8h de validade) e armazenamento volátil em memória (dados resetam ao reiniciar o servidor).

---

## Funcionalidades

| Área | O que a API oferece |
|---|---|
| Autenticação | Login com JWT; todos os endpoints protegidos por Bearer Token |
| Transações | CRUD completo com filtro por mês/ano; tipo ENTRADA ou SAIDA |
| Responsável | Campo obrigatório em cada transação — identifica quem gerou o gasto |
| Resumo mensal | Totais de entradas, despesas, saldo líquido e agrupamento por responsável/categoria |
| Alerta de saldo | Flag `is_limite_excedido` ativada automaticamente quando o saldo fica negativo |
| Usuários | Cadastro, listagem, alteração de senha, ativação/desativação e recuperação de senha |
| Categorias | Lista de categorias válidas para classificar cada transação |

---

## Como Rodar

```bash
cd api
npm install
npm run dev       # hot reload — http://localhost:3001
```

Documentação interativa: http://localhost:3001/api-docs

Usuários de seed disponíveis:

| Usuário | Senha |
|---|---|
| alice | alice123 |
| bob | bob123 |

---

## Testes

```bash
cd api
npm test                  # resultado no terminal (84 testes)
npm run test:report       # relatório HTML em mochawesome-report/
```

Testes de performance com k6 (requer a API rodando):

| Cenário | Comando |
|---|---|
| Load (até 20 VUs) | `k6 run api/test/performance/loadTest.test.js` |
| Stress (até 50 VUs) | `k6 run api/test/performance/stressTest.test.js` |
| Soak (10 VUs × 6 min) | `k6 run api/test/performance/soakTest.test.js` |
| Spike (0 → 100 VUs) | `k6 run api/test/performance/spikeTest.test.js` |

---

## Variáveis de Ambiente

Copie .env.example para `api/.env`:

| Variável | Padrão | Descrição |
|---|---|---|
| `PORT` | `3001` | Porta da API |
| `JWT_SECRET` | — | Obrigatório em produção |
| `CORS_ORIGIN` | `*` | Origens permitidas (separe por vírgula) |
| `BASE_URL` | `http://localhost:3001` | Usada pelos scripts k6 |

---

## Páginas da Wiki

- Epicos e User Stories
- Plano de Testes
- Product Requirements Document
