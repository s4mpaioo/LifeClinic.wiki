# API de Cancelamento de Consultas e API de Horários Disponíveis de Médicos

# API 1 - Cancelamento de Consultas

## Técnica Utilizada

**Particionamento de Equivalência**

## Endpoint

```http
PATCH /api/consultas/:id/cancelar
```

## Descrição

Responsável pelo cancelamento de consultas agendadas pelo paciente.

---

## Modelagem de Testes

| Caso | Partição | Descrição | Resultado Esperado |
| --- | --- | --- | --- |
| CT01 | Consulta inexistente | ID de consulta não cadastrado | 404 - Consulta não encontrada |
| CT02 | Consulta válida | Consulta existente e apta para cancelamento | 200 - Consulta cancelada |
| CT03 | Consulta já cancelada | Tentativa de cancelar consulta previamente cancelada | 400 - Consulta já está cancelada |

---

## Documentação do Endpoint

### Requisição

**Método**

```http
PATCH /api/consultas/:id/cancelar
```

### Headers

| Chave | Valor |
| --- | --- |
| Authorization | Bearer {token} |
| Content-Type | application/json |

### Autenticação

Necessário token JWT obtido através do login.

---

## Respostas

### 200 - Consulta cancelada

```json
{
  "message": "Consulta cancelada."
}
```

### 400 - Consulta já cancelada

```json
{
  "error": "Consulta já está cancelada."
}
```

### 404 - Consulta não encontrada

```json
{
  "error": "Consulta não encontrada."
}
```

---

## Relatório de Execução

### Ambiente de Testes

- Ferramenta: Postman
- Ambiente: Localhost
- Base URL: http://localhost:3000

### CT01 - Consulta inexistente

**Resultado esperado**

```json
{
  "error": "Consulta não encontrada."
}
```

**Resultado obtido**

```json
{
  "error": "Consulta não encontrada."
}
```

**Status:** Aprovado

---

### CT02 - Consulta válida

**Resultado esperado**

```json
{
  "message": "Consulta cancelada."
}
```

**Resultado obtido**

```json
{
  "message": "Consulta cancelada.",
  "consulta": {
    "id": "663e7972-f2ec-4d28-b498-ae8a8861c5b0",
    "status": "cancelada"
  }
}
```

**Status:** Aprovado

---

### CT03 - Consulta já cancelada

**Resultado esperado**

```json
{
  "error": "Consulta já está cancelada."
}
```

**Resultado obtido**

```json
{
  "error": "Consulta já está cancelada."
}
```

**Status:** Aprovado

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --- | --- | --- |
| 3 | 3 | 0 |

## Conclusão

Os testes demonstraram que o endpoint realiza corretamente o cancelamento de consultas válidas, impede o cancelamento de consultas inexistentes e bloqueia novas tentativas de cancelamento para consultas já canceladas.

---

# API 2 - Horários Disponíveis de Médicos

## Técnica Utilizada

**Particionamento de Equivalência**

## Endpoint

```http
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

## Descrição

Retorna os horários disponíveis e ocupados de um médico em uma data específica.

---

## Modelagem de Testes

| Caso | Partição | Descrição | Resultado Esperado |
| --- | --- | --- | --- |
| CT01 | Data ausente | Requisição sem parâmetro data | 400 - Parâmetro data é obrigatório |
| CT02 | Médico inexistente | ID de médico inválido | 404 - Médico não encontrado |
| CT03 | Médico válido | Médico existente e data válida | 200 - Lista de horários retornada |

---

## Documentação do Endpoint

### Requisição

**Método**

```http
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

### Headers

| Chave | Valor |
| --- | --- |
| Authorization | Bearer {token} |

### Autenticação

Necessário token JWT obtido através do login.

---

## Respostas

### 400 - Data obrigatória

```json
{
  "error": "Parâmetro data é obrigatório."
}
```

### 404 - Médico não encontrado

```json
{
  "error": "Médico não encontrado."
}
```

### 200 - Horários retornados com sucesso

```json
{
  "disponiveis": [
    "08:00",
    "09:00",
    "11:00",
    "13:00",
    "14:00",
    "15:00",
    "16:00"
  ],
  "ocupados": [
    "10:00"
  ]
}
```

---

## Relatório de Execução

### Ambiente de Testes

- Ferramenta: Postman
- Ambiente: Localhost
- Base URL: http://localhost:3000

### CT01 - Data ausente

**Resultado esperado**

```json
{
  "error": "Parâmetro data é obrigatório."
}
```

**Resultado obtido**

```json
{
  "error": "Parâmetro data é obrigatório."
}
```

**Status:** Aprovado

---

### CT02 - Médico inexistente

**Resultado esperado**

```json
{
  "error": "Médico não encontrado."
}
```

**Resultado obtido**

```json
{
  "error": "Médico não encontrado."
}
```

**Status:** Aprovado

---

### CT03 - Médico válido

**Resultado esperado**

Retornar lista de horários disponíveis e ocupados.

**Resultado obtido**

```json
{
  "disponiveis": [
    "08:00",
    "09:00",
    "11:00",
    "13:00",
    "14:00",
    "15:00",
    "16:00"
  ],
  "ocupados": [
    "10:00"
  ]
}
```

**Status:** Aprovado

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --- | --- | --- |
| 3 | 3 | 0 |

## Conclusão

Os testes demonstraram que o endpoint valida corretamente a presença do parâmetro obrigatório, identifica médicos inexistentes e retorna corretamente os horários disponíveis e ocupados para médicos válidos.