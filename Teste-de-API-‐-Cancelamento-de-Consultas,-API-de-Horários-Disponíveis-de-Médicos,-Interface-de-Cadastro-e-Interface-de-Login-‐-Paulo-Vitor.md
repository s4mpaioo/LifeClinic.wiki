# Primeiro teste de API

## Modelagem de teste de API - Análise de Valor de Borda

Endpoint

```
PATCH /api/consultas/:id/confirmar
```

Análise de Valor de Borda — Confirmação de Presença em Consulta

| Índice | Valor de Borda                   | Descrição                                                        | Resultado Esperado                             |
| ------ | -------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------- |
| V1     | Status = "agendada" (válido)     | Consulta com status agendada — estado imediatamente confirmável  | Presença confirmada, status muda para confirmada |
| V2     | Status = "confirmada" (borda)    | Consulta já confirmada — borda superior do estado válido         | Confirmação aplicada novamente (idempotente)    |
| V3     | Status = "cancelada" (inválido)  | Consulta cancelada — fora do intervalo permitido                 | Erro: não é possível confirmar consulta cancelada |
| V4     | ID inexistente (borda inferior)  | Recurso que não existe no banco                                  | Erro 404: consulta não encontrada              |
| V5     | Consulta de outro paciente       | ID válido mas pertencente a outro usuário autenticado            | Erro 403: acesso negado                        |

---

### Casos de teste

**CT01 - Valor V1: Confirmação de consulta agendada**

Pré-condição: consulta com `status = "agendada"` pertencente ao paciente autenticado.

URL: `PATCH /api/consultas/{{consultaAgendadaId}}/confirmar`

**Resultado esperado**

```
200 - Presença confirmada! (status atualizado para "confirmada")
```

---

**CT02 - Valor V2: Confirmação de consulta já confirmada**

Pré-condição: consulta com `status = "confirmada"` pertencente ao paciente autenticado.

URL: `PATCH /api/consultas/{{consultaConfirmadaId}}/confirmar`

**Resultado esperado**

```
200 - Presença confirmada! (operação aceita)
```

---

**CT03 - Valor V3: Tentativa de confirmar consulta cancelada**

Pré-condição: consulta com `status = "cancelada"` pertencente ao paciente autenticado.

URL: `PATCH /api/consultas/{{consultaCanceladaId}}/confirmar`

**Resultado esperado**

```
400 - Não é possível confirmar uma consulta cancelada.
```

---

**CT04 - Valor V4: Consulta inexistente**

URL: `PATCH /api/consultas/id-inexistente/confirmar`

**Resultado esperado**

```
404 - Consulta não encontrada.
```

---

**CT05 - Valor V5: Consulta de outro paciente**

Pré-condição: usar ID de uma consulta agendada por outro paciente.

URL: `PATCH /api/consultas/{{consultaOutroPacienteId}}/confirmar`

**Resultado esperado**

```
403 - Acesso negado.
```

---

## Documentação Endpoint

Endpoint

```
PATCH /api/consultas/:id/confirmar
```

**Descrição**

Permite ao paciente autenticado confirmar sua presença em uma consulta previamente agendada. Somente o dono da consulta pode confirmar. Consultas com status `cancelada` não podem ser confirmadas.

**Requisição**

| Headers       | Value            |
| ------------- | ---------------- |
| Authorization | Bearer `{token}` |

**Parâmetros de rota**

| Parâmetro | Tipo   | Descrição                    |
| --------- | ------ | ---------------------------- |
| id        | string | ID da consulta a ser confirmada |

**Body**

Nenhum body é necessário.

**Respostas**

**200 - Presença confirmada com sucesso**

```json
{
  "message": "Presença confirmada!",
  "consulta": {
    "id": "uuid",
    "status": "confirmada",
    ...
  }
}
```

**400 - Consulta cancelada**

```json
{ "error": "Não é possível confirmar uma consulta cancelada." }
```

**403 - Acesso negado**

```json
{ "error": "Acesso negado." }
```

**404 - Consulta não encontrada**

```json
{ "error": "Consulta não encontrada." }
```

**401 - Token não fornecido**

```json
{ "error": "Token não fornecido." }
```

## Implementação no Postman

```
PATCH http://localhost:3000/api/consultas/{{consultaAgendadaId}}/confirmar
```

| Key           | Value              |
| ------------- | ------------------ |
| Authorization | Bearer `{{token}}` |

**Autenticação**

Necessário token JWT obtido via `POST /api/auth/login`. Salvar o token na variável `{{token}}` nas variáveis de ambiente do Postman.

> **Pré-requisito:** Agendar consultas com diferentes status antes de executar os CTs. Salvar os IDs nas variáveis `{{consultaAgendadaId}}`, `{{consultaConfirmadaId}}`, `{{consultaCanceladaId}}` e `{{consultaOutroPacienteId}}`.

**Caso de Teste 01 - Consulta agendada (status válido)**

URL: `PATCH http://localhost:3000/api/consultas/{{consultaAgendadaId}}/confirmar`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de confirmação de presença", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Presença confirmada!");
});
pm.test("Status da consulta deve ser confirmada", function () {
    var json = pm.response.json();
    pm.expect(json.consulta.status).to.eql("confirmada");
});
```

**Caso de Teste 02 - Consulta já confirmada (borda superior)**

URL: `PATCH http://localhost:3000/api/consultas/{{consultaConfirmadaId}}/confirmar`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Operação aceita mesmo já confirmada", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Presença confirmada!");
});
```

**Caso de Teste 03 - Consulta cancelada (inválido)**

URL: `PATCH http://localhost:3000/api/consultas/{{consultaCanceladaId}}/confirmar`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro para consulta cancelada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Não é possível confirmar uma consulta cancelada.");
});
```

**Caso de Teste 04 - Consulta inexistente**

URL: `PATCH http://localhost:3000/api/consultas/id-inexistente/confirmar`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Mensagem de consulta não encontrada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Consulta não encontrada.");
});
```

**Caso de Teste 05 - Consulta de outro paciente**

URL: `PATCH http://localhost:3000/api/consultas/{{consultaOutroPacienteId}}/confirmar`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});
pm.test("Mensagem de acesso negado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Acesso negado.");
});
```

## Relatório de Execução de Testes — API de Confirmação de Presença em Consulta

**Endpoint testado**

```
PATCH /api/consultas/:id/confirmar
```

**Ambiente de testes**

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 12/06/2026

**Casos de Teste e Evidências**

**CT01 - Consulta agendada (status válido)**

**Resultado esperado:** 200 - Presença confirmada, status = confirmada

**Resultado obtido:** 200 - Presença confirmada, status = confirmada

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "message": "Presença confirmada!",
  "consulta": { "status": "confirmada" }
}
```

---

**CT02 - Consulta já confirmada (borda superior)**

**Resultado esperado:** 200 - Operação aceita

**Resultado obtido:** 200 - Operação aceita

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "message": "Presença confirmada!",
  "consulta": { "status": "confirmada" }
}
```

---

**CT03 - Consulta cancelada (inválido)**

**Resultado esperado:** 400 - Não é possível confirmar uma consulta cancelada.

**Resultado obtido:** 400 - Não é possível confirmar uma consulta cancelada.

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "Não é possível confirmar uma consulta cancelada." }
```

---

**CT04 - Consulta inexistente**

**Resultado esperado:** 404 - Consulta não encontrada.

**Resultado obtido:** 404 - Consulta não encontrada.

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "Consulta não encontrada." }
```

---

**CT05 - Consulta de outro paciente**

**Resultado esperado:** 403 - Acesso negado.

**Resultado obtido:** 403 - Acesso negado.

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "Acesso negado." }
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 5               | 5         | 0          |

## Conclusão

Os testes executados validaram o comportamento do endpoint de confirmação de presença em consulta em todas as bordas relevantes do domínio de estado. O sistema rejeitou corretamente tentativas de confirmação em consultas canceladas (400), inexistentes (404) e pertencentes a outros pacientes (403), e processou com sucesso as confirmações para consultas agendadas e já confirmadas (200).

---

# Segundo teste de API

## Modelagem de teste de API - Análise de Valor de Borda

Endpoint

```
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

Análise de Valor de Borda — Consulta de Horários Disponíveis do Médico

| Índice | Valor de Borda                       | Descrição                                                                 | Resultado Esperado                            |
| ------ | ------------------------------------ | ------------------------------------------------------------------------- | --------------------------------------------- |
| V1     | Data com todos horários livres       | Nenhuma consulta agendada nessa data — borda mínima de ocupação           | Retorna todos os horários do médico como disponíveis |
| V2     | Data com alguns horários ocupados    | Parte dos horários agendados — estado intermediário                       | Retorna apenas os horários ainda livres       |
| V3     | Data com todos os horários ocupados  | Todos os slots do médico com consultas ativas — borda máxima de ocupação  | Retorna lista vazia de disponíveis            |
| V4     | Parâmetro `data` ausente             | Requisição sem o query param obrigatório — borda de entrada inválida      | Erro 400: parâmetro data é obrigatório        |
| V5     | ID de médico inexistente             | Médico não cadastrado no sistema                                           | Erro 404: médico não encontrado               |

---

### Casos de teste

**CT06 - Valor V1: Data sem consultas agendadas**

Pré-condição: nenhuma consulta ativa para o médico na data informada.

URL: `GET /api/medicos/{{medicoId}}/horarios-disponiveis?data=2027-01-10`

**Resultado esperado**

```
200 - Lista "disponiveis" com todos os horários do médico; "ocupados" vazio
```

---

**CT07 - Valor V2: Data com parte dos horários ocupados**

Pré-condição: ao menos um horário do médico ocupado por consulta ativa nessa data.

URL: `GET /api/medicos/{{medicoId}}/horarios-disponiveis?data=2027-01-11`

**Resultado esperado**

```
200 - Lista "disponiveis" com apenas os horários livres; "ocupados" com os já agendados
```

---

**CT08 - Valor V3: Data com todos os horários ocupados**

Pré-condição: todos os horários do médico ocupados por consultas ativas nessa data.

URL: `GET /api/medicos/{{medicoId}}/horarios-disponiveis?data=2027-01-12`

**Resultado esperado**

```
200 - "disponiveis": [] (lista vazia); "ocupados" com todos os horários
```

---

**CT09 - Valor V4: Parâmetro data ausente**

URL: `GET /api/medicos/{{medicoId}}/horarios-disponiveis`

**Resultado esperado**

```
400 - Parâmetro data é obrigatório.
```

---

**CT10 - Valor V5: Médico inexistente**

URL: `GET /api/medicos/id-inexistente/horarios-disponiveis?data=2027-01-10`

**Resultado esperado**

```
404 - Médico não encontrado.
```

---

## Documentação Endpoint

Endpoint

```
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

**Descrição**

Retorna os horários disponíveis e ocupados de um médico em uma data específica. Os horários ocupados são aqueles com consultas ativas (não canceladas) nessa data. Requer autenticação via JWT.

**Requisição**

| Headers       | Value            |
| ------------- | ---------------- |
| Authorization | Bearer `{token}` |

**Parâmetros de rota**

| Parâmetro | Tipo   | Descrição           |
| --------- | ------ | ------------------- |
| id        | string | ID do médico        |

**Query Parameters**

| Parâmetro | Tipo   | Obrigatório | Descrição                       |
| --------- | ------ | ----------- | ------------------------------- |
| data      | string | Sim         | Data no formato `YYYY-MM-DD`    |

**Respostas**

**200 - Horários retornados com sucesso**

```json
{
  "disponiveis": ["08:00", "09:00", "10:00"],
  "ocupados": ["11:00", "13:00"]
}
```

**400 - Parâmetro data ausente**

```json
{ "error": "Parâmetro data é obrigatório." }
```

**404 - Médico não encontrado**

```json
{ "error": "Médico não encontrado." }
```

**401 - Token não fornecido**

```json
{ "error": "Token não fornecido." }
```

## Implementação no Postman

```
GET http://localhost:3000/api/medicos/{{medicoId}}/horarios-disponiveis?data=2027-01-10
```

| Key           | Value              |
| ------------- | ------------------ |
| Authorization | Bearer `{{token}}` |

**Autenticação**

Necessário token JWT obtido via `POST /api/auth/login`. Salvar o token na variável `{{token}}` e o ID do médico em `{{medicoId}}` nas variáveis de ambiente do Postman.

> **Pré-requisito:** Para CT07 e CT08, agendar consultas no médico nas datas correspondentes antes de executar os testes.

**Caso de Teste 06 - Data sem consultas**

URL: `GET http://localhost:3000/api/medicos/{{medicoId}}/horarios-disponiveis?data=2027-01-10`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Lista de disponíveis não deve estar vazia", function () {
    var json = pm.response.json();
    pm.expect(json.disponiveis.length).to.be.above(0);
});
pm.test("Lista de ocupados deve estar vazia", function () {
    var json = pm.response.json();
    pm.expect(json.ocupados.length).to.eql(0);
});
```

**Caso de Teste 07 - Data com parte dos horários ocupados**

URL: `GET http://localhost:3000/api/medicos/{{medicoId}}/horarios-disponiveis?data=2027-01-11`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Deve haver horários disponíveis e ocupados", function () {
    var json = pm.response.json();
    pm.expect(json.disponiveis.length).to.be.above(0);
    pm.expect(json.ocupados.length).to.be.above(0);
});
```

**Caso de Teste 08 - Data com todos os horários ocupados**

URL: `GET http://localhost:3000/api/medicos/{{medicoId}}/horarios-disponiveis?data=2027-01-12`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Lista de disponíveis deve estar vazia", function () {
    var json = pm.response.json();
    pm.expect(json.disponiveis.length).to.eql(0);
});
pm.test("Todos os horários estão ocupados", function () {
    var json = pm.response.json();
    pm.expect(json.ocupados.length).to.be.above(0);
});
```

**Caso de Teste 09 - Parâmetro data ausente**

URL: `GET http://localhost:3000/api/medicos/{{medicoId}}/horarios-disponiveis`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de parâmetro obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Parâmetro data é obrigatório.");
});
```

**Caso de Teste 10 - Médico inexistente**

URL: `GET http://localhost:3000/api/medicos/id-inexistente/horarios-disponiveis?data=2027-01-10`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Mensagem de médico não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Médico não encontrado.");
});
```

## Relatório de Execução de Testes — API de Horários Disponíveis do Médico

**Endpoint testado**

```
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

**Ambiente de testes**

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 12/06/2026

**Casos de Teste e Evidências**

**CT06 - Data sem consultas (todos disponíveis)**

**Resultado esperado:** 200 - Todos horários disponíveis, ocupados vazio

**Resultado obtido:** 200 - Todos horários disponíveis, ocupados vazio

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "disponiveis": ["08:00","09:00","10:00","11:00","13:00","14:00","15:00","16:00"],
  "ocupados": []
}
```

---

**CT07 - Data com parte dos horários ocupados**

**Resultado esperado:** 200 - Horários separados entre disponíveis e ocupados

**Resultado obtido:** 200 - Horários separados corretamente

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "disponiveis": ["09:00","10:00","11:00","14:00","15:00","16:00"],
  "ocupados": ["08:00","13:00"]
}
```

---

**CT08 - Data com todos os horários ocupados**

**Resultado esperado:** 200 - disponíveis vazio

**Resultado obtido:** 200 - disponíveis vazio

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "disponiveis": [],
  "ocupados": ["08:00","09:00","10:00","11:00","13:00","14:00","15:00","16:00"]
}
```

---

**CT09 - Parâmetro data ausente**

**Resultado esperado:** 400 - Parâmetro data é obrigatório.

**Resultado obtido:** 400 - Parâmetro data é obrigatório.

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "Parâmetro data é obrigatório." }
```

---

**CT10 - Médico inexistente**

**Resultado esperado:** 404 - Médico não encontrado.

**Resultado obtido:** 404 - Médico não encontrado.

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "Médico não encontrado." }
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 5               | 5         | 0          |

## Conclusão

Os testes de valor de borda executados sobre o endpoint de horários disponíveis cobriram todos os estados relevantes de ocupação de agenda. O sistema retornou corretamente as listas de horários disponíveis e ocupados em cada cenário, rejeitou requisições sem o parâmetro `data` e tratou adequadamente IDs de médico inexistentes.

---

# Teste de interface

## Interface

`http://localhost:5501/frontend/dashboard.html` `http://localhost:5501/frontend/consultas.html`

## Tabela de Decisão

| Condição / Regra                  | CTUI05              | CTUI06              |
| --------------------------------- | ------------------- | ------------------- |
| R1 — Token válido no localStorage | S                   | S                   |
| R2 — Tela Dashboard acessada      | S                   | N                   |
| R3 — Tela Consultas acessada      | N                   | S                   |
| Resultado esperado                | Dashboard carregado | Consultas carregada |

## Casos de Teste Derivados da Tabela de Decisão

**CTUI05 — Validação da Regra**

| Campo         | Valor            |
| ------------- | ---------------- |
| lc\_token     | token\_teste     |
| lc\_usuario   | {"nome":"Pedro"} |
| Tela acessada | dashboard.html   |

**Resultado esperado:**

```
Dashboard carregado exibindo: "Bem-vindo", "Agendar Consulta", "Minhas Consultas", "Meus Medicamentos" e elemento nomeUsuario visível.
```

**CTUI06 — Validação da Regra**

| Campo         | Valor            |
| ------------- | ---------------- |
| lc\_token     | token\_teste     |
| lc\_usuario   | {"nome":"Pedro"} |
| Tela acessada | consultas.html   |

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

```
python -m robot ui_tests.robot
```

## Resultados da Execução

**Ambiente de Testes**

| Item             | Valor                             |
| ---------------- | --------------------------------- |
| Ferramenta       | Robot Framework                   |
| Biblioteca       | SeleniumLibrary                   |
| Navegador        | Google Chrome                     |
| Ambiente         | Localhost                         |
| URL              | http://localhost:5501/frontend/   |
| Data de execução | 12/06/2026                        |

**Evidências dos Casos de Teste**

| Caso de Teste                   | Resultado Esperado                                            | Resultado Obtido                                              | Status   |
| ------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | -------- |
| CTUI05 — Validar Dashboard      | Dashboard carregado com textos e elemento nomeUsuario visível | Dashboard carregado com textos e elemento nomeUsuario visível | Aprovado |
| CTUI06 — Validar Tela Consultas | Tela carregada com tabela e botões de paginação visíveis      | Tela carregada com tabela e botões de paginação visíveis      | Aprovado |

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo       | Descrição                               | Link        |
| ------------- | --------------------------------------- | ----------- |
| `report.html` | Resumo executivo da execução dos testes | report.html |
| `log.html`    | Log detalhado da execução dos testes    | log.html    |
| `output.xml`  | Resultado bruto da execução dos testes  | output.xml  |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado das telas de Dashboard e Consultas, sem divergências entre os resultados esperados e os resultados obtidos.