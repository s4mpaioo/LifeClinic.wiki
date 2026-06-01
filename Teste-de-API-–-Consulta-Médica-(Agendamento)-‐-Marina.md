## Modelagem - Particionamento de Equivalência
Endpoint 
```
POST api/consultas
```

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Médico inválido | ID de médico inexistente | Erro: médico não encontrado
P2 | Horário indisponível | Horário já ocupado para o médico selecionado | Erro: horário indisponível
P3 | Dados obrigatórios | Falta de médico, data, horário ou motivo | Erro: campos obrigatórios
P4 | Consulta agendada | Médico existente + horário livre + dados completos | Consulta agendada com sucesso

---

### Casos de teste

**C1: Médico inválido**
```json
{
  "medicoId": "byw5372whw12whyw3",
  "data": "2026-06-10",
  "horario": "09:00",
  "motivo": "Dor de cabeça"
}
```
**Resultado esperado**
```
404 - médico não encontrado
```
<img width="596" height="364" alt="Captura de tela 2026-06-01 104505" src="https://github.com/user-attachments/assets/441c3607-a372-4994-9d36-b8da87dde5f3" />  

---

**C2: Horário indisponível**
```json
{
  "medicoId": "435f261d-373b-4ce9-b068-3b6c721c63d6",
  "data": "2026-06-10",
  "horario": "09:00",
  "motivo": "Consulta repetida para teste"
}
```
**Resultado esperado**
```
409 - Horário já ocupado
```
<img width="593" height="377" alt="Captura de tela 2026-06-01 110149" src="https://github.com/user-attachments/assets/faa9d28f-bd30-46a6-aadd-e532e2d3eaf7" /> 

---

**C3: Dados obrigatórios**
```json
{
 "medicoId": "",
 "data": "",
 "horario": "",
 "motivo": ""
}
```
**Resultado esperado**
```
400 - Médico, data e horário são obrigatórios
```
<img width="599" height="383" alt="Captura de tela 2026-06-01 110809" src="https://github.com/user-attachments/assets/ac4f4cfc-9c01-4a58-ae0c-9631740ab7f9" />

---

**C4: Consulta agendada**
```json
{
  "medicoId": "435f261d-373b-4ce9-b068-3b6c721c63d6",
  "data": "2026-06-11",
  "horario": "10:00",
  "motivo": "Consulta de rotina"
}
```
**Resultado esperado**
```
201 - Consulta agendada com sucesso!
```
<img width="590" height="614" alt="Captura de tela 2026-06-01 111006" src="https://github.com/user-attachments/assets/2cf9a4a5-47fe-487d-8796-f477fe98534a" />

---

## Documentação Endpoint
Endpoint
```
POST /api/consultas 
```
**Descrição**

Responsável pelo agendamento de consultas médicas no sistema

**Requisição**

**Headers**

```
Content-Type application/json
```
**Body**
```json
{
 "medicoId": "string",
 "data": "YYYY-MM-DD",
 "horario": "HH:MM",
 "motivo": "string"
}
```
**Respostas**

**201 — Consulta agendada com sucesso**
```json
{
  "message": "Consulta agendada com sucesso!",
  "consulta": {
    "id": "a1b2c3d4",
    "medicoId": "435f261d-373b-4ce9-b068-3b6c721c63d6",
    "data": "2026-06-11",
    "horario": "10:00",
    "motivo": "Consulta de rotina",
    "status": "agendada",
    "criadoEm": "2026-06-01T12:00:00Z"
  }
}
```
**400 - Campos obrigatórios**
```json
{
  "error": "Médico, data e horário são obrigatórios."
}
```
**404 — Médico não encontrado**
```json
{
  "error": "Médico não encontrado."
}
```
**409 — Horário já ocupado**
```json
{
  "error": "Horário já ocupado."
}
```

## Implementação no Postman
```
POST http://localhost:3000/api/consultas
```
| Key | Value |
|---------|-----------|
| Authorization | Bearer {token} |

**Autenticação**
Necessário token obtido via login 

**Caso de Teste 01 - Médico não encontrado**

**Body (Request)**
```json
{
  "medicoId": "byw5372whw12whyw3",
  "data": "2026-06-10",
  "horario": "09:00",
  "motivo": "Dor de cabeça"
}
```
**Testes (Postman)**
```JavaScript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de médico não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Médico não encontrado.");
});
```
---

**Caso de Teste 02 - Horário indisponível**

**Body (Request)**
```json
{
  "medicoId": "435f261d-373b-4ce9-b068-3b6c721c63d6",
  "data": "2026-06-10",
  "horario": "09:00",
  "motivo": "Consulta repetida para teste"
}
```
**Testes (Postman)**
```JavaScript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de horário ocupado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Horário já ocupado.");
});
```
---

**Caso de Teste 03 - Dados obrigatórios**

**Body (Request)**
```json
{
  "medicoId": "",
  "data": "",
  "horario": "",
  "motivo": ""
}
```
**Testes (Postman)**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Médico, data e horário são obrigatórios.");
});
```
---

**Caso de Teste 04 - Consulta agendada**

**Body (Request)**
```json
{
  "medicoId": "435f261d-373b-4ce9-b068-3b6c721c63d6",
  "data": "2026-06-11",
  "horario": "10:00",
  "motivo": "Consulta de rotina"
}
```
**Testes (Postman)**
```JavaScript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Consulta agendada com sucesso!");
});

pm.test("Retorna objeto consulta", function () {
    var json = pm.response.json();
    pm.expect(json.consulta).to.be.an("object");
});
```
---

