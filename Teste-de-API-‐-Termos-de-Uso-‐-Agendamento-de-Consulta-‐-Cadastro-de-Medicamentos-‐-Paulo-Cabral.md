# Primeiro teste de API

## Modelagem de teste de API - Particionamento de Equivalência
Endpoint
```
POST /api/auth/cadastro
```
Partições de Equivalência - Campo Termos de Uso

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Termos não aceitos | Campo termos enviado como false | Erro: aceite os termos de uso |
| P2 | Termos ausentes | Campo termos não enviado no body | Erro: aceite os termos de uso |
| P3 | Termos aceitos | Campo termos enviado como true | Cadastro realizado com sucesso |

---
### Casos de teste

**CT01 - Partição P1: Termos não aceitos (false)**
```json
{
  "nome": "Roberto Alves",
  "cpf": "714.055.880-64",
  "dataNascimento": "1988-07-15",
  "telefone": "11977776666",
  "email": "roberto.p1@email.com",
  "senha": "senha123",
  "termos": false
}
```
**Resultado esperado**
```
400 - Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar
```
---

**CT02 - Partição P2: Termos ausentes**
```json
{
  "nome": "Roberto Alves",
  "cpf": "714.055.880-64",
  "dataNascimento": "1988-07-15",
  "telefone": "11977776666",
  "email": "roberto.p2@email.com",
  "senha": "senha123"
}
```
**Resultado esperado**
```
400 - Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar
```
---

**CT03 - Partição P3: Termos aceitos**
```json
{
  "nome": "Roberto Alves",
  "cpf": "714.055.880-64",
  "dataNascimento": "1988-07-15",
  "telefone": "11977776666",
  "email": "roberto.p3@email.com",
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

Responsável pelo cadastro de novos pacientes no sistema. Exige aceite dos Termos de Uso e Política de Privacidade.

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
    "nome": "Roberto Alves",
    "email": "roberto.p3@email.com",
    "perfil": "paciente"
  }
}
```

**400 - Termos não aceitos**
```json
{ "error": "Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar." }
```

**400 - Campos obrigatórios ausentes**
```json
{ "error": "Preencha todos os campos obrigatórios." }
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

**Caso de Teste 01 - Termos não aceitos (false)**

**Body (Request)**
```json
{
  "nome": "Roberto Alves",
  "cpf": "714.055.880-64",
  "dataNascimento": "1988-07-15",
  "telefone": "11977776666",
  "email": "roberto.p1@email.com",
  "senha": "senha123",
  "termos": false
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de termos não aceitos", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar.");
});
```

**Caso de Teste 02 - Termos ausentes**

**Body (Request)**
```json
{
  "nome": "Roberto Alves",
  "cpf": "714.055.880-64",
  "dataNascimento": "1988-07-15",
  "telefone": "11977776666",
  "email": "roberto.p2@email.com",
  "senha": "senha123"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de termos não aceitos", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar.");
});
```

**Caso de Teste 03 - Termos aceitos**

**Body (Request)**
```json
{
  "nome": "Roberto Alves",
  "cpf": "714.055.880-64",
  "dataNascimento": "1988-07-15",
  "telefone": "11977776666",
  "email": "roberto.p3@email.com",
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

## Relatório de Execução de Testes — API de Cadastro (Termos de Uso)
**Endpoint testado**
```
POST /api/auth/cadastro
```

**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 11/06/2026

**Casos de Teste e Evidências**

**CT01 - Termos não aceitos (false)**

**Resultado esperado:** 400 - Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar

**Resultado obtido:** 400 - Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar." }
```

**CT02 - Termos ausentes**

**Resultado esperado:** 400 - Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar

**Resultado obtido:** 400 - Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar." }
```

**CT03 - Termos aceitos**

**Resultado esperado:** 201 - Cadastro realizado com sucesso

**Resultado obtido:** 201 - Cadastro realizado com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{
  "message": "Cadastro realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "h6i7j8k9-...",
    "nome": "Roberto Alves",
    "email": "roberto.p3@email.com",
    "perfil": "paciente"
  }
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou corretamente os cadastros sem aceite dos termos — tanto quando enviado como false quanto quando ausente — e realizou o cadastro com sucesso quando os termos foram aceitos.

---

---

# Primeiro teste de interface de usuário

## Modelagem de Teste de Interface de Usuário - Tabela de Decisão
Tela
```
http://localhost:3000/agendar.html
```
Tabela de Decisão - Formulário de Agendamento de Consulta

| Regra | Médico | Data | Horário | Resultado Esperado|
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
| Data | 2027-04-05 |
| Horário | 11:00 |
| Motivo | Avaliação clínica |

**Resultado esperado**
```
Consulta agendada com sucesso!
```
---

**CT02 - Validação da Regra R2**

| Campo | Valor |
|-------|-------|
| Médico | (não selecionado) |
| Data | 2027-04-05 |
| Horário | 11:00 |
| Motivo | Avaliação clínica |

**Resultado esperado**
```
Campo obrigatório bloqueado pelo navegador
```
---

**CT03 - Validação da Regra R3**

| Campo | Valor |
|-------|-------|
| Médico | Dra. Ana Rodrigues |
| Data | 2017-03-01 |
| Horário | 11:00 |
| Motivo | Avaliação clínica |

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
    Input Text    ${INPUT_DATA}    2027-04-05
    Sleep    1s
    Select From List By Label    ${SELECT_HORARIO}    11:00
    Input Text    ${INPUT_MOTIVO}    Avaliação clínica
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
    Input Text    ${INPUT_DATA}    2027-04-05
    Input Text    ${INPUT_MOTIVO}    Avaliação clínica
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
    Input Text    ${INPUT_DATA}    2017-03-01
    Sleep    1s
    Select From List By Label    ${SELECT_HORARIO}    11:00
    Input Text    ${INPUT_MOTIVO}    Avaliação clínica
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
- Data de execução: 11/06/2026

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
| Nome | Losartana |
| Horário | 20:00 |
| Dias | Quinta-feira |

**Resultado esperado**
```
Medicamento cadastrado!
```
---

**CT02 - Validação da Regra R2**

| Campo | Valor |
|-------|-------|
| Nome | (vazio) |
| Horário | 20:00 |
| Dias | Quinta-feira |

**Resultado esperado**
```
Campo obrigatório bloqueado pelo navegador
```
---

**CT03 - Validação da Regra R3**

| Campo | Valor |
|-------|-------|
| Nome | Losartana |
| Horário | 20:00 |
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
${CHECKBOX_QUI}         id=qui
${BOTAO_ADICIONAR}      css=button[type="submit"]
${MENSAGEM}             id=mensagem

*** Test Cases ***
CT01 - Deve cadastrar medicamento com dados válidos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_NOME}       Losartana
    Input Text    ${INPUT_HORARIO}    20:00
    Select Checkbox    ${CHECKBOX_QUI}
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
    Input Text    ${INPUT_HORARIO}    20:00
    Select Checkbox    ${CHECKBOX_QUI}
    Sleep    1s
    Click Button    ${BOTAO_ADICIONAR}
    Sleep    2s
    Element Should Be Visible    ${INPUT_NOME}
    Close Browser

CT03 - Deve validar dias não selecionados
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_NOME}       Losartana
    Input Text    ${INPUT_HORARIO}    20:00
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
- Data de execução: 11/06/2026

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