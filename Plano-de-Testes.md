# Plano e Estratégia de Testes Adaptada
**Baseado na ISO-29119-3**

| Campo | Valor |
|---|---|
| **Projeto** | Budget Flow API |
| **Versão** | 1.0 |
| **Data** | 03/05/2026 |
| **Ferramenta de Automação** | Mocha + Chai + Supertest |
| **Ferramenta de Performance** | k6 |
| **Ambiente** | Node.js + Express (in-memory store) |

---

## 1. Épico e Estimativa Geral de Esforço em Testes

| Épico | Descrição | Qtd. US | Condições Mapeadas | Esforço Estimado | Prioridade |
|---|---|---|---|---|---|
| EP-01 | Segurança e Isolamento | 3 | 11 | 3 h | Alta |
| EP-02 | Gestão de Transações | 4 | 15 | 4 h | Alta |
| EP-03 | Validações e Qualidade de Dados | 5 | 18 | 4 h | Alta |
| EP-04 | Resumo Financeiro Mensal | 3 | 9 | 2 h | Alta |
| EP-05 | Alerta de Estouro de Verba | 2 | 5 | 1 h | Média |
| EP-06 | Sessão em Memória | 2 | 5 | 1 h | Média |
| EP-07 | Gestão de Usuários | 5 | 14 | 3 h | Alta |
| EP-08 | Recuperação de Senha | 2 | 6 | 1,5 h | Alta |
| EP-09 | Categorias | 1 | 2 | 0,5 h | Baixa |
| **Total** | | **27** | **85** | **20 h** | |

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|---|---|---|
| US-01 | Login com JWT | 1 h |
| US-02 | Proteção de endpoints (autorização) | 1,5 h |
| US-03 | Isolamento por user_id | 1 h |
| US-04 | Criar transação | 1 h |
| US-05 | Listar transações por mês/ano | 1 h |
| US-06 | Atualizar transação | 1 h |
| US-07 | Excluir transação | 1 h |
| US-08 | Campo `responsavel` obrigatório | 0,5 h |
| US-09 | Validação de categoria | 0,5 h |
| US-10 | Consistência de valor e tipo | 1 h |
| US-11 | Validação de descrição e data | 0,5 h |
| US-12 | Erros padronizados | 1 h |
| US-13 | Totais de entradas e despesas | 0,5 h |
| US-14 | Saldo mensal líquido | 0,5 h |
| US-15 | Resumo por pessoa e categoria | 1 h |
| US-16 | Flag automática de limite excedido | 0,5 h |
| US-17 | Consistência da flag em transições | 0,5 h |
| US-18 | Persistência em memória | 0,5 h |
| US-19 | ID incremental global na sessão | 0,5 h |
| US-20 | Cadastro de usuário | 0,5 h |
| US-21 | Listar usuários | 0,5 h |
| US-22 | Buscar usuário por id | 0,5 h |
| US-23 | Alterar senha própria | 0,5 h |
| US-24 | Ativar/desativar usuário (soft delete) | 0,5 h |
| US-25 | Solicitar token de recuperação de senha | 0,5 h |
| US-26 | Redefinir senha com token de recuperação | 1 h |
| US-27 | Listar categorias disponíveis | 0,5 h |

---

## 3. Condições de Teste e Camadas

---

**US-01: Login com JWT**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-1.1.01 | POST /auth/login com username e senha válidos | 200 + `token` JWT (string) no corpo | API |
| CT-1.1.02 | POST /auth/login com senha incorreta | 401 + campo `erro` no corpo | API |
| CT-1.1.03 | POST /auth/login com username inexistente | 401 + campo `erro` no corpo | API |
| CT-1.1.04 | POST /auth/login com usuário com `active: false` | 401 sem indicação do motivo | API |
| CT-1.1.05 | Token JWT decodificado após login bem-sucedido | Payload contém `user_id` e `username` | API |

---

**US-02: Proteção de endpoints**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-1.2.01 | Requisição sem header Authorization em qualquer rota protegida | 401 com `erro: "Acesso não autorizado."` | API |
| CT-1.2.02 | Requisição com token inválido/adulterado em qualquer rota protegida | 401 com `erro: "Acesso não autorizado."` | API |
| CT-1.2.03 | Usuário com `active: false` usando token válido emitido antes da desativação | 401 | API |
| CT-1.2.04 | Token válido e usuário ativo acessando rota protegida | Requisição processada normalmente (2xx ou 4xx de negócio) | API |

---

**US-03: Isolamento por user_id**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-1.3.01 | Usuário A lista GET /transactions após Usuário B criar transações | Retorna apenas transações do Usuário A (lista vazia) | API |
| CT-1.3.02 | Usuário B consulta GET /summary/:mes/:ano com dados apenas do Usuário A no período | Retorna totais zerados para o Usuário B | API |
| CT-1.3.03 | Usuário A tenta PUT /transactions/:id de transação do Usuário B | 404 | API |
| CT-1.3.04 | Usuário A tenta DELETE /transactions/:id de transação do Usuário B | 404 | API |

---

**US-04: Criar transação**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-2.4.01 | POST /transactions com payload válido (todos os campos corretos) | 201 + corpo com os dados da transação criada | API |
| CT-2.4.02 | Resposta do POST /transactions bem-sucedido | Corpo inclui campo `id` numérico gerado automaticamente | API |
| CT-2.4.03 | POST /transactions com `valor` inválido (zero, negativo ou acima do limite) | 400 com campo `erro` | API |
| CT-2.4.04 | POST /transactions com `tipo` diferente de ENTRADA ou SAIDA | 400 com campo `erro` | API |

---

**US-05: Listar transações por mês/ano**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-2.5.01 | GET /transactions?mes=4&ano=2024 com transações em abril e maio cadastradas | Retorna apenas as transações de abril/2024 | API |
| CT-2.5.02 | GET /transactions com token de usuário diferente do que criou as transações | Retorna lista vazia (isolamento) | API |
| CT-2.5.03 | GET /transactions sem o parâmetro `mes` | 400 com campo `erro` | API |
| CT-2.5.04 | GET /transactions sem o parâmetro `ano` | 400 com campo `erro` | API |

---

**US-06: Atualizar transação**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-2.6.01 | PUT /transactions/:id com id existente do próprio usuário e payload válido | 200 + dados atualizados no corpo | API |
| CT-2.6.02 | PUT /transactions/:id com id inexistente | 404 com `erro: "ID de transação inexistente."` | API |
| CT-2.6.03 | PUT /transactions/:id com id de transação de outro usuário | 404 | API |
| CT-2.6.04 | PUT /transactions/:id com payload inválido (ex: responsavel vazio) | 400 com campo `erro` | API |

---

**US-07: Excluir transação**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-2.7.01 | DELETE /transactions/:id com id existente do próprio usuário | 204 sem corpo | API |
| CT-2.7.02 | DELETE /transactions/:id com id inexistente | 404 com `erro: "ID de transação inexistente."` | API |
| CT-2.7.03 | DELETE /transactions/:id com id de transação de outro usuário | 404 | API |
| CT-2.7.04 | Criar nova transação após deletar a anterior | Novo id é maior que o id excluído (não reutilizado) | API |

---

**US-08: Campo `responsavel` obrigatório**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-3.8.01 | POST /transactions com `responsavel: null` | 400 com `erro` mencionando "responsavel" | API |
| CT-3.8.02 | POST /transactions com `responsavel: ""` (string vazia) | 400 com `erro` mencionando "responsavel" | API |
| CT-3.8.03 | POST /transactions com `responsavel: "   "` (só espaços) | 400 com `erro` mencionando "responsavel" | API |
| CT-3.8.04 | POST /transactions com `responsavel` válido preenchido | Processamento segue normalmente (201) | API |

---

**US-09: Validação de categoria**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-3.9.01 | POST /transactions com `categoria: ""` (vazia) | 400 com campo `erro` | API |
| CT-3.9.02 | POST /transactions com `categoria: "CategoriaInexistente"` | 400 com campo `erro` | API |
| CT-3.9.03 | POST /transactions com `categoria: "Outros"` (válida) | 201 com transação criada | API |

---

**US-10: Consistência de valor e tipo**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-3.10.01 | POST /transactions com `valor: 0` | 400 com campo `erro` mencionando "valor" | API |
| CT-3.10.02 | POST /transactions com `valor: -100` | 400 com campo `erro` mencionando "valor" | API |
| CT-3.10.03 | POST /transactions com `valor: 1000000001` (acima do limite) | 400 com campo `erro` | API |
| CT-3.10.04 | POST /transactions com `tipo: "INVALIDO"` | 400 com `erro: "O campo 'tipo' deve ser ENTRADA ou SAIDA."` | API |
| CT-3.10.05 | GET /summary após criar transação ENTRADA de 5000 | `total_entradas` inclui 5000 no saldo positivo | API |
| CT-3.10.06 | GET /summary após criar transação SAIDA de 1500 | `total_despesas` inclui 1500 e saldo é reduzido | API |

---

**US-11: Validação de descrição e data**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-3.11.01 | POST /transactions com `descricao: ""` (vazia) | 400 com campo `erro` | API |
| CT-3.11.02 | POST /transactions com `data: "15/04/2024"` (formato inválido) | 400 com campo `erro` mencionando "data" | API |
| CT-3.11.03 | POST /transactions com `descricao` e `data` válidos | Processamento segue normalmente (201) | API |

---

**US-12: Erros padronizados**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-3.12.01 | Qualquer erro de validação de campo | 400 com mensagem clara no campo `erro` | API |
| CT-3.12.02 | Token ausente ou inválido em rota protegida | 401 com `erro: "Acesso não autorizado."` | API |
| CT-3.12.03 | Acesso a recurso com id inexistente | 404 | API |
| CT-3.12.04 | Método HTTP não suportado na rota (ex: PATCH /transactions) | 405 com campo `erro` e header `Allow` com métodos válidos | API |
| CT-3.12.05 | Requisição para rota inexistente (ex: GET /nao-existe) | 404 | API |

---

**US-13: Totais de entradas e despesas**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-4.13.01 | GET /summary/:mes/:ano com transações ENTRADA no período | `total_entradas` igual à soma dos valores ENTRADA do período | API |
| CT-4.13.02 | GET /summary/:mes/:ano com transações SAIDA no período | `total_despesas` igual à soma dos valores SAIDA do período | API |
| CT-4.13.03 | GET /summary com transações de dois usuários no mesmo período | Totais consideram apenas transações do user_id do token | API |

---

**US-14: Saldo mensal líquido**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-4.14.01 | GET /summary com entradas e saídas no período | `saldo_mensal = total_entradas - total_despesas` | API |
| CT-4.14.02 | GET /summary após criar, editar e excluir transações no período | Saldo é recalculado corretamente a cada consulta | API |

---

**US-15: Resumo por pessoa e categoria**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-4.15.01 | GET /summary com SAIDAs de responsáveis diferentes (Alice e Bob) | `resumo_por_pessoa` com total de SAIDA por responsável | API |
| CT-4.15.02 | GET /summary com SAIDAs de mesmos responsáveis em categorias diferentes | `resumo_por_pessoa_categoria` agrupado por responsável → categoria | API |

---

**US-16: Flag automática de limite excedido**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-5.16.01 | GET /summary com `saldo_mensal < 0` | `is_limite_excedido: true` | API |
| CT-5.16.02 | GET /summary com `saldo_mensal >= 0` | `is_limite_excedido: false` | API |
| CT-5.16.03 | GET /summary após operações que alteram o sinal do saldo | Flag reflete o estado atual do saldo | API |

---

**US-17: Consistência da flag em transições**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-5.17.01 | Flag `false` → criar SAIDA que torna o saldo negativo → consultar summary | `is_limite_excedido` muda para `true` | API |
| CT-5.17.02 | Flag `true` → excluir SAIDA que recupera saldo positivo → consultar summary | `is_limite_excedido` muda para `false` | API |

---

**US-18: Persistência em memória**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-6.18.01 | Criar transações e consultar via GET /transactions na mesma sessão | Dados retornam corretamente enquanto servidor está rodando | API |
| CT-6.18.02 | Verificar /api-docs quanto à documentação do comportamento volátil | Documentação menciona que dados são resetados ao reiniciar | Exploratório |

---

**US-19: ID incremental global na sessão**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-6.19.01 | Primeira transação criada após reset do servidor | `id` retornado é 1 | API |
| CT-6.19.02 | Criar duas transações em sequência | Id da segunda é id da primeira + 1 | API |
| CT-6.19.03 | Deletar transação com id N e criar nova transação | Novo id é maior que N (id excluído não é reutilizado) | API |

---

**US-20: Cadastro de usuário**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-7.20.01 | POST /users com username e password novos | 201 + perfil com `id`, `username`, `active: true` sem campo `password` | API |
| CT-7.20.02 | POST /users com username já existente | 409 com `erro: "Usuário já cadastrado."` | API |

---

**US-21 e US-22: Listar e buscar usuários**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-7.21.01 | GET /users com token válido | 200 + array de usuários sem campo `password` em nenhum item | API |
| CT-7.22.01 | GET /users/:id com id existente | 200 + objeto `{ id, username, active }` | API |
| CT-7.22.02 | GET /users/:id com id inexistente | 404 com `erro: "Usuário não encontrado."` | API |

---

**US-23: Alterar senha própria**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-7.23.01 | PATCH /users/password com `current_password` correta e `new_password` válida | 200 com `mensagem: "Senha atualizada com sucesso."` | API |
| CT-7.23.02 | Login com senha antiga após troca de senha | 401 (senha antiga não funciona) | API |
| CT-7.23.03 | Login com nova senha após troca | 200 + token JWT | API |
| CT-7.23.04 | PATCH /users/password com `current_password` incorreta | 400 ou 401 com campo `erro` | API |

---

**US-24: Ativar/desativar usuário**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-7.24.01 | PATCH /users/:id/status com `active: false` | 200 + usuário com `active: false`; login subsequente retorna 401 | API |
| CT-7.24.02 | PATCH /users/:id/status com `active: true` após desativação | 200 + usuário com `active: true`; login subsequente retorna 200 | API |

---

**US-25 e US-26: Recuperação de senha**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-8.25.01 | POST /users/forgot-password com username existente | 200 + `reset_token` (string > 10 chars) + `expires_in_seconds` (number) | API |
| CT-8.25.02 | POST /users/forgot-password com username inexistente | 404 com campo `erro` | API |
| CT-8.26.01 | POST /users/reset-password com `reset_token` válido e `new_password` | 200 com `mensagem: "Senha redefinida com sucesso."` | API |
| CT-8.26.02 | Login com senha antiga após reset bem-sucedido | 401 (senha antiga não funciona) | API |
| CT-8.26.03 | POST /users/reset-password com `reset_token` inválido/adulterado | 400 com `erro: "Token de recuperação inválido."` | API |
| CT-8.26.04 | POST /users/reset-password com token expirado (após 15 min) | 400 com campo `erro` | API |

---

**US-27: Listar categorias**

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-9.27.01 | GET /categories com token válido | 200 + array não vazio; cada item com `group` (string) e `options` (array) | API |
| CT-9.27.02 | Verificar se as categorias retornadas incluem todos os valores usados nos testes | Categorias como "Aluguel/Financiamento" e "Outros" estão presentes | Exploratório |

---

## 4. Missões de Teste Exploratório

Cada missão define um charter com objetivo, área e duração sugerida, aplicando a heurística **VADER** como guia de cobertura exploratória:

| Dimensão | O que observar |
|---|---|
| **V — Verbs** | Quais verbos HTTP são permitidos e quais devem ser rejeitados (405) em cada endpoint |
| **A — Authorization** | Token ausente, inválido, expirado, usuário inativo, restrições de acesso entre usuários |
| **D — Data** | Tipagem dos campos, formato das respostas, tamanho dos payloads, estrutura do JSON |
| **E — Errors** | Códigos de status corretos para cada cenário de erro e mensagens padronizadas |
| **R — Responsiveness** | Tempo de resposta, comportamento sob carga, fail fast, concorrência |

---

> **Missão 1 — Limites de Valor em Transações**
>
> **Objetivo:** Explorar os limites exatos de validação do campo `valor`.
> **Área:** POST /transactions e PUT /transactions/:id
> **Duração:** 30 min
>
> | VADER | Pontos de exploração |
> |---|---|
> | **V** | POST e PUT são os únicos verbos que aceitam payload de transação; PATCH e GET no path `/:id` devem retornar 405 |
> | **A** | Token obrigatório em ambos; token inválido deve retornar 401 antes de qualquer validação de valor |
> | **D** | `valor` como string numérica, float com muitas casas decimais, `null`, array; tipagem deve ser `number` na resposta |
> | **E** | 400 para valor = 0, negativo, acima de 1.000.000.000; mensagem de erro deve mencionar o campo `valor` |
> | **R** | Tempo de resposta da validação deve ser consistente independente do valor enviado |

---

> **Missão 2 — Comportamento do Summary em Cenários Extremos**
>
> **Objetivo:** Verificar a consistência do resumo financeiro em cenários não cobertos nos testes automatizados.
> **Área:** GET /summary/:mes/:ano
> **Duração:** 30 min
>
> | VADER | Pontos de exploração |
> |---|---|
> | **V** | Apenas GET é permitido; POST/PUT/DELETE no mesmo path devem retornar 405 |
> | **A** | Summary de Bob com dados apenas de Alice no período deve retornar totais zerados, não 403 |
> | **D** | Tipagem dos campos de retorno (`number` para totais, `boolean` para flag); saldo negativo com sinal; estrutura de `resumo_por_pessoa_categoria` |
> | **E** | Mês/ano sem transações → todos os totais zerados e `is_limite_excedido: false`; saldo exatamente zero → flag `false` |
> | **R** | Latência do cálculo consolidado com grande volume de transações no período |

---

> **Missão 3 — Caracteres Especiais e Entradas Inesperadas**
>
> **Objetivo:** Verificar a robustez da API frente a entradas fora do padrão.
> **Área:** POST /transactions (campos `descricao` e `responsavel`)
> **Duração:** 30 min
>
> | VADER | Pontos de exploração |
> |---|---|
> | **V** | POST é o verbo correto; enviar GET com body não deve causar comportamento inesperado |
> | **A** | Token deve ser exigido mesmo com payload malformado; 401 antes de 400 |
> | **D** | Strings com `<script>`, `"`, `\n`, `\0`, emojis, > 1000 chars; JSON malformado; campo extra desconhecido no payload |
> | **E** | 400 com mensagem controlada para qualquer campo inválido; sem vazamento de stack trace na resposta |
> | **R** | Tempo de resposta não deve degradar com payloads muito grandes |

---

> **Missão 4 — Documentação vs Comportamento Real**
>
> **Objetivo:** Comparar o Swagger em /api-docs com o comportamento real da API.
> **Área:** GET /api-docs/
> **Duração:** 30 min
>
> | VADER | Pontos de exploração |
> |---|---|
> | **V** | Cada verbo documentado no Swagger deve funcionar; verbos não documentados devem retornar 405 com header `Allow` correto |
> | **A** | Endpoints marcados como públicos não exigem token; endpoints protegidos retornam 401 sem token |
> | **D** | Schemas documentados refletem a estrutura real das respostas; campos obrigatórios/opcionais corretos; exemplos do Swagger são válidos |
> | **E** | Códigos de erro documentados (400, 401, 404, 405) correspondem ao comportamento real da API |
> | **R** | Swagger UI carrega em tempo aceitável; "Try it out" responde corretamente |

---

> **Missão 5 — Sequência de Operações no Saldo**
>
> **Objetivo:** Validar a flag `is_limite_excedido` em ciclos rápidos de criação, edição e exclusão.
> **Área:** POST/PUT/DELETE /transactions + GET /summary
> **Duração:** 30 min
>
> | VADER | Pontos de exploração |
> |---|---|
> | **V** | POST, PUT, DELETE e GET em sequência; PATCH em `/transactions` deve retornar 405 |
> | **A** | Transições de flag de Alice não afetam o summary de Bob; token do usuário errado → 404 ao tentar operar transação alheia |
> | **D** | Integridade dos agrupamentos `resumo_por_pessoa` após múltiplas edições de `responsavel`; `saldo_mensal` recalculado corretamente a cada operação |
> | **E** | Flag deve transitar corretamente: `false → true` ao tornar saldo negativo; `true → false` ao recuperar saldo; saldo = 0 mantém flag `false` |
> | **R** | Tempo de resposta do summary após encadear muitas operações deve permanecer estável |

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|---|---|---|
| **Load Test** | k6: rampa 0→10→20→0 VUs em ~2 min (`loadTest.test.js`) | p95 `http_req_duration` < 500 ms; taxa de erros < 5% |
| **Stress Test** | k6: rampa 0→10→30→50→0 VUs em ~3 min (`stressTest.test.js`) | p95 `http_req_duration` < 500 ms; taxa de erros < 5% |
| **Soak Test** | k6: 10 VUs constantes por 6 min (`soakTest.test.js`) | p95 < 600 ms; sem degradação progressiva; sem memory leak observável |
| **Spike Test** | k6: pico repentino 0→100→0 VUs em ~2,5 min (`spikeTest.test.js`) | Sistema se recupera após o pico; taxa de erros < 5% durante o pico |
| **Segurança — Autenticação** | Tentar acessar todos os endpoints protegidos sem token e com token adulterado | 401 em todos os casos |
| **Segurança — Isolamento** | Tentar acessar/modificar recursos de outro usuário com token válido próprio | 404 em todos os casos (sem vazar dados do outro usuário) |
| **Segurança — Exposição de senha** | Verificar todos os endpoints que retornam dados de usuário | Campo `password` nunca presente nas respostas |

---

## 6. Automação de Testes

Testes implementados com **Mocha + Chai + Supertest** em `api/test/automation/`.

| ID | Condição | Resultado Esperado | Arquivo |
|---|---|---|---|
| AT-01 | Login com credenciais válidas | 200 + token | `login.test.js` |
| AT-02 | Login com senha incorreta | 401 | `login.test.js` |
| AT-03 | Login com username inexistente | 401 | `login.test.js` |
| AT-04 | Todas as rotas protegidas sem token | 401 (test dinâmico por rota) | `autorizacao.test.js` |
| AT-05 | Todas as rotas protegidas com token inválido | 401 (test dinâmico por rota) | `autorizacao.test.js` |
| AT-06 | GET /transactions — lista vazia sem transações | 200 + array vazio | `transacoes.test.js` |
| AT-07 | POST /transactions com payload válido | 201 + transação com id | `transacoes.test.js` |
| AT-08 | IDs de transações são incrementais | id2 = id1 + 1 | `transacoes.test.js` |
| AT-09 | Isolamento: Alice não vê transações de Bob | Lista vazia para Alice | `transacoes.test.js` |
| AT-10 | PUT /transactions/:id com id válido | 200 + dados atualizados | `transacoes.test.js` |
| AT-11 | DELETE /transactions/:id com id válido | 204 | `transacoes.test.js` |
| AT-12 | IDs excluídos não são reutilizados | Novo id > id excluído | `transacoes.test.js` |
| AT-13 | Filtragem por mês/ano retorna apenas o período correto | 1 transação de abril | `transacoes.test.js` |
| AT-14 | PUT com id inexistente | 404 | `transacoes.test.js` |
| AT-15 | DELETE com id inexistente | 404 | `transacoes.test.js` |
| AT-16 | `responsavel` nulo, vazio ou só espaços | 400 com "responsavel" no erro | `transacoes.test.js` |
| AT-17 | `valor` zero ou negativo | 400 com "valor" no erro | `transacoes.test.js` |
| AT-18 | `tipo` inválido | 400 com mensagem exata | `transacoes.test.js` |
| AT-19 | `data` fora do formato YYYY-MM-DD | 400 | `transacoes.test.js` |
| AT-20 | `categoria` válida ("Outros") é aceita | 201 | `transacoes.test.js` |
| AT-21 | GET /summary — totais corretos (entradas, despesas, saldo) | Valores calculados corretamente | `geral.test.js` |
| AT-22 | GET /summary — saldo negativo tem valor negativo | `saldo_mensal < 0` | `geral.test.js` |
| AT-23 | GET /summary — `is_limite_excedido: true` quando saldo < 0 | Flag ativada | `geral.test.js` |
| AT-24 | GET /summary — `is_limite_excedido: false` quando saldo >= 0 | Flag desativada | `geral.test.js` |
| AT-25 | GET /summary — `resumo_por_pessoa` e `resumo_por_pessoa_categoria` corretos | Agrupamentos corretos | `geral.test.js` |
| AT-26 | GET /summary — recalcula após criar, editar e excluir transações | Totais atualizados a cada operação | `geral.test.js` |
| AT-27 | GET /categories — retorna array com `group` e `options` | 200 + estrutura correta | `geral.test.js` |
| AT-28 | Métodos não permitidos em diversas rotas | 405 + header `Allow` | `geral.test.js` |
| AT-29 | Rota inexistente | 404 | `geral.test.js` |
| AT-30 | GET /api-docs/ retorna Swagger UI em HTML | 200 + content-type html | `geral.test.js` |
| AT-31 | POST /users — cadastro de novo usuário | 201 sem `password` | `usuarios.test.js` |
| AT-32 | POST /users — username duplicado | 409 | `usuarios.test.js` |
| AT-33 | GET /users — lista usuários sem expor senha | 200 + sem campo `password` | `usuarios.test.js` |
| AT-34 | GET /users/:id — usuário existente e inexistente | 200 / 404 | `usuarios.test.js` |
| AT-35 | POST /users/forgot-password — gera token | 200 + `reset_token` | `usuarios.test.js` |
| AT-36 | POST /users/reset-password — redefine senha com token válido | 200; senha antiga → 401; nova → 200 | `usuarios.test.js` |
| AT-37 | POST /users/reset-password — token inválido | 400 | `usuarios.test.js` |
| AT-38 | PATCH /users/password — troca senha do próprio usuário | 200; senha antiga → 401; nova → 200 | `usuarios.test.js` |
| AT-39 | PATCH /users/:id/status — desativa e ativa usuário | Login bloqueado/liberado conforme status | `usuarios.test.js` |
| AT-40 | OPTIONS /auth/login com header `Origin` — preflight CORS | Status 200 ou 204 + header `access-control-allow-origin` presente | `geral.test.js` |
| AT-41 | GET /users com header `Origin` — request simples CORS | 200 + header `access-control-allow-origin` presente na resposta | `geral.test.js` |
| AT-42 | Middleware de erro com exceção lançada numa rota de teste | 500 + `erro` contendo "Erro interno" | `geral.test.js` |
| AT-43 | Login com usuário `active: false` (DL-01) | 401 + campo `erro` | `login.test.js` |
| AT-44 | Token válido de usuário recém-desativado em rota protegida (DL-02) | 401 + campo `erro` | `autorizacao.test.js` |
| AT-45 | GET /summary de bob com transações apenas de alice no período (DL-03) | 200 + todos os totais zerados | `geral.test.js` |
| AT-46 | GET /transactions sem parâmetro `mes` (DL-04) | 400 + campo `erro` | `transacoes.test.js` |
| AT-47 | GET /transactions sem parâmetro `ano` (DL-04) | 400 + campo `erro` | `transacoes.test.js` |
| AT-48 | POST /transactions com `valor: 1000000001` (DL-05) | 400 + campo `erro` mencionando "valor" | `transacoes.test.js` |
| AT-49 | PATCH /users/password com `current_password` incorreta (DL-06) | 400 ou 401 + campo `erro` | `usuarios.test.js` |
| AT-50 | POST /users/forgot-password com username inexistente (DL-07) | 404 + campo `erro` | `usuarios.test.js` |

> **Total de cenários automatizados: 84**
> AT-04 e AT-05 são gerados dinamicamente para 10 rotas protegidas × 2 cenários cada (sem token e com token inválido), gerando 20 casos de teste a partir de 2 entradas na tabela.

**Comando para executar todos os testes:**
```bash
cd api && npm test
```

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável (contexto) | Status |
|---|---|---|---|
| `alice` / `alice123` | Usuário pré-cadastrado (seed) | Usuário principal dos testes | Seed em `users.js` |
| `bob` / `bob123` | Usuário pré-cadastrado (seed) | Usuário secundário para testes de isolamento | Seed em `users.js` |
| `carol` / `carol123` | Usuário criado nos testes | Validação de cadastro de novo usuário | Criado em runtime |
| Transação padrão (`criarTransacao()`) | Factory de transação | Payload base reutilizável nos testes de transações | `helpers/transacaoFactory.js` |
| `{ descricao: "Aluguel", valor: 1500, tipo: "SAIDA", categoria: "Aluguel/Financiamento", responsavel: "Lucas", data: "2024-04-05" }` | Transação SAIDA | Cenários de summary e validação | `fixtures/postTransacao.json` |
| `{ descricao: "Salário", valor: 5000, tipo: "ENTRADA", responsavel: "Alice", data: "2024-04-05" }` | Transação ENTRADA | Cálculo de saldo positivo e `is_limite_excedido: false` | Criado inline nos testes |
| `reset_token` gerado por `/users/forgot-password` | Token temporário (15 min) | Fluxo de recuperação de senha | Gerado em runtime |
| Token JWT de alice | JWT Bearer | Autorização dos endpoints protegidos | Obtido via `helpers/autenticacao.js` |
| `token.invalido.aqui` | String inválida | Validação de rejeição de token adulterado | Hard-coded nos testes |
| `mes=4, ano=2024` | Query params de período | Filtragem de transações e summary de abril/2024 | Constante nos testes |

---

## 8. Defeitos Conhecidos

Lacunas identificadas entre os critérios de aceitação documentados e a cobertura atual dos testes automatizados.

| ID | Defeito / Lacuna | Camada |
|---|---|---|
| DL-08 | **CT-8.26.04 pendente:** reset de senha com token expirado não é testado (requer mock de tempo ou espera real de 15 min) | API |
