# Budget-Flow API

---

## Mapa de Épicos

| ID | Épico | Objetivo | Prioridade |
|---|---|---|---|
| EP-01 | Segurança e Isolamento | Garantir acesso autenticado e segregação por user_id | Alta |
| EP-02 | Gestão de Transações | Entregar CRUD completo com rastreabilidade | Alta |
| EP-03 | Validações e Qualidade de Dados | Bloquear dados inválidos e padronizar erros | Alta |
| EP-04 | Resumo Financeiro Mensal | Consolidar totais e saldo por período | Alta |
| EP-05 | Alerta de Estouro de Verba | Sinalizar risco financeiro automaticamente | Média |
| EP-06 | Sessão em Memória | Definir comportamento volátil e IDs na sessão | Média |
| EP-07 | Gestão de Usuários | Cadastro, consulta e manutenção de contas | Alta |
| EP-08 | Recuperação de Senha | Redefinição autônoma via token temporário | Alta |
| EP-09 | Categorias | Listagem de categorias disponíveis para classificação | Baixa |

---

## Cobertura de Endpoints por Épico e User Story

| Endpoint | Épico | User Story |
|---|---|---|
| `POST /auth/login` | EP-01 | US-01 |
| `GET /users` | EP-01, EP-07 | US-02, US-21 |
| `GET /users/:id` | EP-01, EP-07 | US-02, US-22 |
| `PATCH /users/password` | EP-01, EP-07 | US-02, US-23 |
| `PATCH /users/:id/status` | EP-01, EP-07 | US-02, US-24 |
| `POST /users` | EP-07 | US-20 |
| `POST /users/forgot-password` | EP-08 | US-25 |
| `POST /users/reset-password` | EP-08 | US-26 |
| `GET /transactions` | EP-01, EP-02 | US-02, US-05 |
| `POST /transactions` | EP-01, EP-02 | US-02, US-04 |
| `PUT /transactions/:id` | EP-01, EP-02 | US-02, US-06 |
| `DELETE /transactions/:id` | EP-01, EP-02 | US-02, US-07 |
| `GET /summary/:mes/:ano` | EP-01, EP-04, EP-05 | US-02, US-13, US-14, US-15, US-16, US-17 |
| `GET /categories` | EP-01, EP-09 | US-02, US-27 |

---

## EP-01 - Segurança e Isolamento

Objetivo: proteger os endpoints com JWT e impedir acesso entre usuários diferentes.

### US-01 - Login com JWT
Como usuário, quero autenticar com username e senha para obter token e acessar a API com segurança.

Endpoints relacionados:
- POST /auth/login

Critérios de aceitação:
1. Dado credenciais válidas, Quando envio POST /auth/login, Então recebo 200 com token JWT.
2. Dado credenciais inválidas, Quando envio POST /auth/login, Então recebo 401.
3. Dado usuário com active = false, Quando envio POST /auth/login, Então recebo 401.
4. Dado token emitido, Quando decodificado, Então contém user_id e username.
5. Dado token com validade de 8h expirado, Quando acesso endpoint protegido, Então recebo 401.

### US-02 - Proteção de endpoints
Como usuário autenticado, quero que endpoints de negócio exijam token para impedir acesso indevido.

Endpoints relacionados:
- GET /users
- GET /users/:id
- PATCH /users/password
- PATCH /users/:id/status
- GET /transactions
- POST /transactions
- PUT /transactions/:id
- DELETE /transactions/:id
- GET /summary/:mes/:ano
- GET /categories

Critérios de aceitação:
1. Dado requisição sem token, Quando acesso endpoint protegido, Então recebo 401 com "Acesso não autorizado.".
2. Dado token inválido ou adulterado, Quando acesso endpoint protegido, Então recebo 401 com "Acesso não autorizado.".
3. Dado usuário com active = false mesmo com token válido, Quando acesso endpoint protegido, Então recebo 401.
4. Dado token válido e usuário ativo, Quando acesso endpoint protegido, Então requisição é processada.

### US-03 - Isolamento por user_id
Como usuário, quero visualizar somente meus dados para impedir vazamento entre contas.

Endpoints relacionados:
- GET /transactions
- GET /summary/:mes/:ano
- PUT /transactions/:id
- DELETE /transactions/:id

Critérios de aceitação:
1. Dado dados do usuário A e B, Quando usuário A lista transações, Então vê apenas dados de A.
2. Dado dados do usuário A e B, Quando usuário B consulta summary, Então vê apenas dados de B.
3. Dado tentativa de editar transação de outro usuário pelo id, Quando envio PUT/DELETE, Então retorno é 404.

---

## EP-02 - Gestão de Transações

Objetivo: permitir criação, leitura, atualização e exclusão de lançamentos com ID incremental global.

### US-04 - Criar transação
Como usuário, quero registrar entrada ou saida com responsavel para controlar o orçamento mensal.

Endpoints relacionados:
- POST /transactions

Critérios de aceitação:
1. Dado payload válido, Quando envio POST /transactions, Então recebo 201 com transação criada.
2. Dado criação valida, Quando resposta retorna, Então inclui id gerado automaticamente.
3. Dado valor inválido ou tipo inválido, Quando envio criação, Então recebo 400.

### US-05 - Listar transações por mes/ano
Como usuário, quero listar transações filtradas por mes e ano (via query string) para analisar um período específico.

Endpoints relacionados:
- GET /transactions?mes={mes}&ano={ano}

Critérios de aceitação:
1. Dado mes e ano informados como query params, Quando envio GET /transactions, Então retorno apenas transações do período.
2. Dado token válido, Quando consulto listagem, Então resultado respeita user_id do token.
3. Dado ausência de mes ou ano, Quando envio requisição, Então recebo 400.

### US-06 - Atualizar transação
Como usuário, quero atualizar uma transação para corrigir informações incorretas.

Endpoints relacionados:
- PUT /transactions/:id

Critérios de aceitação:
1. Dado id existente do próprio usuário, Quando envio PUT /transactions/:id, Então recebo 200 com dados atualizados.
2. Dado id inexistente ou de outro usuário, Quando envio atualização, Então recebo 404.
3. Dado payload inválido, Quando envio atualização, Então recebo 400.

### US-07 - Excluir transação
Como usuário, quero excluir transações indevidas mantendo a rastreabilidade de IDs.

Endpoints relacionados:
- DELETE /transactions/:id

Critérios de aceitação:
1. Dado id existente do próprio usuário, Quando envio DELETE /transactions/:id, Então recebo 204.
2. Dado id inexistente ou de outro usuário, Quando envio DELETE, Então recebo 404.
3. Dado exclusão realizada, Quando nova transação é criada, Então id excluído não é reutilizado.

---

## EP-03 - Validações e Qualidade de Dados

Objetivo: garantir integridade das transações e previsibilidade para consumidores da API.

> Regras aplicadas dentro de: POST /transactions e PUT /transactions/:id

### US-08 - Campo responsavel obrigatório
Como usuário, quero ser impedido de salvar transação sem responsavel para garantir rastreabilidade.

Critérios de aceitação:
1. Dado responsavel nulo, vazio ou so com espaços, Quando envio POST/PUT, Então recebo 400.
2. Dado responsavel válido, Quando envio POST/PUT, Então processamento segue normalmente.

### US-09 - Validação de categoria
Como usuário, quero ser impedido de usar categoria fora da lista permitida.

Critérios de aceitação:
1. Dado categoria vazia ou nula, Quando envio POST/PUT, Então recebo 400.
2. Dado categoria fora da lista de categorias válidas, Quando envio POST/PUT, Então recebo 400.
3. Dado categoria valida, Quando envio POST/PUT, Então processamento segue normalmente.

### US-10 - Consistência de valor e tipo
Como usuário, quero que valor seja sempre positivo e limitado e que o tipo determine o impacto no saldo.

Critérios de aceitação:
1. Dado valor igual a zero ou negativo, Quando envio payload, Então recebo 400.
2. Dado valor acima de 1.000.000.000, Quando envio payload, Então recebo 400.
3. Dado tipo diferente de ENTRADA ou SAIDA, Quando envio payload, Então recebo 400.
4. Dado tipo ENTRADA, Quando resumo é calculado, Então valor soma no saldo.
5. Dado tipo SAIDA, Quando resumo é calculado, Então valor subtrai no saldo.

### US-11 - Validação de descrição e data
Como usuário, quero que descrição e data sejam obrigatórias e no formato correto.

Critérios de aceitação:
1. Dado descrição vazia, Quando envio POST/PUT, Então recebo 400.
2. Dado data fora do formato YYYY-MM-DD, Quando envio POST/PUT, Então recebo 400.
3. Dado descrição e data válidas, Quando envio POST/PUT, Então processamento segue normalmente.

### US-12 - Erros padronizados
Como consumidor da API, quero erros padronizados para facilitar integração e testes.

Critérios de aceitação:
1. Dado erro de validação, Quando API responde, Então status e 400 com mensagem clara no campo "erro".
2. Dado token ausente/inválido, Quando API responde, Então status e 401 com "Acesso não autorizado.".
3. Dado id inexistente, Quando API responde, Então status e 404.
4. Dado metodo não permitido, Quando API responde, Então status e 405 com header Allow.
5. Dado rota inexistente, Quando API responde, Então status e 404.

---

## EP-04 - Resumo Financeiro Mensal

Objetivo: consolidar entradas, saidas e saldo líquido do mes para suporte a decisão.

### US-13 - Totais de entradas e despesas
Como usuário, quero visualizar totais do mes para entender meu fluxo financeiro.

Endpoints relacionados:
- GET /summary/:mes/:ano

Critérios de aceitação:
1. Dado mes/ano informados, Quando chamo GET /summary/:mes/:ano, Então retorno contém total_entradas correto.
2. Dado mes/ano informados, Quando chamo GET /summary/:mes/:ano, Então retorno contém total_despesas correto.
3. Dado token válido, Quando resumo é calculado, Então considera apenas transações do user_id.

### US-14 - Saldo mensal líquido
Como usuário, quero ver o saldo mensal líquido para saber se fechei no positivo ou negativo.

Endpoints relacionados:
- GET /summary/:mes/:ano

Critérios de aceitação:
1. Dado totais calculados, Quando resumo retorna, Então saldo_mensal = total_entradas - total_despesas.
2. Dado alteracao em transações, Quando resumo é consultado novamente, Então saldo e recalculado.

### US-15 - Resumo por pessoa e categoria
Como usuário, quero consolidado por responsavel e categoria para comparar contribuições e gastos.

Endpoints relacionados:
- GET /summary/:mes/:ano

Critérios de aceitação:
1. Dado transações com multiplos responsaveis, Quando chamo summary, Então retorno inclui resumo_por_pessoa com totais de SAIDA por responsavel.
2. Dado agregacao por responsavel, Quando validada, Então retorno inclui resumo_por_pessoa_categoria agrupado por responsavel e categoria.

---

## EP-05 - Alerta de Estouro de Verba

Objetivo: sinalizar automaticamente quando o saldo mensal estiver negativo.

### US-16 - Flag automática de limite excedido
Como usuário, quero indicacao automática de saldo negativo para agir rápidamente.

Endpoints relacionados:
- GET /summary/:mes/:ano

Critérios de aceitação:
1. Dado saldo_mensal < 0, Quando resumo é retornado, Então is_limite_excedido = true.
2. Dado saldo_mensal >= 0, Quando resumo é retornado, Então is_limite_excedido = false.
3. Dado recalculo do summary, Quando executado, Então flag reflete o estado atual.

### US-17 - Consistência da flag em transições
Como usuário, quero que a flag mude corretamente após criar, editar e excluir lançamentos.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/:id
- DELETE /transactions/:id
- GET /summary/:mes/:ano

Critérios de aceitação:
1. Dado flag false, Quando nova saida deixa saldo negativo, Então flag muda para true.
2. Dado flag true, Quando ajustes recuperam saldo, Então flag muda para false.
3. Dado operacoes sequenciais, Quando resumo final é consultado, Então estado da flag é consistente.

---

## EP-06 - Sessão em Memória

Objetivo: explicitar comportamento volátil do sistema e rastreabilidade via ID incremental durante a sessão.

### US-18 - Persistência em memória
Como usuário, aceito armazenamento volátil para uma execução simples e rápida.

Endpoints relacionados:
- POST /transactions
- GET /transactions
- GET /summary/:mes/:ano

Critérios de aceitação:
1. Dado servidor em execução, Quando crio transações, Então dados ficam em memória.
2. Dado reinício do servidor, Quando consulto dados, Então transações anteriores não existem mais.
3. Dado documentação da API, Quando consultada, Então comportamento volátil está explícito no /api-docs.

### US-19 - ID incremental global na sessão
Como usuário, quero IDs sequenciais unicos na sessão para rastreabilidade dos lançamentos.

Endpoints relacionados:
- POST /transactions

Critérios de aceitação:
1. Dado primeira criação da sessão, Quando transação é criada, Então id inicial é 1.
2. Dado nova criação na mesma sessão, Quando transação é criada, Então id incrementa de forma monotona.
3. Dado exclusão de transação, Quando nova criação ocorre, Então id excluído não é reutilizado (nextId nunca regride).

---

## EP-07 - Gestão de Usuários

Objetivo: permitir cadastro, consulta e manutenção de contas sem expor senhas.

### US-20 - Cadastro de usuário
Como visitante, quero me registrar com username e senha para acessar a API.

Endpoints relacionados:
- POST /users

Critérios de aceitação:
1. Dado username e password válidos, Quando envio POST /users, Então recebo 201 com perfil sem campo password.
2. Dado username ja existente, Quando envio POST /users, Então recebo 409.
3. Dado username com espaços, Quando cadastrado, Então username é armazenado com trim aplicado.

### US-21 - Listagem de usuários
Como usuário autenticado, quero listar usuários para visualizar quem tem acesso ao sistema.

Endpoints relacionados:
- GET /users

Critérios de aceitação:
1. Dado token válido, Quando envio GET /users, Então recebo 200 com array de usuários sem campo password.
2. Dado usuário na lista, Quando retornado, Então contém id, username e active.

### US-22 - Busca de usuário por ID
Como usuário autenticado, quero buscar um usuário específico pelo id.

Endpoints relacionados:
- GET /users/:id

Critérios de aceitação:
1. Dado id existente, Quando envio GET /users/:id, Então recebo 200 com dados do usuário sem password.
2. Dado id inexistente, Quando envio GET /users/:id, Então recebo 404.

### US-23 - Troca de senha própria
Como usuário autenticado, quero trocar minha senha informando a senha atual e a nova.

Endpoints relacionados:
- PATCH /users/password

Critérios de aceitação:
1. Dado senha atual correta e nova senha valida, Quando envio PATCH /users/password, Então recebo 200.
2. Dado senha atual incorreta, Quando envio PATCH /users/password, Então recebo 400.
3. Dado usuário com active = false, Quando tenta trocar senha, Então recebo 403 ou 401.

### US-24 - Ativação e desativação de usuário
Como usuário autenticado, quero alterar o status de outro usuário sem remove-lo do sistema (soft delete).

Endpoints relacionados:
- PATCH /users/:id/status

Critérios de aceitação:
1. Dado id existente e active = false, Quando envio PATCH /users/:id/status, Então usuário é desativado e retorno é 200.
2. Dado id existente e active = true, Quando envio PATCH /users/:id/status, Então usuário é reativado e retorno é 200.
3. Dado id inexistente, Quando envio PATCH /users/:id/status, Então recebo 404.
4. Dado usuário desativado, Quando tenta fazer login, Então recebo 401.

---

## EP-08 - Recuperação de Senha

Objetivo: permitir redefinição autônoma de senha via token temporário sem suporte humano.

### US-25 - Solicitação de token de recuperação
Como usuário que esqueceu a senha, quero solicitar um token temporário para redefinir minha senha.

Endpoints relacionados:
- POST /users/forgot-password

Critérios de aceitação:
1. Dado username existente e usuário ativo, Quando envio POST /users/forgot-password, Então recebo 200 com reset_token e expires_in_seconds (900s = 15 min).
2. Dado username inexistente, Quando envio POST /users/forgot-password, Então recebo 404.
3. Dado usuário com active = false, Quando solicita reset, Então recebo 403 ou erro adequado.

### US-26 - Redefinição de senha com token
Como usuário, quero redefinir minha senha usando o token recebido.

Endpoints relacionados:
- POST /users/reset-password

Critérios de aceitação:
1. Dado token válido e dentro do prazo, Quando envio POST /users/reset-password, Então senha é atualizada e recebo 200.
2. Dado token inválido ou incorreto, Quando envio POST /users/reset-password, Então recebo 400.
3. Dado token expirado (após 15 min), Quando envio POST /users/reset-password, Então recebo 400 e token é invalidado.
4. Dado nova senha igual a senha atual, Quando envio POST /users/reset-password, Então recebo 400.
5. Dado redefinição bem-sucedida, Quando tento login com senha antiga, Então recebo 401.

---

## EP-09 - Categorias

Objetivo: disponibilizar lista de categorias válidas agrupadas por tema para classificação de transações.

### US-27 - Listagem de categorias
Como usuário autenticado, quero consultar as categorias disponíveis agrupadas por tema para classificar corretamente minhas transações.

Endpoints relacionados:
- GET /categories

Critérios de aceitação:
1. Dado token válido, Quando envio GET /categories, Então recebo 200 com array de grupos.
2. Dado cada grupo retornado, Quando validado, Então contém campo group (string) e options (array de strings).
3. Dado categoria utilizada em transação, Quando validada, Então deve estar presente na lista retornada por /categories.

---

## Definição de Pronto (DoD) para épicos

1. Todas as user stories do épico com critérios de aceite testáveis.
2. Cobertura de testes para fluxos felizes e de erro.
3. Endpoints documentados com exemplos de request/response.
4. Validações alinhadas com RFs e RNs do PRD.
5. Sem regressão nos calculos de summary e na segurança JWT.

### Exemplo de evidências para aprovar o DoD

1. User stories com critérios testáveis
- Evidencia esperada: cada US com critérios no formato Dado/Quando/Então e resultado verificável por status HTTP e payload.
- Exemplo: US-20 valida cadastro com retorno 201 e ausência do campo password.

2. Cobertura de testes felizes e de erro
- Evidencia esperada: pelo menos 1 teste de fluxo feliz e 1 de erro por endpoint principal.
- Exemplo fluxo feliz: POST /transactions com payload válido retorna 201.
- Exemplo fluxo de erro: POST /transactions com responsavel vazio retorna 400.

3. Endpoints com request/response documentados
- Evidencia esperada: documentação de cada endpoint com exemplo de entrada e saida, incluindo codigos 2xx e 4xx relevantes.
- Exemplo: GET /summary/:mes/:ano com response contendo total_entradas, total_despesas, saldo_mensal e is_limite_excedido.

4. Validações alinhadas com RF e RN
- Evidencia esperada: matriz de rastreabilidade ligando regras do PRD aos testes.
- Exemplo de rastreio:
- responsavel obrigatório validado em POST/PUT /transactions.
- valor positivo e impacto controlado por tipo ENTRADA/SAIDA.
- id incremental não reutilizado após DELETE.
- token JWT contém user_id e username, validade 8h.
- reset token TTL de 15 min (900 segundos).

5. Sem regressão em summary e JWT
- Evidencia esperada: suite de regressão executada após mudancas com 100% de sucesso nos cenarios criticos.
- Exemplo de cenarios minimos:
- Security: acesso sem token e com token inválido retorna 401.
- Summary: saldo_mensal = total_entradas - total_despesas e flag is_limite_excedido coerente com saldo.
- Isolamento: usuário A não ve dados do usuário B.



