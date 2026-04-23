
# PRD — Budget-Flow API (Fluxo de Orçamento)

**Persistência:** Em Memória (Volátil)
**Segurança:** Autenticação JWT

---

## 1. Visão Geral do Produto

### 1.1 Objetivo

Disponibilizar uma API REST para gestão financeira compartilhada (casal ou grupo). O sistema organiza receitas e despesas individuais, consolida o saldo mensal e impede registros incompletos, garantindo que cada gasto tenha um responsável identificado.

### 1.2 Diferencial

Inspirada em modelos de planilhas financeiras reais, a API permite identificar o **responsável** por cada lançamento. Assim, é possível saber exatamente quanto cada membro (ex: Mayara e Lucas) contribuiu para as receitas ou gerou em despesas no mês.

---

## 2. Escopo

### 2.1 Dentro do Escopo

- Autenticação e autorização via JWT.
- CRUD completo de transações financeiras.
- Cálculo de saldo mensal com totais por tipo.
- Resumo financeiro por responsável.
- Alerta automático de saldo negativo.
- Armazenamento volátil em memória com IDs incrementais globais.



## 3. Requisitos Funcionais (RF)

| ID | Nome | Descrição |
|---|---|---|
| RF-01 | Autenticação JWT | Proteção de todos os endpoints via Bearer Token. |
| RF-02 | CRUD Financeiro | Gerenciamento completo de lançamentos (Criar, Ler, Atualizar, Deletar). |
| RF-03 | ID Incremental Global | Atribuição de ID numérico automático (1, 2, 3...) gerido por contador em memória. |
| RF-04 | Identificação de Responsável | Obrigatoriedade de informar quem é o dono da dívida ou receita (ex: "Lucas" ou "Mayara"). |
| RF-05 | Cálculo de Saldo e Totais | Soma de entradas, saídas e cálculo do saldo líquido do mês. |
| RF-06 | Alerta de Estouro de Verba | Flag `is_limite_excedido` ativada automaticamente quando o saldo for negativo. |

---

## 4. Regras de Negócio (RN)

### 4.1 Segurança e Persistência

| ID | Regra |
|---|---|
| RN-01 | **Dados em Memória:** O armazenamento é volátil. Ao reiniciar o servidor, o sistema é resetado (contadores e listas). |
| RN-02 | **Isolamento:** O `user_id` no JWT garante que um casal não acesse os dados de outro. |

### 4.2 Validações Estritas

| ID | Regra |
|---|---|
| RN-03 | **Campo Responsável Obrigatório:** Se o campo `responsavel` for enviado como nulo, vazio ou apenas espaços, a API deve retornar Erro 400 com a mensagem: `"O campo 'responsavel' é obrigatório e não pode estar vazio."` |
| RN-04 | **Consistência de Valores:** Valores financeiros devem ser sempre positivos. O impacto no saldo (soma ou subtração) é definido apenas pelo campo `tipo` (`ENTRADA`/`SAIDA`). |

### 4.3 Lógica Financeira

| ID | Regra |
|---|---|
| RN-05 | **Geração de ID:** O ID incremental nunca é reutilizado, mesmo que uma transação seja excluída, mantendo a rastreabilidade da sessão. |
| RN-06 | **Tratamento de Saldo Negativo:** Saldos negativos devem exibir o sinal de subtração (ex: `-150.00`). |

---

## 5. Estrutura de Dados

### 5.1 Transação (Transaction)

```json
{
  "id": 1,
  "descricao": "Aluguel",
  "valor": 510.00,
  "tipo": "SAIDA",
  "responsavel": "Lucas",
  "data": "2024-04-05"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | integer | auto | Gerado automaticamente pelo servidor. Nunca reutilizado. |
| `descricao` | string | sim | Descrição do lançamento. |
| `valor` | number (> 0) | sim | Valor positivo. O tipo determina o impacto no saldo. |
| `tipo` | enum (`ENTRADA`, `SAIDA`) | sim | Define se o lançamento soma ou subtrai do saldo. |
| `responsavel` | string (não vazio) | sim | Nome do responsável pelo lançamento. |
| `data` | string (ISO 8601) | sim | Data do lançamento no formato `YYYY-MM-DD`. |

### 5.2 Resumo Financeiro (Summary)

```json
{
  "total_entradas": 3398.00,
  "total_despesas": 3331.00,
  "saldo_mensal": 67.00,
  "is_limite_excedido": false,
  "resumo_por_pessoa": {
    "Mayara": 1500.00,
    "Lucas": 1831.00
  }
}
```

| Campo | Tipo | Descrição |
|---|---|---|
| `total_entradas` | number | Soma de todos os lançamentos do tipo `ENTRADA` no período. |
| `total_despesas` | number | Soma de todos os lançamentos do tipo `SAIDA` no período. |
| `saldo_mensal` | number | `total_entradas - total_despesas`. Pode ser negativo. |
| `is_limite_excedido` | boolean | `true` quando `saldo_mensal < 0`. |
| `resumo_por_pessoa` | object | Mapa de `responsavel → total de despesas` no período. |

---

## 6. Endpoints da API

### 6.1 Autenticação

#### `POST /auth/login`

Autentica o usuário e retorna um Bearer Token JWT.

**Request Body:**
```json
{
  "username": "lucas",
  "password": "senha123"
}
```

**Response 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### 6.2 Transações

#### `POST /transactions`

Cria um novo lançamento financeiro. Valida RN-03 (campo `responsavel`).

**Headers:** `Authorization: Bearer <token>`

**Request Body:**
```json
{
  "descricao": "Internet",
  "valor": 100.00,
  "tipo": "SAIDA",
  "responsavel": "Lucas",
  "data": "2024-04-15"
}
```

**Response 201:**
```json
{
  "id": 3,
  "descricao": "Internet",
  "valor": 100.00,
  "tipo": "SAIDA",
  "responsavel": "Lucas",
  "data": "2024-04-15"
}
```

---

#### `GET /transactions?mes={mes}&ano={ano}`

Lista as transações filtradas por mês e ano do usuário autenticado.

**Headers:** `Authorization: Bearer <token>`

**Query Params:**

| Parâmetro | Tipo | Obrigatório | Exemplo |
|---|---|---|---|
| `mes` | integer (1–12) | sim | `4` |
| `ano` | integer | sim | `2024` |

**Response 200:**
```json
[
  {
    "id": 1,
    "descricao": "Aluguel",
    "valor": 510.00,
    "tipo": "SAIDA",
    "responsavel": "Lucas",
    "data": "2024-04-05"
  }
]
```

---

#### `PUT /transactions/{id}`

Atualiza um lançamento existente.

**Headers:** `Authorization: Bearer <token>`

**Response 200:** Transação atualizada.
**Response 404:** `"ID de transação inexistente."`

---

#### `DELETE /transactions/{id}`

Remove um lançamento. O ID não é reutilizado (RN-05).

**Headers:** `Authorization: Bearer <token>`

**Response 204:** Sem conteúdo.
**Response 404:** `"ID de transação inexistente."`

---

### 6.3 Resumo

#### `GET /summary/{mes}/{ano}`

Retorna os totais financeiros e saldo do período.

**Headers:** `Authorization: Bearer <token>`

**Response 200:**
```json
{
  "total_entradas": 3398.00,
  "total_despesas": 3331.00,
  "saldo_mensal": 67.00,
  "is_limite_excedido": false,
  "resumo_por_pessoa": {
    "Mayara": 1500.00,
    "Lucas": 1831.00
  }
}
```

---

## 7. Matriz de Respostas de Erro

| Código HTTP | Condição | Mensagem de Retorno |
|---|---|---|
| `400` | Campo `responsavel` nulo, vazio ou apenas espaços | `"O campo 'responsavel' é obrigatório e não pode estar vazio."` |
| `400` | Valor financeiro negativo ou zero | `"O campo 'valor' deve ser um número positivo."` |
| `400` | Campo `tipo` inválido (diferente de ENTRADA/SAIDA) | `"O campo 'tipo' deve ser ENTRADA ou SAIDA."` |
| `401` | Token JWT inválido ou ausente | `"Acesso não autorizado."` |
| `404` | Transação não encontrada pelo ID | `"ID de transação inexistente."` |

**Formato padrão de erro:**
```json
{
  "erro": "O campo 'responsavel' é obrigatório e não pode estar vazio."
}
```

---

## 8. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição |
|---|---|---|
| RNF-01 | Desempenho | Todas as operações em memória devem responder em menos de 100ms. |
| RNF-02 | Segurança | Todos os endpoints (exceto `/auth/login`) exigem Bearer Token válido. |
| RNF-03 | Portabilidade | A API deve ser implementável em Node.js/TypeScript ou Python. |
| RNF-04 | Rastreabilidade | IDs de transações são sequenciais e nunca reutilizados dentro de uma sessão. |
| RNF-05 | Isolamento de Dados | Dados de diferentes casais/grupos são isolados pelo `user_id` contido no JWT. |

---

## 9. Critérios de Aceite

| Requisito | Critério de Aceite |
|---|---|
| RF-01 | Requisição sem token retorna 401. Requisição com token válido é autorizada. |
| RF-02 | CRUD completo funciona; DELETE não reutiliza ID. |
| RF-03 | IDs são gerados em ordem crescente (1, 2, 3...) e não se repetem. |
| RF-04 | `POST /transactions` com `responsavel` vazio retorna 400 com mensagem correta. |
| RF-05 | `GET /summary` retorna `total_entradas`, `total_despesas` e `saldo_mensal` corretos. |
| RF-06 | `is_limite_excedido` é `true` quando `saldo_mensal < 0` e `false` caso contrário. |

---

## 10. Observações de Implementação

- **Reset de Dados:** Por ser uma API *In-Memory*, todos os dados e contadores são resetados ao reiniciar o servidor. Isso é comportamento esperado (RN-01).
- **Saldos Negativos:** Exibidos com o sinal matemático `-` (ex: `-150.00`), sem formatação de moeda na resposta JSON.
- **Tecnologia Sugerida:** Node.js / TypeScript ou Python (FastAPI / Flask).
- **Autenticação:** O payload do JWT deve conter `user_id` para garantir isolamento entre grupos (RN-02).
