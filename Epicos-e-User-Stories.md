
# Budget-Flow API - Epicos e User Stories

## Epico 1: Seguranca e Isolamento de Dados

### US-01 - Login com JWT
**Descricao:** Como usuario de um casal/grupo, quero autenticar com login e senha para obter um token e acessar a API com seguranca.

**Criterios de aceitacao (Given/When/Then):**
1. Given credenciais validas, When eu envio POST /auth/login, Then recebo 200 com token JWT.
2. Given credenciais invalidas, When eu envio POST /auth/login, Then recebo 401.
3. Given login bem-sucedido, When o token e emitido, Then o token contem user_id.
4. Given token emitido, When o tempo de expiracao e atingido, Then o token nao deve mais autorizar chamadas.

### US-02 - Proteger endpoints financeiros
**Descricao:** Como usuario autenticado, quero que endpoints de negocio exijam token para impedir acesso indevido.

**Criterios de aceitacao (Given/When/Then):**
1. Given requisicao sem token, When acesso endpoint protegido, Then recebo 401 com "Acesso nao autorizado".
2. Given token invalido, When acesso endpoint protegido, Then recebo 401 com "Acesso nao autorizado".
3. Given token valido, When acesso endpoint protegido, Then a requisicao segue para processamento.
4. Given lista de endpoints financeiros, When validada, Then transactions e summary estao protegidos.

### US-03 - Isolamento por user_id
**Descricao:** Como usuario, quero ver apenas meus dados para que um casal nao acesse dados de outro.

**Criterios de aceitacao (Given/When/Then):**
1. Given transacoes do usuario A e B, When usuario A consulta listagem, Then so ve dados do usuario A.
2. Given transacoes do usuario A e B, When usuario B consulta summary, Then so ve dados do usuario B.
3. Given tentativa de acesso a transacao de outro usuario, When buscar por id, Then retorno e 404.
4. Given qualquer calculo financeiro, When executado, Then considera apenas user_id do token.

## Epico 2: CRUD de Transacoes

### US-04 - Criar transacao
**Descricao:** Como usuario, quero registrar entrada ou saida com responsavel para controlar o orcamento mensal.

**Criterios de aceitacao (Given/When/Then):**
1. Given payload valido, When envio POST /transactions, Then recebo 201 com transacao criada.
2. Given tipo diferente de ENTRADA/SAIDA, When envio criacao, Then recebo 400.
3. Given valor menor ou igual a zero, When envio criacao, Then recebo 400.
4. Given criacao valida, When resposta e retornada, Then inclui id gerado automaticamente.

### US-05 - Listar transacoes por mes/ano
**Descricao:** Como usuario, quero listar transacoes filtradas por mes e ano para analisar um periodo especifico.

**Criterios de aceitacao (Given/When/Then):**
1. Given mes e ano informados, When envio GET /transactions, Then retorno apenas do periodo.
2. Given sem filtro, When envio GET /transactions, Then retorno todas as transacoes do usuario.
3. Given token de um usuario, When consulta listagem, Then nao retorna dados de outro usuario.
4. Given listagem retornada, When validada, Then mantem consistencia de campos obrigatorios.

### US-06 - Atualizar transacao
**Descricao:** Como usuario, quero atualizar uma transacao para corrigir informacoes incorretas.

**Criterios de aceitacao (Given/When/Then):**
1. Given id existente do usuario, When envio atualizacao valida, Then recebo 200 com dados atualizados.
2. Given id inexistente, When envio atualizacao, Then recebo 404 com "ID de transacao inexistente".
3. Given atualizacao com valor invalido ou tipo invalido, When envio payload, Then recebo 400.
4. Given atualizacao concluida, When transacao e consultada, Then id permanece inalterado.

### US-07 - Excluir transacao
**Descricao:** Como usuario, quero excluir uma transacao para remover lancamentos indevidos.

**Criterios de aceitacao (Given/When/Then):**
1. Given id existente do usuario, When envio DELETE /transactions/{id}, Then recebo sucesso e item removido.
2. Given id inexistente, When envio DELETE, Then recebo 404.
3. Given transacao excluida, When consulto listagem, Then item nao aparece mais.
4. Given exclusao realizada, When nova transacao e criada, Then id excluido nao e reutilizado.

## Epico 3: Validacoes de Integridade

### US-08 - Responsavel obrigatorio
**Descricao:** Como usuario, quero ser impedido de salvar transacao sem responsavel para garantir rastreabilidade.

**Criterios de aceitacao (Given/When/Then):**
1. Given responsavel nulo, When envio criacao/atualizacao, Then recebo 400 com mensagem padronizada.
2. Given responsavel vazio, When envio criacao/atualizacao, Then recebo 400 com mensagem padronizada.
3. Given responsavel com espacos, When envio criacao/atualizacao, Then recebo 400 com mensagem padronizada.
4. Given responsavel valido, When envio criacao/atualizacao, Then requisicao segue normalmente.

### US-09 - Consistencia de valor e tipo
**Descricao:** Como usuario, quero que valor seja sempre positivo e tipo defina o impacto no saldo.

**Criterios de aceitacao (Given/When/Then):**
1. Given valor zero, When envio payload, Then recebo 400.
2. Given valor negativo, When envio payload, Then recebo 400.
3. Given tipo ENTRADA, When calculo e executado, Then valor soma no saldo.
4. Given tipo SAIDA, When calculo e executado, Then valor subtrai no saldo.

### US-10 - Matriz de erros padronizada
**Descricao:** Como consumidor da API, quero erros padronizados para facilitar integracao e testes.

**Criterios de aceitacao (Given/When/Then):**
1. Given erro de validacao, When API responde, Then status e 400 com mensagem clara.
2. Given token ausente/invalido, When API responde, Then status e 401 com "Acesso nao autorizado".
3. Given id inexistente, When API responde, Then status e 404 com mensagem definida.
4. Given qualquer erro esperado, When comparado com matriz de erros, Then mensagem e status estao conformes.

## Epico 4: Resumo Financeiro Mensal

### US-11 - Totais de entradas e despesas
**Descricao:** Como usuario, quero visualizar total de entradas e despesas do mes para entender meu fluxo financeiro.

**Criterios de aceitacao (Given/When/Then):**
1. Given mes/ano informados, When chamo GET /summary, Then retorno total_entradas correto.
2. Given mes/ano informados, When chamo GET /summary, Then retorno total_despesas correto.
3. Given multiplas transacoes, When agregacao e executada, Then separa por tipo corretamente.
4. Given token de usuario, When resumo e calculado, Then so considera dados desse usuario.

### US-12 - Saldo mensal liquido
**Descricao:** Como usuario, quero ver saldo mensal liquido para saber se fechei no positivo ou negativo.

**Criterios de aceitacao (Given/When/Then):**
1. Given totais calculados, When resumo e retornado, Then saldo_mensal = entradas - despesas.
2. Given saldo negativo, When resumo e exibido, Then valor mantem sinal de subtracao.
3. Given saldo zero, When resumo e exibido, Then retorna 0 de forma explicita.
4. Given alteracoes no CRUD, When resumo e consultado novamente, Then saldo e recalculado.

### US-13 - Resumo por pessoa
**Descricao:** Como usuario, quero ver consolidado por responsavel para comparar contribuicoes e gastos.

**Criterios de aceitacao (Given/When/Then):**
1. Given transacoes com responsaveis diferentes, When chamo summary, Then retorna resumo_por_pessoa.
2. Given transacoes por responsavel, When agregacao e feita, Then totais por pessoa estao corretos.
3. Given responsavel sem transacao no periodo, When resumo e gerado, Then ele nao aparece.
4. Given soma dos responsaveis, When comparada com total geral, Then os valores conferem.

## Epico 5: Alerta de Estouro de Verba

### US-14 - Flag automatica de limite excedido
**Descricao:** Como usuario, quero indicacao automatica quando saldo ficar negativo para agir rapidamente.

**Criterios de aceitacao (Given/When/Then):**
1. Given saldo_mensal negativo, When resumo e retornado, Then is_limite_excedido = true.
2. Given saldo_mensal zero ou positivo, When resumo e retornado, Then is_limite_excedido = false.
3. Given calculo do summary, When executado, Then a flag e sempre recalculada.
4. Given mudanca de transacoes, When novo summary e solicitado, Then flag reflete estado atual.

### US-15 - Consistencia da flag em transicoes
**Descricao:** Como usuario, quero que a flag mude corretamente apos criar, editar e excluir lancamentos.

**Criterios de aceitacao (Given/When/Then):**
1. Given flag false, When nova saida torna saldo negativo, Then flag muda para true.
2. Given flag true, When ajuste recupera saldo para nao negativo, Then flag muda para false.
3. Given multiplas operacoes sequenciais, When resumo e consultado, Then estado final e consistente.
4. Given cenarios de fronteira, When saldo cruza zero, Then transicao ocorre sem erro.

## Epico 6: Persistencia Volatil e ID Incremental

### US-16 - Persistencia em memoria
**Descricao:** Como usuario, aceito armazenamento volatil para uma execucao simples e rapida.

**Criterios de aceitacao (Given/When/Then):**
1. Given servidor em execucao, When crio transacoes, Then dados permanecem em memoria.
2. Given reinicio do servidor, When consulto dados, Then transacoes anteriores nao existem mais.
3. Given reinicio do servidor, When crio nova transacao, Then contador inicia novamente da base definida.
4. Given documentacao da API, When consultada, Then comportamento volatil esta explicito.

### US-17 - ID incremental global na sessao
**Descricao:** Como usuario, quero IDs sequenciais unicos na sessao para rastreabilidade dos lancamentos.

**Criterios de aceitacao (Given/When/Then):**
1. Given primeira criacao da sessao, When transacao e criada, Then id inicial e 1.
2. Given transacao existente, When nova transacao e criada, Then id e incrementado em 1.
3. Given exclusao de transacao, When nova criacao ocorre, Then id excluido nao e reutilizado.
4. Given varias operacoes de CRUD, When sequencia e auditada, Then IDs permanecem monotonicos na sessao.
