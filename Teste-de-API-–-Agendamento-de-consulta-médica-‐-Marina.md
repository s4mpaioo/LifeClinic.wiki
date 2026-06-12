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

**201 - Consulta agendada com sucesso**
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
**404 - Médico não encontrado**
```json
{
  "error": "Médico não encontrado."
}
```
**409 - Horário já ocupado**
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

## Relatório de Execução de Testes — API de consultas
**Endpoint testado**
```
POST /api/auth/cadastro
```

**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 31/05/2026

**Casos de Teste e Evidências**

**C1 - Médico não encontrado**

**Resultado esperado:** 400 - Médico não encontrado

**Resultado obtido:** 400 - CPF Médico não encontrado

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Médico não encontrado." }
```

**C2 - Horário já ocupado**

**Resultado esperado:** 409 - Horário já ocupado

**Resultado obtido:** 409 - Horário já ocupado

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Horário já ocupado." }
```

**C3 - Dados obrigatórios**

**Resultado esperado:** 400 - Dados obrigatórios

**Resultado obtido:** 400 - Dados obrigatórios
**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Médico, data e horário são obrigatórios." }
```

**C4 - Consulta agendada**

**Resultado esperado:** 201 - Consulta agendada com sucesso

**Resultado obtido:** 201 - Consulta agendada com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{
  "message": "Consulta agendada com sucesso!",
  "consulta": {
    "id": "a1b2c3d4",
    "medicoId": "435f261d-373b-4ce9-b068-3b6c721c63d6",
    "data": "2026-06-11",
    "horario": "10:00",
    "motivo": "Consulta de rotina",
    "status": "agendada"
  }
}
```
--- 

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---------|-----------|---------|
| 4 | 4 | 0 | 

---

## Conclusão

Os testes executados demonstram que o endpoint de consultas está funcionando corretamente, validando entradas inválidas, bloqueando conflitos entre os horários e realizando agendamentos conforme esperado.

---

# Segundo teste - API de Médicos
Endpoint 
```
GET /api/medicos
```
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Token não fornecido | Requisição sem token de autenticação | Erro: Token não fornecido
P2 | Token invalido | Token expirado ou invalido | Erro: Token expirado ou inválido
P3 | Token valido | Requisição autenticada | Lista de médicos retornada com sucesso

---

### Casos de teste

**C1: Token não fornecido**  

**Headers**  
```json
{}
```
**Resultado esperado**
```
401 - Token não fornecido
```
<img width="595" height="328" alt="Captura de tela 2026-06-01 234616" src="https://github.com/user-attachments/assets/0cf69dd6-4bb1-40eb-a96b-2d4a2f673606" />

---

**C2: Token expirado ou inválido**  

**Headers**  
```json
{
  "Authorization": "Bearer .vDQ63"
}
```
**Resultado esperado**
```
401 - Token expirado ou inválido
```
<img width="601" height="320" alt="Captura de tela 2026-06-01 235337" src="https://github.com/user-attachments/assets/d7ba98be-c1c2-4b8d-85a9-ba89a79a8e21" />

---

**C3: Token válido**  

**Headers**  
```json
{
  "Authorization": "Bearer {token_valido}"
}
```
**Resultado esperado**
```
200 - Lista de médicos retornada com sucesso
```
<img width="601" height="670" alt="Captura de tela 2026-06-01 235640" src="https://github.com/user-attachments/assets/2c8a8de9-959d-4a14-91d5-09ac05f90306" />

---

## Documentação Endpoint
Endpoint
```
GET /api/medicos
```
**Descrição**

Responsável por listar os médicos cadastrados no sistema.

**Requisição**

**Headers**

```http
Authorization: Bearer {token}
Content-Type: application/json
``` 
**Respostas**

**200 - Lista de médicos retornada com sucesso**
```json
[
  {
    "id": "435f261d-373b-4ce9-b068-3b6c721c63d6",
    "nome": "Dr. Carlos Oliveira",
    "especialidade": "Clínica Geral",
    "crm": "CRM-SP 123456"
  },
  {
    "id": "81a18e18-6746-49bd-b2f4-f69c2a73d737",
    "nome": "Dra. Ana Paula Souza",
    "especialidade": "Cardiologia",
    "crm": "CRM-SP 654321"
  }
]
```
**401 - Token não fornecido**
```json
{
  "error": "Token não fornecido."
}
```
**401 - Token expirado ou inválido**
```json
{
  "error": "Token expirado ou inválido."
}
```

---

## Implementação no Postman
```
GET http://localhost:3000/api/medicos
```
| Key | Value |
|---------|-----------|
| Authorization | Bearer {token} |

**Autenticação**
Necessário token obtido via login 

**Caso de Teste 01 - Token não fornecido**

**Headers**

```json
{}
```

**Testes (Postman)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de token não fornecido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Token não fornecido.");
});
```
---

**Caso de Teste 02 - Token inválido**

**Headers**

```json
{
  "Authorization": "Bearer .vDQ63"
}
```
**Testes (Postman)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de token inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Token expirado ou inválido.");
});
```
---

**Caso de Teste 04 - Token válido**

**Headers**

```json
{
  "Authorization": "Bearer {token_valido}"
}
```
**Testes (Postman)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Retorna lista de médicos", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an("array");
});
```
---

## Relatório de Execução de Testes — API de médicos
**Endpoint testado**
```
POST /api/medicos
```

**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 01/06/2026

**Casos de Teste e Evidências**

**C1 - Token não fornecido**

**Resultado esperado:** 400 - Token não fornecido

**Resultado obtido:** 400 - Token não fornecido

**Status:** Aprovado

**Evidência 
```json
{
  "error": "Token não fornecido."
}
```

**C2 - Token inválido**

**Resultado esperado:** 409 - Token expirado ou inválido

**Resultado obtido:** 409 - Token expirado ou inválido

**Status:** Aprovado

**Evidência 
```json
{
  "error": "Token expirado ou inválido."
}
```

**C3 - Token válido**

**Resultado esperado:** 400 - Lista de médicos retornada com sucesso

**Resultado obtido:** 400 - Lista de médicos retornada com sucesso

**Status:** Aprovado

**Evidência**
```json
{ "error": "Médico, data e horário são obrigatórios." }
```

**C4 - Consulta agendada**

**Resultado esperado:** 201 - Consulta agendada com sucesso

**Resultado obtido:** 201 - Consulta agendada com sucesso

**Status:** Aprovado

**Evidência**
```json
[
    {
        "id": "435f261d-373b-4ce9-b068-3b6c721c63d6",
        "nome": "Dr. Carlos Oliveira",
        "especialidade": "Clínica Geral",
        "crm": "CRM-SP 123456",
        "horarios": [
            "08:00",
            "09:00",
            "10:00",
            "11:00",
            "13:00",
            "14:00",
            "15:00",
            "16:00"
        ]
    },
    {
        "id": "81a18e18-6746-49bd-b2f4-f69c2a73d737",
        "nome": "Dra. Ana Paula Souza",
        "especialidade": "Cardiologia",
        "crm": "CRM-SP 654321",
        "horarios": [
            "08:00",
            "09:00",
            "10:00",
            "14:00",
            "15:00",
            "16:00",
            "17:00"
        ]
    }
]
```
--- 

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---------|---------|---------|
| 3 | 3 | 0 |

---

## Conclusão

Os testes executados demonstram que o endpoint GET /api/medicos está funcionando corretamente, permitindo acesso apenas para usuários autenticados e retornando a lista de médicos quando um token válido é fornecido.

---

# Modelagem de Teste Web 

## Interface

`http://localhost:5501/frontend/dashboard.html`
`http://localhost:5501/frontend/consultas.html`

## Tabela de Decisão

| Condição / Regra | CTUI05 | CTUI06 |
|---|---|---|
| R1 — Token válido no localStorage | S | S |
| R2 — Tela Dashboard acessada | S | N |
| R3 — Tela Consultas acessada | N | S |
| Resultado esperado | Dashboard carregado | Consultas carregada |

## Casos de Teste Derivados da Tabela de Decisão

**CTUI05 — Validação da Regra**

| Campo | Valor |
|---|---|
| lc_token | token_teste |
| lc_usuario | {"nome":"Pedro"} |
| Tela acessada | dashboard.html |

**Resultado esperado:**

```
Dashboard carregado exibindo: "Bem-vindo", "Agendar Consulta", "Minhas Consultas", "Meus Medicamentos" e elemento nomeUsuario visível.
```

**CTUI06 — Validação da Regra**

| Campo | Valor |
|---|---|
| lc_token | token_teste |
| lc_usuario | {"nome":"Pedro"} |
| Tela acessada | consultas.html |

**Resultado esperado:**

```
Tela de consultas carregada exibindo: "Histórico e Agendamentos", "Nova Consulta", tabela tabelaConsultas, botões btnAnterior e btnProximo visíveis.
```

## Implementação — Robot Framework com SeleniumLibrary

**Suite de Teste — ui_tests.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}        http://localhost:5501/frontend
${BROWSER}    chrome

*** Keywords ***
Realizar Login Fake
    Execute Javascript    localStorage.setItem('lc_token','token_teste')
    Execute Javascript    localStorage.setItem('lc_usuario','{"nome":"Pedro"}')

Abrir Sistema Logado
    Open Browser    ${URL}/index.html    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Realizar Login Fake
    Sleep    1s

*** Test Cases ***
CTUI05 - Validar Dashboard
    [Documentation]    Verifica se o dashboard é carregado corretamente após autenticação.
    Abrir Sistema Logado
    Go To    http://localhost:5501/frontend/dashboard.html
    Sleep    2s
    Wait Until Page Contains    Bem-vindo
    Wait Until Page Contains    Agendar Consulta
    Wait Until Page Contains    Minhas Consultas
    Wait Until Page Contains    Meus Medicamentos
    Element Should Be Visible    id=nomeUsuario
    Close Browser

CTUI06 - Validar Tela Consultas
    [Documentation]    Verifica se a tela de consultas é carregada corretamente.
    Abrir Sistema Logado
    Go To    http://localhost:5501/frontend/consultas.html
    Sleep    2s
    Wait Until Page Contains    Histórico e Agendamentos
    Wait Until Page Contains    Nova Consulta
    Element Should Be Visible    id=tabelaConsultas
    Element Should Be Visible    id=btnAnterior
    Element Should Be Visible    id=btnProximo
    Close Browser
```

**Comando de execução utilizado**

```bash
python -m robot ui_tests.robot
```

## Resultados da Execução

**Ambiente de Testes**

| Item | Valoor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5501/frontend/ |
| Data de execução | 12/06/2026 |

**Evidências dos Casos de Teste**

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CTUI05 — Validar Dashboard | Dashboard carregado com textos e elemento nomeUsuario visível | Dashboard carregado com textos e elemento nomeUsuario visível | Aprovado |
| CTUI06 — Validar Tela Consultas | Tela carregada com tabela e botões de paginação visíveis | Tela carregada com tabela e botões de paginação visíveis | Aprovado |

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---|---|---|
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/s4mpaioo/LifeClinic/blob/main/evid%C3%AAnciasmarina/report.html) |
| `log.html` | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/s4mpaioo/LifeClinic/blob/main/evid%C3%AAnciasmarina/log.html) |
| `output.xml` | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/s4mpaioo/LifeClinic/blob/main/evid%C3%AAnciasmarina/output.xml) |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado das telas de Dashboard e Consultas, sem divergências entre os resultados esperados e os resultados obtidos.

