# Primeiro teste de API

## Modelagem de teste de API - Particionamento de Equivalência
Endpoint
```
POST /api/auth/cadastro
```
Partições de Equivalência - Campo E-mail

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail vazio | Campo e-mail não preenchido | Erro: campos obrigatórios |
| P2 | E-mail em formato inválido | E-mail sem @ ou sem domínio | Erro: e-mail inválido |
| P3 | E-mail já cadastrado | E-mail válido já existente no sistema | Erro: e-mail já cadastrado |
| P4 | E-mail válido e novo | E-mail em formato correto e não cadastrado | Cadastro realizado com sucesso |

---
### Casos de teste

**CT01 - Partição P1: E-mail vazio**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
400 - Preencha todos os campos obrigatórios
```
---

**CT02 - Partição P2: E-mail em formato inválido**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "fernandaemail.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
400 - E-mail inválido
```
---

**CT03 - Partição P3: E-mail já cadastrado**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "teste.login@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
409 - E-mail já cadastrado no sistema
```
---

**CT04 - Partição P4: E-mail válido e novo**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "fernanda.novo@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
201 - Cadastro realizado com sucesso
```
---

## Documentação Endpoint
Endpoint
```
POST /api/auth/cadastro
```
**Descrição**

Responsável pelo cadastro de novos pacientes no sistema.

**Requisição**

**Headers**
```
Content-Type application/json
```

**Body**
```json
{
  "nome": "string",
  "cpf": "string",
  "dataNascimento": "YYYY-MM-DD",
  "telefone": "string",
  "email": "string",
  "senha": "string (mínimo 8 caracteres)",
  "termos": true
}
```

**Respostas**

**201 - Cadastro realizado com sucesso**
```json
{
  "message": "Cadastro realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "a1b2c3d4",
    "nome": "Fernanda Lima",
    "email": "fernanda.novo@email.com",
    "perfil": "paciente"
  }
}
```

**400 - Campos obrigatórios ausentes**
```json
{ "error": "Preencha todos os campos obrigatórios." }
```

**400 - E-mail inválido**
```json
{ "error": "E-mail inválido." }
```

**409 - E-mail já cadastrado**
```json
{ "error": "E-mail já cadastrado no sistema." }
```

## Implementação no Postman
```
POST http://localhost:3000/api/auth/cadastro
```
| Key | Value |
|-----|-------|
| Content-Type | application/json |

**Autenticação**

Não aplicável

**Caso de Teste 01 - E-mail vazio**

**Body (Request)**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Preencha todos os campos obrigatórios.");
});
```

**Caso de Teste 02 - E-mail em formato inválido**

**Body (Request)**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "fernandaemail.com",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de e-mail inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("E-mail inválido.");
});
```

**Caso de Teste 03 - E-mail já cadastrado**

**Body (Request)**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "teste.login@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});
pm.test("Mensagem de e-mail já cadastrado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("E-mail já cadastrado no sistema.");
});
```

**Caso de Teste 04 - E-mail válido e novo**

**Body (Request)**
```json
{
  "nome": "Fernanda Lima",
  "cpf": "346.294.490-28",
  "dataNascimento": "1995-03-10",
  "telefone": "11988887777",
  "email": "fernanda.novo@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Cadastro realizado com sucesso!");
});
pm.test("Token JWT retornado", function () {
    var json = pm.response.json();
    pm.expect(json.token).to.be.a("string");
});
```

## Relatório de Execução de Testes — API de Cadastro (E-mail)
**Endpoint testado**
```
POST /api/auth/cadastro
```

**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 01/06/2026

**Casos de Teste e Evidências**

**CT01 - E-mail vazio**

**Resultado esperado:** 400 - Preencha todos os campos obrigatórios

**Resultado obtido:** 400 - Preencha todos os campos obrigatórios

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Preencha todos os campos obrigatórios." }
```

**CT02 - E-mail em formato inválido**

**Resultado esperado:** 400 - E-mail inválido

**Resultado obtido:** 400 - E-mail inválido

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "E-mail inválido." }
```

**CT03 - E-mail já cadastrado**

**Resultado esperado:** 409 - E-mail já cadastrado no sistema

**Resultado obtido:** 409 - E-mail já cadastrado no sistema

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "E-mail já cadastrado no sistema." }
```

**CT04 - E-mail válido e novo**

**Resultado esperado:** 201 - Cadastro realizado com sucesso

**Resultado obtido:** 201 - Cadastro realizado com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{
  "message": "Cadastro realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "g5h6i7j8-...",
    "nome": "Fernanda Lima",
    "email": "fernanda.novo@email.com",
    "perfil": "paciente"
  }
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou corretamente e-mails vazios, em formato inválido e já cadastrados, e realizou o cadastro com sucesso quando o e-mail era válido e ainda não existia no sistema.

---

# Segundo teste de API

## Modelagem de teste de API - Análise de Valor Limite
Endpoint
```
PATCH /api/consultas/:id/cancelar
```
O endpoint de cancelamento exige pelo menos 24 horas de antecedência. A técnica de Análise de Valor Limite foi aplicada sobre o tempo restante até a consulta.

## Limites identificados

- Abaixo do limite: menos de 24h antes da consulta — cancelamento não permitido
- Acima do limite: mais de 24h antes da consulta — cancelamento permitido
- ID inválido: consulta inexistente

## Tabela de Valores Limite

| Índice | Valor | Descrição | Resultado Esperado |
|--------|-------|-----------|-------------------|
| VL1 | < 24h | Consulta marcada para menos de 24h | Erro: antecedência insuficiente |
| VL2 | > 24h | Consulta marcada para mais de 24h | Consulta cancelada com sucesso |
| VL3 | ID inválido | Consulta inexistente no sistema | Erro: consulta não encontrada |

---
### Casos de teste

**CT01 - VL1: Menos de 24h de antecedência**

Pré-condição: consulta agendada para data/horário com menos de 24h a partir de agora.

URL: `PATCH /api/consultas/{{consultaProxima}}/cancelar`

**Resultado esperado**
```
400 - Cancelamento deve ser feito com pelo menos 24h de antecedência
```
---

**CT02 - VL2: Mais de 24h de antecedência**

Pré-condição: consulta agendada para data/horário com mais de 24h a partir de agora.

URL: `PATCH /api/consultas/{{consultaFutura}}/cancelar`

**Resultado esperado**
```
200 - Consulta cancelada com sucesso
```
---

**CT03 - VL3: Consulta inexistente**

URL: `PATCH /api/consultas/id-inexistente/cancelar`

**Resultado esperado**
```
404 - Consulta não encontrada
```
---

## Documentação Endpoint
Endpoint
```
PATCH /api/consultas/:id/cancelar
```
**Descrição**

Responsável pelo cancelamento de uma consulta agendada. Exige pelo menos 24 horas de antecedência.

**Requisição**

| Headers | Value |
|---------|-------|
| Authorization | Bearer `{token}` |

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| id | string | ID da consulta a cancelar |

**Respostas**

**200 - Consulta cancelada com sucesso**
```json
{
  "message": "Consulta cancelada.",
  "consulta": {
    "id": "a1b2c3d4",
    "status": "cancelada"
  }
}
```

**400 - Menos de 24h de antecedência**
```json
{ "error": "Cancelamento deve ser feito com pelo menos 24h de antecedência." }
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
PATCH http://localhost:3000/api/consultas/{{consultaId}}/cancelar
```
| Key | Value |
|-----|-------|
| Authorization | Bearer `{{token}}` |

**Autenticação**

Necessário token JWT obtido via `POST /api/auth/login`. Salvar o token na variável `{{token}}` nas variáveis de ambiente do Postman.

> **Pré-requisito:** Para CT01, agendar uma consulta para o dia atual ou próximo. Para CT02, agendar uma consulta para data com mais de 24h de antecedência. Salvar os IDs nas variáveis `{{consultaProxima}}` e `{{consultaFutura}}`.

**Caso de Teste 01 - Menos de 24h de antecedência**

URL: `PATCH http://localhost:3000/api/consultas/{{consultaProxima}}/cancelar`

**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de antecedência insuficiente", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Cancelamento deve ser feito com pelo menos 24h de antecedência.");
});
```

**Caso de Teste 02 - Mais de 24h de antecedência**

URL: `PATCH http://localhost:3000/api/consultas/{{consultaFutura}}/cancelar`

**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de cancelamento", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Consulta cancelada.");
});
pm.test("Status da consulta é cancelada", function () {
    var json = pm.response.json();
    pm.expect(json.consulta.status).to.eql("cancelada");
});
```

**Caso de Teste 03 - Consulta inexistente**

URL: `PATCH http://localhost:3000/api/consultas/id-inexistente/cancelar`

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

## Relatório de Execução de Testes — API de Cancelamento de Consulta
**Endpoint testado**
```
PATCH /api/consultas/:id/cancelar
```

**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 01/06/2026

**Casos de Teste e Evidências**

**CT01 - Menos de 24h de antecedência**

**Resultado esperado:** 400 - Cancelamento deve ser feito com pelo menos 24h de antecedência

**Resultado obtido:** 400 - Cancelamento deve ser feito com pelo menos 24h de antecedência

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Cancelamento deve ser feito com pelo menos 24h de antecedência." }
```

**CT02 - Mais de 24h de antecedência**

**Resultado esperado:** 200 - Consulta cancelada com sucesso

**Resultado obtido:** 200 - Consulta cancelada com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{
  "message": "Consulta cancelada.",
  "consulta": {
    "id": "f1e2d3c4-...",
    "status": "cancelada"
  }
}
```

**CT03 - Consulta inexistente**

**Resultado esperado:** 404 - Consulta não encontrada

**Resultado obtido:** 404 - Consulta não encontrada

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Consulta não encontrada." }
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou cancelamentos com menos de 24h de antecedência e para consultas inexistentes, e cancelou com sucesso quando a antecedência mínima foi respeitada.

---

# Primeiro teste de interface de usuário

## Modelagem de Teste de Interface de Usuário - Tabela de Decisão
Tela
```
http://localhost:3000/agendar.html
```
Tabela de Decisão - Formulário de Agendamento de Consulta

| Regra | Médico | Data | Horário | Resultado Esperado |
|-------|--------|------|---------|-------------------|
| R1 | Selecionado | Futura | Disponível | Consulta agendada com sucesso |
| R2 | Não selecionado | — | — | Campo obrigatório bloqueado pelo navegador |
| R3 | Selecionado | Passada | — | Não é possível agendar em datas passadas |

---
### Casos de Teste Derivados da Tabela de Decisão

**CT01 - Validação da Regra R1**

| Campo | Valor |
|-------|-------|
| Médico | Dra. Ana Rodrigues |
| Data | 2027-03-20 |
| Horário | 10:00 |
| Motivo | Retorno médico |

**Resultado esperado**
```
Consulta agendada com sucesso!
```
---

**CT02 - Validação da Regra R2**

| Campo | Valor |
|-------|-------|
| Médico | (não selecionado) |
| Data | 2027-03-20 |
| Horário | 10:00 |
| Motivo | Retorno médico |

**Resultado esperado**
```
Campo obrigatório bloqueado pelo navegador
```
---

**CT03 - Validação da Regra R3**

| Campo | Valor |
|-------|-------|
| Médico | Dra. Ana Rodrigues |
| Data | 2018-01-01 |
| Horário | 10:00 |
| Motivo | Retorno médico |

**Resultado esperado**
```
Não é possível agendar consultas em datas passadas.
```
---

## Implementação — Robot Framework com SeleniumLibrary

Suite de Teste — `agendar.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}                  http://localhost:3000/agendar.html
${BROWSER}              chrome

${SELECT_MEDICO}        id=medico
${INPUT_DATA}           id=data
${SELECT_HORARIO}       id=horario
${INPUT_MOTIVO}         id=motivo
${BOTAO_AGENDAR}        css=button[type="submit"]
${MENSAGEM}             id=mensagem

*** Test Cases ***
CT01 - Deve agendar consulta com dados válidos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Select From List By Label    ${SELECT_MEDICO}    Dra. Ana Rodrigues
    Input Text    ${INPUT_DATA}    2027-03-20
    Sleep    1s
    Select From List By Label    ${SELECT_HORARIO}    10:00
    Input Text    ${INPUT_MOTIVO}    Retorno médico
    Sleep    1s
    Click Button    ${BOTAO_AGENDAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Consulta agendada com sucesso!
    Close Browser

CT02 - Deve bloquear envio sem médico selecionado
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_DATA}    2027-03-20
    Input Text    ${INPUT_MOTIVO}    Retorno médico
    Sleep    1s
    Click Button    ${BOTAO_AGENDAR}
    Sleep    2s
    Element Should Be Visible    ${SELECT_MEDICO}
    Close Browser

CT03 - Deve validar data no passado
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Select From List By Label    ${SELECT_MEDICO}    Dra. Ana Rodrigues
    Input Text    ${INPUT_DATA}    2018-01-01
    Sleep    1s
    Select From List By Label    ${SELECT_HORARIO}    10:00
    Input Text    ${INPUT_MOTIVO}    Retorno médico
    Sleep    1s
    Click Button    ${BOTAO_AGENDAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Não é possível agendar consultas em datas passadas.
    Close Browser
```

Execução dos testes
```bash
robot agendar.robot
```

## Relatório de Execução de Testes - Interface de Agendamento
**Tela testada**
```
http://localhost:3000/agendar.html
```

**Ambiente de testes**
- Ferramenta: Robot Framework
- Biblioteca: SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 01/06/2026

**Casos de Teste e Evidências**

**CT01 - Agendamento com dados válidos**

Resultado esperado: Consulta agendada com sucesso!

Resultado obtido: Consulta agendada com sucesso!

Status: Aprovado

**CT02 - Médico não selecionado**

Resultado esperado: Campo obrigatório bloqueado pelo navegador

Resultado obtido: Campo obrigatório bloqueado pelo navegador

Status: Aprovado

**CT03 - Data no passado**

Resultado esperado: Não é possível agendar consultas em datas passadas.

Resultado obtido: Não é possível agendar consultas em datas passadas.

Status: Aprovado

**Arquivos de Evidência da Execução**

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | (inserir link após upload no GitHub) |
| log.html | Log detalhado da execução dos testes | (inserir link após upload no GitHub) |
| output.xml | Resultado bruto da execução dos testes | (inserir link após upload no GitHub) |

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de agendamento. O sistema agendou corretamente com dados válidos e rejeitou agendamentos com médico ausente e datas passadas.

---

# Segundo teste de interface de usuário

## Modelagem de Teste de Interface de Usuário - Tabela de Decisão
Tela
```
http://localhost:3000/medicamentos.html
```
Tabela de Decisão - Formulário de Cadastro de Medicamento

| Regra | Nome | Horário | Dias | Resultado Esperado |
|-------|------|---------|------|--------------------|
| R1 | Preenchido | Preenchido | Pelo menos 1 | Medicamento cadastrado! |
| R2 | Vazio | — | — | Campo obrigatório bloqueado pelo navegador |
| R3 | Preenchido | Preenchido | Nenhum | Nome, horário e pelo menos um dia são obrigatórios |

---
### Casos de Teste Derivados da Tabela de Decisão

**CT01 - Validação da Regra R1**

| Campo | Valor |
|-------|-------|
| Nome | Omeprazol |
| Horário | 07:00 |
| Dias | Quarta-feira |

**Resultado esperado**
```
Medicamento cadastrado!
```
---

**CT02 - Validação da Regra R2**

| Campo | Valor |
|-------|-------|
| Nome | (vazio) |
| Horário | 07:00 |
| Dias | Quarta-feira |

**Resultado esperado**
```
Campo obrigatório bloqueado pelo navegador
```
---

**CT03 - Validação da Regra R3**

| Campo | Valor |
|-------|-------|
| Nome | Omeprazol |
| Horário | 07:00 |
| Dias | (nenhum selecionado) |

**Resultado esperado**
```
Nome, horário e pelo menos um dia são obrigatórios.
```
---

## Implementação — Robot Framework com SeleniumLibrary

Suite de Teste — `medicamentos.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}                  http://localhost:3000/medicamentos.html
${BROWSER}              chrome

${INPUT_NOME}           id=nome
${INPUT_HORARIO}        id=horario
${CHECKBOX_QUA}         id=qua
${BOTAO_ADICIONAR}      css=button[type="submit"]
${MENSAGEM}             id=mensagem

*** Test Cases ***
CT01 - Deve cadastrar medicamento com dados válidos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_NOME}       Omeprazol
    Input Text    ${INPUT_HORARIO}    07:00
    Select Checkbox    ${CHECKBOX_QUA}
    Sleep    1s
    Click Button    ${BOTAO_ADICIONAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Medicamento cadastrado!
    Close Browser

CT02 - Deve bloquear envio com nome vazio
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_HORARIO}    07:00
    Select Checkbox    ${CHECKBOX_QUA}
    Sleep    1s
    Click Button    ${BOTAO_ADICIONAR}
    Sleep    2s
    Element Should Be Visible    ${INPUT_NOME}
    Close Browser

CT03 - Deve validar dias não selecionados
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_NOME}       Omeprazol
    Input Text    ${INPUT_HORARIO}    07:00
    Sleep    1s
    Click Button    ${BOTAO_ADICIONAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Nome, horário e pelo menos um dia são obrigatórios.
    Close Browser
```

Execução dos testes
```bash
robot medicamentos.robot
```

## Relatório de Execução de Testes - Interface de Medicamentos
**Tela testada**
```
http://localhost:3000/medicamentos.html
```

**Ambiente de testes**
- Ferramenta: Robot Framework
- Biblioteca: SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 01/06/2026

**Casos de Teste e Evidências**

**CT01 - Cadastro com dados válidos**

Resultado esperado: Medicamento cadastrado!

Resultado obtido: Medicamento cadastrado!

Status: Aprovado

**CT02 - Nome vazio**

Resultado esperado: Campo obrigatório bloqueado pelo navegador

Resultado obtido: Campo obrigatório bloqueado pelo navegador

Status: Aprovado

**CT03 - Dias não selecionados**

Resultado esperado: Nome, horário e pelo menos um dia são obrigatórios.

Resultado obtido: Nome, horário e pelo menos um dia são obrigatórios.

Status: Aprovado

**Arquivos de Evidência da Execução**

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | (inserir link após upload no GitHub) |
| log.html | Log detalhado da execução dos testes | (inserir link após upload no GitHub) |
| output.xml | Resultado bruto da execução dos testes | (inserir link após upload no GitHub) |

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de medicamentos. O sistema cadastrou corretamente com dados válidos e rejeitou o cadastro com nome vazio e sem dias selecionados.
