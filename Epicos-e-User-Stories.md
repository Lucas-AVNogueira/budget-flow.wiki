# Budget-Flow API

---

## Mapa de Epicos

| ID | Epico | Objetivo | Prioridade |
|---|---|---|---|
| EP-01 | Seguranca e Isolamento | Garantir acesso autenticado e segregacao por user_id | Alta |
| EP-02 | Gestao de Transacoes | Entregar CRUD completo com rastreabilidade | Alta |
| EP-03 | Validacoes e Qualidade de Dados | Bloquear dados invalidos e padronizar erros | Alta |
| EP-04 | Resumo Financeiro Mensal | Consolidar totais e saldo por periodo | Alta |
| EP-05 | Alerta de Estouro de Verba | Sinalizar risco financeiro automaticamente | Media |
| EP-06 | Sessao em Memoria | Definir comportamento volatil e IDs na sessao | Media |
| EP-07 | Gestao de Usuarios | Cadastro, consulta e manutencao de contas | Alta |
| EP-08 | Recuperacao de Senha | Redefinicao autonoma via token temporario | Alta |
| EP-09 | Categorias | Listagem de categorias disponiveis para classificacao | Baixa |

---

## Cobertura de Endpoints por Epico e User Story

| Endpoint | Epico | User Story |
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

## EP-01 - Seguranca e Isolamento

Objetivo: proteger os endpoints com JWT e impedir acesso entre usuarios diferentes.

### US-01 - Login com JWT
Como usuario, quero autenticar com username e senha para obter token e acessar a API com seguranca.

Endpoints relacionados:
- POST /auth/login

Criterios de aceitacao:
1. Dado credenciais validas, Quando envio POST /auth/login, Entao recebo 200 com token JWT.
2. Dado credenciais invalidas, Quando envio POST /auth/login, Entao recebo 401.
3. Dado usuario com active = false, Quando envio POST /auth/login, Entao recebo 401.
4. Dado token emitido, Quando decodificado, Entao contem user_id e username.
5. Dado token com validade de 8h expirado, Quando acesso endpoint protegido, Entao recebo 401.

### US-02 - Protecao de endpoints
Como usuario autenticado, quero que endpoints de negocio exijam token para impedir acesso indevido.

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

Criterios de aceitacao:
1. Dado requisicao sem token, Quando acesso endpoint protegido, Entao recebo 401 com "Acesso não autorizado.".
2. Dado token invalido ou adulterado, Quando acesso endpoint protegido, Entao recebo 401 com "Acesso não autorizado.".
3. Dado usuario com active = false mesmo com token valido, Quando acesso endpoint protegido, Entao recebo 401.
4. Dado token valido e usuario ativo, Quando acesso endpoint protegido, Entao requisicao e processada.

### US-03 - Isolamento por user_id
Como usuario, quero visualizar somente meus dados para impedir vazamento entre contas.

Endpoints relacionados:
- GET /transactions
- GET /summary/:mes/:ano
- PUT /transactions/:id
- DELETE /transactions/:id

Criterios de aceitacao:
1. Dado dados do usuario A e B, Quando usuario A lista transacoes, Entao ve apenas dados de A.
2. Dado dados do usuario A e B, Quando usuario B consulta summary, Entao ve apenas dados de B.
3. Dado tentativa de editar transacao de outro usuario pelo id, Quando envio PUT/DELETE, Entao retorno e 404.

---

## EP-02 - Gestao de Transacoes

Objetivo: permitir criacao, leitura, atualizacao e exclusao de lancamentos com ID incremental global.

### US-04 - Criar transacao
Como usuario, quero registrar entrada ou saida com responsavel para controlar o orcamento mensal.

Endpoints relacionados:
- POST /transactions

Criterios de aceitacao:
1. Dado payload valido, Quando envio POST /transactions, Entao recebo 201 com transacao criada.
2. Dado criacao valida, Quando resposta retorna, Entao inclui id gerado automaticamente.
3. Dado valor invalido ou tipo invalido, Quando envio criacao, Entao recebo 400.

### US-05 - Listar transacoes por mes/ano
Como usuario, quero listar transacoes filtradas por mes e ano (via query string) para analisar um periodo especifico.

Endpoints relacionados:
- GET /transactions?mes={mes}&ano={ano}

Criterios de aceitacao:
1. Dado mes e ano informados como query params, Quando envio GET /transactions, Entao retorno apenas transacoes do periodo.
2. Dado token valido, Quando consulto listagem, Entao resultado respeita user_id do token.
3. Dado ausencia de mes ou ano, Quando envio requisicao, Entao recebo 400.

### US-06 - Atualizar transacao
Como usuario, quero atualizar uma transacao para corrigir informacoes incorretas.

Endpoints relacionados:
- PUT /transactions/:id

Criterios de aceitacao:
1. Dado id existente do proprio usuario, Quando envio PUT /transactions/:id, Entao recebo 200 com dados atualizados.
2. Dado id inexistente ou de outro usuario, Quando envio atualizacao, Entao recebo 404.
3. Dado payload invalido, Quando envio atualizacao, Entao recebo 400.

### US-07 - Excluir transacao
Como usuario, quero excluir transacoes indevidas mantendo a rastreabilidade de IDs.

Endpoints relacionados:
- DELETE /transactions/:id

Criterios de aceitacao:
1. Dado id existente do proprio usuario, Quando envio DELETE /transactions/:id, Entao recebo 204.
2. Dado id inexistente ou de outro usuario, Quando envio DELETE, Entao recebo 404.
3. Dado exclusao realizada, Quando nova transacao e criada, Entao id excluido nao e reutilizado.

---

## EP-03 - Validacoes e Qualidade de Dados

Objetivo: garantir integridade das transacoes e previsibilidade para consumidores da API.

> Regras aplicadas dentro de: POST /transactions e PUT /transactions/:id

### US-08 - Campo responsavel obrigatorio
Como usuario, quero ser impedido de salvar transacao sem responsavel para garantir rastreabilidade.

Criterios de aceitacao:
1. Dado responsavel nulo, vazio ou so com espacos, Quando envio POST/PUT, Entao recebo 400.
2. Dado responsavel valido, Quando envio POST/PUT, Entao processamento segue normalmente.

### US-09 - Validacao de categoria
Como usuario, quero ser impedido de usar categoria fora da lista permitida.

Criterios de aceitacao:
1. Dado categoria vazia ou nula, Quando envio POST/PUT, Entao recebo 400.
2. Dado categoria fora da lista de categorias validas, Quando envio POST/PUT, Entao recebo 400.
3. Dado categoria valida, Quando envio POST/PUT, Entao processamento segue normalmente.

### US-10 - Consistencia de valor e tipo
Como usuario, quero que valor seja sempre positivo e limitado e que o tipo determine o impacto no saldo.

Criterios de aceitacao:
1. Dado valor igual a zero ou negativo, Quando envio payload, Entao recebo 400.
2. Dado valor acima de 1.000.000.000, Quando envio payload, Entao recebo 400.
3. Dado tipo diferente de ENTRADA ou SAIDA, Quando envio payload, Entao recebo 400.
4. Dado tipo ENTRADA, Quando resumo e calculado, Entao valor soma no saldo.
5. Dado tipo SAIDA, Quando resumo e calculado, Entao valor subtrai no saldo.

### US-11 - Validacao de descricao e data
Como usuario, quero que descricao e data sejam obrigatorias e no formato correto.

Criterios de aceitacao:
1. Dado descricao vazia, Quando envio POST/PUT, Entao recebo 400.
2. Dado data fora do formato YYYY-MM-DD, Quando envio POST/PUT, Entao recebo 400.
3. Dado descricao e data validas, Quando envio POST/PUT, Entao processamento segue normalmente.

### US-12 - Erros padronizados
Como consumidor da API, quero erros padronizados para facilitar integracao e testes.

Criterios de aceitacao:
1. Dado erro de validacao, Quando API responde, Entao status e 400 com mensagem clara no campo "erro".
2. Dado token ausente/invalido, Quando API responde, Entao status e 401 com "Acesso não autorizado.".
3. Dado id inexistente, Quando API responde, Entao status e 404.
4. Dado metodo nao permitido, Quando API responde, Entao status e 405 com header Allow.
5. Dado rota inexistente, Quando API responde, Entao status e 404.

---

## EP-04 - Resumo Financeiro Mensal

Objetivo: consolidar entradas, saidas e saldo liquido do mes para suporte a decisao.

### US-13 - Totais de entradas e despesas
Como usuario, quero visualizar totais do mes para entender meu fluxo financeiro.

Endpoints relacionados:
- GET /summary/:mes/:ano

Criterios de aceitacao:
1. Dado mes/ano informados, Quando chamo GET /summary/:mes/:ano, Entao retorno contem total_entradas correto.
2. Dado mes/ano informados, Quando chamo GET /summary/:mes/:ano, Entao retorno contem total_despesas correto.
3. Dado token valido, Quando resumo e calculado, Entao considera apenas transacoes do user_id.

### US-14 - Saldo mensal liquido
Como usuario, quero ver o saldo mensal liquido para saber se fechei no positivo ou negativo.

Endpoints relacionados:
- GET /summary/:mes/:ano

Criterios de aceitacao:
1. Dado totais calculados, Quando resumo retorna, Entao saldo_mensal = total_entradas - total_despesas.
2. Dado alteracao em transacoes, Quando resumo e consultado novamente, Entao saldo e recalculado.

### US-15 - Resumo por pessoa e categoria
Como usuario, quero consolidado por responsavel e categoria para comparar contribuicoes e gastos.

Endpoints relacionados:
- GET /summary/:mes/:ano

Criterios de aceitacao:
1. Dado transacoes com multiplos responsaveis, Quando chamo summary, Entao retorno inclui resumo_por_pessoa com totais de SAIDA por responsavel.
2. Dado agregacao por responsavel, Quando validada, Entao retorno inclui resumo_por_pessoa_categoria agrupado por responsavel e categoria.

---

## EP-05 - Alerta de Estouro de Verba

Objetivo: sinalizar automaticamente quando o saldo mensal estiver negativo.

### US-16 - Flag automatica de limite excedido
Como usuario, quero indicacao automatica de saldo negativo para agir rapidamente.

Endpoints relacionados:
- GET /summary/:mes/:ano

Criterios de aceitacao:
1. Dado saldo_mensal < 0, Quando resumo e retornado, Entao is_limite_excedido = true.
2. Dado saldo_mensal >= 0, Quando resumo e retornado, Entao is_limite_excedido = false.
3. Dado recalculo do summary, Quando executado, Entao flag reflete o estado atual.

### US-17 - Consistencia da flag em transicoes
Como usuario, quero que a flag mude corretamente apos criar, editar e excluir lancamentos.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/:id
- DELETE /transactions/:id
- GET /summary/:mes/:ano

Criterios de aceitacao:
1. Dado flag false, Quando nova saida deixa saldo negativo, Entao flag muda para true.
2. Dado flag true, Quando ajustes recuperam saldo, Entao flag muda para false.
3. Dado operacoes sequenciais, Quando resumo final e consultado, Entao estado da flag e consistente.

---

## EP-06 - Sessao em Memoria

Objetivo: explicitar comportamento volatil do sistema e rastreabilidade via ID incremental durante a sessao.

### US-18 - Persistencia em memoria
Como usuario, aceito armazenamento volatil para uma execucao simples e rapida.

Endpoints relacionados:
- POST /transactions
- GET /transactions
- GET /summary/:mes/:ano

Criterios de aceitacao:
1. Dado servidor em execucao, Quando crio transacoes, Entao dados ficam em memoria.
2. Dado reinicio do servidor, Quando consulto dados, Entao transacoes anteriores nao existem mais.
3. Dado documentacao da API, Quando consultada, Entao comportamento volatil esta explicito no /api-docs.

### US-19 - ID incremental global na sessao
Como usuario, quero IDs sequenciais unicos na sessao para rastreabilidade dos lancamentos.

Endpoints relacionados:
- POST /transactions

Criterios de aceitacao:
1. Dado primeira criacao da sessao, Quando transacao e criada, Entao id inicial e 1.
2. Dado nova criacao na mesma sessao, Quando transacao e criada, Entao id incrementa de forma monotona.
3. Dado exclusao de transacao, Quando nova criacao ocorre, Entao id excluido nao e reutilizado (nextId nunca regride).

---

## EP-07 - Gestao de Usuarios

Objetivo: permitir cadastro, consulta e manutencao de contas sem expor senhas.

### US-20 - Cadastro de usuario
Como visitante, quero me registrar com username e senha para acessar a API.

Endpoints relacionados:
- POST /users

Criterios de aceitacao:
1. Dado username e password validos, Quando envio POST /users, Entao recebo 201 com perfil sem campo password.
2. Dado username ja existente, Quando envio POST /users, Entao recebo 409.
3. Dado username com espacos, Quando cadastrado, Entao username e armazenado com trim aplicado.

### US-21 - Listagem de usuarios
Como usuario autenticado, quero listar usuarios para visualizar quem tem acesso ao sistema.

Endpoints relacionados:
- GET /users

Criterios de aceitacao:
1. Dado token valido, Quando envio GET /users, Entao recebo 200 com array de usuarios sem campo password.
2. Dado usuario na lista, Quando retornado, Entao contem id, username e active.

### US-22 - Busca de usuario por ID
Como usuario autenticado, quero buscar um usuario especifico pelo id.

Endpoints relacionados:
- GET /users/:id

Criterios de aceitacao:
1. Dado id existente, Quando envio GET /users/:id, Entao recebo 200 com dados do usuario sem password.
2. Dado id inexistente, Quando envio GET /users/:id, Entao recebo 404.

### US-23 - Troca de senha propria
Como usuario autenticado, quero trocar minha senha informando a senha atual e a nova.

Endpoints relacionados:
- PATCH /users/password

Criterios de aceitacao:
1. Dado senha atual correta e nova senha valida, Quando envio PATCH /users/password, Entao recebo 200.
2. Dado senha atual incorreta, Quando envio PATCH /users/password, Entao recebo 400.
3. Dado usuario com active = false, Quando tenta trocar senha, Entao recebo 403 ou 401.

### US-24 - Ativacao e desativacao de usuario
Como usuario autenticado, quero alterar o status de outro usuario sem remove-lo do sistema (soft delete).

Endpoints relacionados:
- PATCH /users/:id/status

Criterios de aceitacao:
1. Dado id existente e active = false, Quando envio PATCH /users/:id/status, Entao usuario e desativado e retorno e 200.
2. Dado id existente e active = true, Quando envio PATCH /users/:id/status, Entao usuario e reativado e retorno e 200.
3. Dado id inexistente, Quando envio PATCH /users/:id/status, Entao recebo 404.
4. Dado usuario desativado, Quando tenta fazer login, Entao recebo 401.

---

## EP-08 - Recuperacao de Senha

Objetivo: permitir redefinicao autonoma de senha via token temporario sem suporte humano.

### US-25 - Solicitacao de token de recuperacao
Como usuario que esqueceu a senha, quero solicitar um token temporario para redefinir minha senha.

Endpoints relacionados:
- POST /users/forgot-password

Criterios de aceitacao:
1. Dado username existente e usuario ativo, Quando envio POST /users/forgot-password, Entao recebo 200 com reset_token e expires_in_seconds (900s = 15 min).
2. Dado username inexistente, Quando envio POST /users/forgot-password, Entao recebo 404.
3. Dado usuario com active = false, Quando solicita reset, Entao recebo 403 ou erro adequado.

### US-26 - Redefinicao de senha com token
Como usuario, quero redefinir minha senha usando o token recebido.

Endpoints relacionados:
- POST /users/reset-password

Criterios de aceitacao:
1. Dado token valido e dentro do prazo, Quando envio POST /users/reset-password, Entao senha e atualizada e recebo 200.
2. Dado token invalido ou incorreto, Quando envio POST /users/reset-password, Entao recebo 400.
3. Dado token expirado (apos 15 min), Quando envio POST /users/reset-password, Entao recebo 400 e token e invalidado.
4. Dado nova senha igual a senha atual, Quando envio POST /users/reset-password, Entao recebo 400.
5. Dado redefinicao bem-sucedida, Quando tento login com senha antiga, Entao recebo 401.

---

## EP-09 - Categorias

Objetivo: disponibilizar lista de categorias validas agrupadas por tema para classificacao de transacoes.

### US-27 - Listagem de categorias
Como usuario autenticado, quero consultar as categorias disponiveis agrupadas por tema para classificar corretamente minhas transacoes.

Endpoints relacionados:
- GET /categories

Criterios de aceitacao:
1. Dado token valido, Quando envio GET /categories, Entao recebo 200 com array de grupos.
2. Dado cada grupo retornado, Quando validado, Entao contem campo group (string) e options (array de strings).
3. Dado categoria utilizada em transacao, Quando validada, Entao deve estar presente na lista retornada por /categories.

---

## Definicao de Pronto (DoD) para epicos

1. Todas as user stories do epico com criterios de aceite testaveis.
2. Cobertura de testes para fluxos felizes e de erro.
3. Endpoints documentados com exemplos de request/response.
4. Validacoes alinhadas com RFs e RNs do PRD.
5. Sem regressao nos calculos de summary e na seguranca JWT.

### Exemplo de evidencias para aprovar o DoD

1. User stories com criterios testaveis
- Evidencia esperada: cada US com criterios no formato Dado/Quando/Entao e resultado verificavel por status HTTP e payload.
- Exemplo: US-20 valida cadastro com retorno 201 e ausencia do campo password.

2. Cobertura de testes felizes e de erro
- Evidencia esperada: pelo menos 1 teste de fluxo feliz e 1 de erro por endpoint principal.
- Exemplo fluxo feliz: POST /transactions com payload valido retorna 201.
- Exemplo fluxo de erro: POST /transactions com responsavel vazio retorna 400.

3. Endpoints com request/response documentados
- Evidencia esperada: documentacao de cada endpoint com exemplo de entrada e saida, incluindo codigos 2xx e 4xx relevantes.
- Exemplo: GET /summary/:mes/:ano com response contendo total_entradas, total_despesas, saldo_mensal e is_limite_excedido.

4. Validacoes alinhadas com RF e RN
- Evidencia esperada: matriz de rastreabilidade ligando regras do PRD aos testes.
- Exemplo de rastreio:
- responsavel obrigatorio validado em POST/PUT /transactions.
- valor positivo e impacto controlado por tipo ENTRADA/SAIDA.
- id incremental nao reutilizado apos DELETE.
- token JWT contem user_id e username, validade 8h.
- reset token TTL de 15 min (900 segundos).

5. Sem regressao em summary e JWT
- Evidencia esperada: suite de regressao executada apos mudancas com 100% de sucesso nos cenarios criticos.
- Exemplo de cenarios minimos:
- Security: acesso sem token e com token invalido retorna 401.
- Summary: saldo_mensal = total_entradas - total_despesas e flag is_limite_excedido coerente com saldo.
- Isolamento: usuario A nao ve dados do usuario B.
