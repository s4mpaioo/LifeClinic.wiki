# Testes de API - LifeClinic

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

# Modelagem de Testes

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Consulta inexistente | ID não cadastrado no sistema | 404 - Consulta não encontrada |
| P2 | Consulta válida | Consulta existente apta para cancelamento | 200 - Consulta cancelada |
| P3 | Consulta já cancelada | Consulta previamente cancelada | 400 - Consulta já está cancelada |

## Casos de Teste

### CT01 - Partição P1: Consulta inexistente

```http
PATCH /api/consultas/ID_INEXISTENTE/cancelar
```

**Resultado esperado**

```json
{
  "error": "Consulta não encontrada."
}
```

### CT02 - Partição P2: Consulta válida

```http
PATCH /api/consultas/663e7972-f2ec-4d28-b498-ae8a8861c5b0/cancelar
```

**Resultado esperado**

```json
{
  "message": "Consulta cancelada."
}
```

### CT03 - Partição P3: Consulta já cancelada

```http
PATCH /api/consultas/663e7972-f2ec-4d28-b498-ae8a8861c5b0/cancelar
```

**Resultado esperado**

```json
{
  "error": "Consulta já está cancelada."
}
```

---

# Documentação da API - Cancelamento de Consultas

## Endpoint

```http
PATCH /api/consultas/:id/cancelar
```

## Descrição

Responsável pelo cancelamento de consultas realizadas pelo paciente.

## Requisição

### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |
| Authorization | Bearer {token} |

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

# Implementação no Postman

```http
PATCH http://localhost:3000/api/consultas/{{consultaId}}/cancelar
```

### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |
| Authorization | Bearer {{token}} |

### Autenticação

Necessário token JWT obtido via:

```http
POST /api/auth/login
```

---

## Caso de Teste 01 - Consulta inexistente

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de consulta não encontrada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Consulta não encontrada.");
});
```

---

## Caso de Teste 02 - Consulta válida

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de cancelamento", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Consulta cancelada.");
});
```

---

## Caso de Teste 03 - Consulta já cancelada

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de consulta já cancelada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Consulta já está cancelada.");
});
```

---

# Relatório de Execução de Testes — API de Cancelamento de Consultas

## Endpoint testado

```http
PATCH /api/consultas/:id/cancelar
```

## Ambiente de testes

- Ferramenta: Postman
- Ambiente: Localhost
- Base URL: http://localhost:3000
- Data de execução: 05/06/2026

## Casos de Teste e Evidências

### CT01 - Consulta inexistente

**Resultado esperado:** 404 - Consulta não encontrada

**Resultado obtido:** 404 - Consulta não encontrada

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "Consulta não encontrada."
}
```

### CT02 - Consulta válida

**Resultado esperado:** 200 - Consulta cancelada

**Resultado obtido:** 200 - Consulta cancelada

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "message": "Consulta cancelada.",
  "consulta": {
    "id": "663e7972-f2ec-4d28-b498-ae8a8861c5b0",
    "status": "cancelada"
  }
}
```

### CT03 - Consulta já cancelada

**Resultado esperado:** 400 - Consulta já está cancelada

**Resultado obtido:** 400 - Consulta já está cancelada

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "Consulta já está cancelada."
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------|----------|----------|
| 3 | 3 | 0 |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema cancelou corretamente consultas válidas, impediu o cancelamento de consultas inexistentes e bloqueou novas tentativas de cancelamento para consultas previamente canceladas.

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

# Modelagem de Testes

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Data ausente | Requisição sem parâmetro data | 400 - Parâmetro data é obrigatório |
| P2 | Médico inexistente | ID de médico inválido | 404 - Médico não encontrado |
| P3 | Médico válido | Médico existente e data válida | 200 - Lista de horários retornada |

## Casos de Teste

### CT01 - Partição P1: Data ausente

```http
GET /api/medicos/435f261d-373b-4ce9-b068-3b6c721c63d6/horarios-disponiveis
```

**Resultado esperado**

```json
{
  "error": "Parâmetro data é obrigatório."
}
```

### CT02 - Partição P2: Médico inexistente

```http
GET /api/medicos/ID_INEXISTENTE/horarios-disponiveis?data=2026-06-20
```

**Resultado esperado**

```json
{
  "error": "Médico não encontrado."
}
```

### CT03 - Partição P3: Médico válido

```http
GET /api/medicos/435f261d-373b-4ce9-b068-3b6c721c63d6/horarios-disponiveis?data=2026-06-20
```

**Resultado esperado**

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

# Documentação da API - Horários Disponíveis de Médicos

## Endpoint

```http
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

## Descrição

Retorna os horários disponíveis e ocupados de um médico para uma data específica.

## Requisição

### Headers

| Key | Value |
|-------|-------|
| Authorization | Bearer {token} |

## Respostas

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

---

# Implementação no Postman

```http
GET http://localhost:3000/api/medicos/{{medicoId}}/horarios-disponiveis?data={{data}}
```

### Headers

| Key | Value |
|-------|-------|
| Authorization | Bearer {{token}} |

### Autenticação

Necessário token JWT obtido via:

```http
POST /api/auth/login
```

---

## Caso de Teste 01 - Data ausente

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de data obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Parâmetro data é obrigatório.");
});
```

---

## Caso de Teste 02 - Médico inexistente

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de médico não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Médico não encontrado.");
});
```

---

## Caso de Teste 03 - Médico válido

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Retorna horários disponíveis", function () {
    var json = pm.response.json();
    pm.expect(json.disponiveis.length).to.be.above(0);
});

pm.test("Retorna horários ocupados", function () {
    var json = pm.response.json();
    pm.expect(json.ocupados).to.include("10:00");
});
```

---

# Relatório de Execução de Testes — API de Horários Disponíveis de Médicos

## Endpoint testado

```http
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

## Ambiente de testes

- Ferramenta: Postman
- Ambiente: Localhost
- Base URL: http://localhost:3000
- Data de execução: 05/06/2026

## Casos de Teste e Evidências

### CT01 - Data ausente

**Resultado esperado:** 400 - Parâmetro data é obrigatório

**Resultado obtido:** 400 - Parâmetro data é obrigatório

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "Parâmetro data é obrigatório."
}
```

### CT02 - Médico inexistente

**Resultado esperado:** 404 - Médico não encontrado

**Resultado obtido:** 404 - Médico não encontrado

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "error": "Médico não encontrado."
}
```

### CT03 - Médico válido

**Resultado esperado:** 200 - Lista de horários retornada

**Resultado obtido:** 200 - Lista de horários retornada

**Status:** Aprovado

**Evidência (Response Body - Postman)**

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

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------|----------|----------|
| 3 | 3 | 0 |

## Conclusão

Os testes demonstraram que o endpoint valida corretamente a presença do parâmetro obrigatório, identifica médicos inexistentes e retorna corretamente os horários disponíveis e ocupados para médicos válidos.