# Budget-Flow API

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
1. Dado credenciais validas, Quando envio POST /auth/login, Entao recebo 200 com token JWT.
2. Dado credenciais invalidas, Quando envio POST /auth/login, Entao recebo 401.
3. Dado token emitido, Quando decodificado, Entao contem user_id.
4. Dado token expirado, Quando acesso endpoint protegido, Entao recebo 401.

### US-02 - Protecao de endpoints
Como usuario autenticado, quero que endpoints de negocio exijam token para impedir acesso indevido.

Endpoints relacionados:
- POST /transactions
- GET /transactions
- PUT /transactions/{id}
- DELETE /transactions/{id}
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Dado requisicao sem token, Quando acesso endpoint protegido, Entao recebo 401 com "Acesso nao autorizado.".
2. Dado token invalido, Quando acesso endpoint protegido, Entao recebo 401 com "Acesso nao autorizado.".
3. Dado token valido, Quando acesso endpoint protegido, Entao requisicao e processada.

### US-03 - Isolamento por user_id
Como usuario, quero visualizar somente meus dados para impedir vazamento entre grupos.

Endpoints relacionados:
- GET /transactions
- GET /summary/{mes}/{ano}
- PUT /transactions/{id}
- DELETE /transactions/{id}

Criterios de aceitacao:
1. Dado dados do usuario A e B, Quando usuario A lista transacoes, Entao ve apenas dados de A.
2. Dado dados do usuario A e B, Quando usuario B consulta summary, Entao ve apenas dados de B.
3. Dado tentativa de acesso por id de outro usuario, Quando buscar recurso, Entao retorno e 404.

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
Como usuario, quero listar transacoes filtradas por mes e ano para analisar um periodo especifico.

Endpoints relacionados:
- GET /transactions?mes={mes}&ano={ano}

Criterios de aceitacao:
1. Dado mes e ano informados, Quando envio GET /transactions, Entao retorno apenas do periodo.
2. Dado token valido, Quando consulto listagem, Entao resultado respeita user_id do token.
3. Dado filtros invalidos, Quando envio requisicao, Entao recebo 400.

### US-06 - Atualizar transacao
Como usuario, quero atualizar uma transacao para corrigir informacoes incorretas.

Endpoints relacionados:
- PUT /transactions/{id}

Criterios de aceitacao:
1. Dado id existente do usuario, Quando envio PUT /transactions/{id}, Entao recebo 200 com dados atualizados.
2. Dado id inexistente, Quando envio atualizacao, Entao recebo 404 com "ID de transacao inexistente.".
3. Dado payload invalido, Quando envio atualizacao, Entao recebo 400.

### US-07 - Excluir transacao
Como usuario, quero excluir transacoes indevidas mantendo a rastreabilidade de IDs.

Endpoints relacionados:
- DELETE /transactions/{id}

Criterios de aceitacao:
1. Dado id existente do usuario, Quando envio DELETE /transactions/{id}, Entao recebo 204.
2. Dado id inexistente, Quando envio DELETE, Entao recebo 404 com "ID de transacao inexistente.".
3. Dado exclusao realizada, Quando nova transacao e criada, Entao id excluido nao e reutilizado.

---

## EP-03 - Validacoes e Qualidade de Dados

Objetivo: garantir integridade das transacoes e previsibilidade para consumidores da API.

### US-08 - Campo responsavel obrigatorio
Como usuario, quero ser impedido de salvar transacao sem responsavel para garantir rastreabilidade.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/{id}

Criterios de aceitacao:
1. Dado responsavel nulo, vazio ou so com espacos, Quando envio POST/PUT, Entao recebo 400.
2. Dado erro de responsavel vazio, Quando API responde, Entao mensagem e "O campo 'responsavel' e obrigatorio e nao pode estar vazio.".
3. Dado responsavel valido, Quando envio POST/PUT, Entao processamento segue normalmente.

### US-09 - Consistencia de valor e tipo
Como usuario, quero que valor seja sempre positivo e que o tipo determine o impacto no saldo.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/{id}
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Dado valor menor ou igual a zero, Quando envio payload, Entao recebo 400.
2. Dado tipo ENTRADA, Quando resumo e calculado, Entao valor soma no saldo.
3. Dado tipo SAIDA, Quando resumo e calculado, Entao valor subtrai no saldo.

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
1. Dado erro de validacao, Quando API responde, Entao status e 400 com mensagem clara.
2. Dado token ausente/invalido, Quando API responde, Entao status e 401 com "Acesso nao autorizado.".
3. Dado id inexistente, Quando API responde, Entao status e 404 com "ID de transacao inexistente.".

---

## EP-04 - Resumo Financeiro Mensal

Objetivo: consolidar entradas, saidas e saldo liquido do mes para suporte a decisao.

### US-11 - Totais de entradas e despesas
Como usuario, quero visualizar totais do mes para entender meu fluxo financeiro.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Dado mes/ano informados, Quando chamo GET /summary/{mes}/{ano}, Entao retorno total_entradas correto.
2. Dado mes/ano informados, Quando chamo GET /summary/{mes}/{ano}, Entao retorno total_despesas correto.
3. Dado token valido, Quando resumo e calculado, Entao considera apenas dados do user_id.

### US-12 - Saldo mensal liquido
Como usuario, quero ver o saldo mensal liquido para saber se fechei no positivo ou negativo.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Dado totais calculados, Quando resumo retorna, Entao saldo_mensal = total_entradas - total_despesas.
2. Dado saldo negativo, Quando resumo retorna, Entao valor vem com sinal de subtracao.
3. Dado alteracao em transacoes, Quando resumo e consultado novamente, Entao saldo e recalculado.

### US-13 - Resumo por pessoa
Como usuario, quero consolidado por responsavel para comparar contribuicoes e gastos.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Dado transacoes com multiplos responsaveis, Quando chamo summary, Entao retorno inclui resumo_por_pessoa.
2. Dado agregacao por responsavel, Quando validada, Entao totais por pessoa estao corretos.

---

## EP-05 - Alerta de Estouro de Verba

Objetivo: sinalizar automaticamente quando o saldo mensal estiver negativo.

### US-14 - Flag automatica de limite excedido
Como usuario, quero indicacao automatica de saldo negativo para agir rapidamente.

Endpoints relacionados:
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Dado saldo_mensal < 0, Quando resumo e retornado, Entao is_limite_excedido = true.
2. Dado saldo_mensal >= 0, Quando resumo e retornado, Entao is_limite_excedido = false.
3. Dado recalculo do summary, Quando executado, Entao a flag reflete o estado atual.

### US-15 - Consistencia da flag em transicoes
Como usuario, quero que a flag mude corretamente apos criar, editar e excluir lancamentos.

Endpoints relacionados:
- POST /transactions
- PUT /transactions/{id}
- DELETE /transactions/{id}
- GET /summary/{mes}/{ano}

Criterios de aceitacao:
1. Dado flag false, Quando nova saida deixa saldo negativo, Entao flag muda para true.
2. Dado flag true, Quando ajustes recuperam saldo, Entao flag muda para false.
3. Dado operacoes sequenciais, Quando resumo final e consultado, Entao estado da flag e consistente.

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
1. Dado servidor em execucao, Quando crio transacoes, Entao dados ficam em memoria.
2. Dado reinicio do servidor, Quando consulto dados, Entao transacoes anteriores nao existem mais.
3. Dado documentacao da API, Quando consultada, Entao comportamento volatil esta explicito.

### US-17 - ID incremental global na sessao
Como usuario, quero IDs sequenciais unicos na sessao para rastreabilidade dos lancamentos.

Endpoints relacionados:
- POST /transactions

Criterios de aceitacao:
1. Dado primeira criacao da sessao, Quando transacao e criada, Entao id inicial e 1.
2. Dado nova criacao na mesma sessao, Quando transacao e criada, Entao id incrementa de forma monotona.
3. Dado exclusao de transacao, Quando nova criacao ocorre, Entao id excluido nao e reutilizado.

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
- Exemplo: US-04 valida criacao com retorno 201 e id gerado automaticamente.

2. Cobertura de testes felizes e de erro
- Evidencia esperada: pelo menos 1 teste de fluxo feliz e 1 de erro por endpoint principal.
- Exemplo fluxo feliz: POST /transactions com payload valido retorna 201.
- Exemplo fluxo de erro: POST /transactions com responsavel vazio retorna 400 com mensagem padrao.

3. Endpoints com request/response documentados
- Evidencia esperada: documentacao de cada endpoint com exemplo de entrada e saida, incluindo codigos 2xx e 4xx relevantes.
- Exemplo: GET /summary/{mes}/{ano} com response contendo total_entradas, total_despesas, saldo_mensal e is_limite_excedido.

4. Validacoes alinhadas com RF e RN
- Evidencia esperada: matriz de rastreabilidade ligando regras do PRD aos testes.
- Exemplo de rastreio:
	- RF-04 e RN-03: responsavel obrigatorio validado em POST/PUT.
	- RN-04: valor positivo e impacto controlado por tipo ENTRADA/SAIDA.
	- RN-05: id incremental nao reutilizado apos DELETE.

5. Sem regressao em summary e JWT
- Evidencia esperada: suite de regressao executada apos mudancas com 100% de sucesso nos cenarios criticos.
- Exemplo de cenarios minimos:
	- Security: acesso sem token e com token invalido retorna 401.
	- Summary: saldo_mensal = total_entradas - total_despesas e flag is_limite_excedido coerente com saldo.
