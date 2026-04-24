# Budget-Flow API - Epicos e User Stories

---

## Mapa de Epicos

| ID | Epico | Objetivo | RF Relacionados | Prioridade |
|---|---|---|---|---|
| EP-01 | Seguranca e Isolamento | Garantir acesso autenticado e segregacao por user_id | RF-01 | Alta |
| EP-02 | Gestao de Transacoes | Entregar CRUD completo com rastreabilidade | RF-02, RF-03, RF-04 | Alta |
| EP-03 | Validacoes e Qualidade de Dados | Bloquear dados invalidos e padronizar erros | RF-04 | Alta |
| EP-04 | Resumo Financeiro Mensal | Consolidar totais e saldo por periodo | RF-05 | Alta |
| EP-05 | Alerta de Estouro de Verba | Sinalizar risco financeiro automaticamente | RF-06 | Media |
| EP-06 | Sessao em Memoria | Definir comportamento volatil e IDs na sessao | RF-03 | Media |

---

## EP-01 - Seguranca e Isolamento

Objetivo: proteger os endpoints com JWT e impedir acesso entre casais/grupos diferentes.

### US-01 - Login com JWT
Como usuario de um casal/grupo, quero autenticar com login e senha para obter token e acessar a API com seguranca.

Endpoints relacionados:
- POST /auth/login

Criterios de aceitacao:
1. Given credenciais validas, When envio POST /auth/login, Then recebo 200 com token JWT.
2. Given credenciais invalidas, When envio POST /auth/login, Then recebo 401.
3. Given token emitido, When decodificado, Then contem user_id.
4. Given token expirado, When acesso endpoint protegido, Then recebo 401.

### US-02 - Protecao de endpoints
Como usuario autenticado, quero que endpoints de negocio exijam token para impedir acesso indevido.

Endpoints relacionados:
- POST /transactions
- GET /transactions
- PUT /transactions/{id}
- DELETE /transactions/{id}
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given requisicao sem token, When acesso endpoint protegido, Then recebo 401 com "Acesso nao autorizado.".
2. Given token invalido, When acesso endpoint protegido, Then recebo 401 com "Acesso nao autorizado.".
3. Given token valido, When acesso endpoint protegido, Then requisicao e processada.

### US-03 - Isolamento por user_id
Como usuario, quero visualizar somente meus dados para impedir vazamento entre grupos.

Endpoints relacionados:
- GET /transactions
- GET /summary/{mes}/{ano}
- PUT /transactions/{id}
- DELETE /transactions/{id}

Criterios de aceitacao:
1. Given dados do usuario A e B, When usuario A lista transacoes, Then ve apenas dados de A.
2. Given dados do usuario A e B, When usuario B consulta summary, Then ve apenas dados de B.
3. Given tentativa de acesso por id de outro usuario, When buscar recurso, Then retorno e 404.

---

## EP-02 - Gestao de Transacoes

Objetivo: permitir criacao, leitura, atualizacao e exclusao de lancamentos com ID incremental global.

### US-04 - Criar transacao
Como usuario, quero registrar entrada ou saida com responsavel para controlar o orcamento mensal.

Endpoints relacionados:
- POST /transactions

Criterios de aceitacao:
1. Given payload valido, When envio POST /transactions, Then recebo 201 com transacao criada.
2. Given criacao valida, When resposta retorna, Then inclui id gerado automaticamente.
3. Given valor invalido ou tipo invalido, When envio criacao, Then recebo 400.

### US-05 - Listar transacoes por mes/ano
Como usuario, quero listar transacoes filtradas por mes e ano para analisar um periodo especifico.

Endpoints relacionados:
- GET /transactions?mes={mes}&ano={ano}

Criterios de aceitacao:
1. Given mes e ano informados, When envio GET /transactions, Then retorno apenas do periodo.
2. Given token valido, When consulto listagem, Then resultado respeita user_id do token.
3. Given filtros invalidos, When envio requisicao, Then recebo 400.

### US-06 - Atualizar transacao
Como usuario, quero atualizar uma transacao para corrigir informacoes incorretas.

Endpoints relacionados:
- PUT /transactions/{id}

Criterios de aceitacao:
1. Given id existente do usuario, When envio PUT /transactions/{id}, Then recebo 200 com dados atualizados.
2. Given id inexistente, When envio atualizacao, Then recebo 404 com "ID de transacao inexistente.".
3. Given payload invalido, When envio atualizacao, Then recebo 400.

### US-07 - Excluir transacao
Como usuario, quero excluir transacoes indevidas mantendo a rastreabilidade de IDs.

Endpoints relacionados:
- DELETE /transactions/{id}

Criterios de aceitacao:
1. Given id existente do usuario, When envio DELETE /transactions/{id}, Then recebo 204.
2. Given id inexistente, When envio DELETE, Then recebo 404 com "ID de transacao inexistente.".
3. Given exclusao realizada, When nova transacao e criada, Then id excluido nao e reutilizado.

---

## EP-03 - Validacoes e Qualidade de Dados

Objetivo: garantir integridade das transacoes e previsibilidade para consumidores da API.

### US-08 - Campo responsavel obrigatorio
Como usuario, quero ser impedido de salvar transacao sem responsavel para garantir rastreabilidade.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/{id}

Criterios de aceitacao:
1. Given responsavel nulo, vazio ou so com espacos, When envio POST/PUT, Then recebo 400.
2. Given erro de responsavel vazio, When API responde, Then mensagem e "O campo 'responsavel' e obrigatorio e nao pode estar vazio.".
3. Given responsavel valido, When envio POST/PUT, Then processamento segue normalmente.

### US-09 - Consistencia de valor e tipo
Como usuario, quero que valor seja sempre positivo e que o tipo determine o impacto no saldo.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/{id}
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given valor menor ou igual a zero, When envio payload, Then recebo 400.
2. Given tipo ENTRADA, When resumo e calculado, Then valor soma no saldo.
3. Given tipo SAIDA, When resumo e calculado, Then valor subtrai no saldo.

### US-10 - Matriz de erros padronizada
Como consumidor da API, quero erros padronizados para facilitar integracao e testes.

Endpoints relacionados:
- POST /auth/login
- POST /transactions
- GET /transactions
- PUT /transactions/{id}
- DELETE /transactions/{id}
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given erro de validacao, When API responde, Then status e 400 com mensagem clara.
2. Given token ausente/invalido, When API responde, Then status e 401 com "Acesso nao autorizado.".
3. Given id inexistente, When API responde, Then status e 404 com "ID de transacao inexistente.".

---

## EP-04 - Resumo Financeiro Mensal

Objetivo: consolidar entradas, saidas e saldo liquido do mes para suporte a decisao.

### US-11 - Totais de entradas e despesas
Como usuario, quero visualizar totais do mes para entender meu fluxo financeiro.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given mes/ano informados, When chamo GET /summary/{mes}/{ano}, Then retorno total_entradas correto.
2. Given mes/ano informados, When chamo GET /summary/{mes}/{ano}, Then retorno total_despesas correto.
3. Given token valido, When resumo e calculado, Then considera apenas dados do user_id.

### US-12 - Saldo mensal liquido
Como usuario, quero ver o saldo mensal liquido para saber se fechei no positivo ou negativo.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given totais calculados, When resumo retorna, Then saldo_mensal = total_entradas - total_despesas.
2. Given saldo negativo, When resumo retorna, Then valor vem com sinal de subtracao.
3. Given alteracao em transacoes, When resumo e consultado novamente, Then saldo e recalculado.

### US-13 - Resumo por pessoa
Como usuario, quero consolidado por responsavel para comparar contribuicoes e gastos.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given transacoes com multiplos responsaveis, When chamo summary, Then retorno inclui resumo_por_pessoa.
2. Given agregacao por responsavel, When validada, Then totais por pessoa estao corretos.

---

## EP-05 - Alerta de Estouro de Verba

Objetivo: sinalizar automaticamente quando o saldo mensal estiver negativo.

### US-14 - Flag automatica de limite excedido
Como usuario, quero indicacao automatica de saldo negativo para agir rapidamente.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given saldo_mensal < 0, When resumo e retornado, Then is_limite_excedido = true.
2. Given saldo_mensal >= 0, When resumo e retornado, Then is_limite_excedido = false.
3. Given recalculo do summary, When executado, Then a flag reflete o estado atual.

### US-15 - Consistencia da flag em transicoes
Como usuario, quero que a flag mude corretamente apos criar, editar e excluir lancamentos.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/{id}
- DELETE /transactions/{id}
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given flag false, When nova saida deixa saldo negativo, Then flag muda para true.
2. Given flag true, When ajustes recuperam saldo, Then flag muda para false.
3. Given operacoes sequenciais, When resumo final e consultado, Then estado da flag e consistente.

---

## EP-06 - Sessao em Memoria

Objetivo: explicitar comportamento volatil do sistema e rastreabilidade via ID incremental durante a sessao.

### US-16 - Persistencia em memoria
Como usuario, aceito armazenamento volatil para uma execucao simples e rapida.

Endpoints relacionados:
- POST /transactions
- GET /transactions
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Given servidor em execucao, When crio transacoes, Then dados ficam em memoria.
2. Given reinicio do servidor, When consulto dados, Then transacoes anteriores nao existem mais.
3. Given documentacao da API, When consultada, Then comportamento volatil esta explicito.

### US-17 - ID incremental global na sessao
Como usuario, quero IDs sequenciais unicos na sessao para rastreabilidade dos lancamentos.

Endpoints relacionados:
- POST /transactions

Criterios de aceitacao:
1. Given primeira criacao da sessao, When transacao e criada, Then id inicial e 1.
2. Given nova criacao na mesma sessao, When transacao e criada, Then id incrementa de forma monotona.
3. Given exclusao de transacao, When nova criacao ocorre, Then id excluido nao e reutilizado.

---

## Definicao de Pronto (DoD) para epicos

1. Todas as user stories do epico com criterios de aceite testaveis.
2. Cobertura de testes para fluxos felizes e de erro.
3. Endpoints documentados com exemplos de request/response.
4. Validacoes alinhadas com RFs e RNs do PRD.
5. Sem regressao nos calculos de summary e na seguranca JWT.
