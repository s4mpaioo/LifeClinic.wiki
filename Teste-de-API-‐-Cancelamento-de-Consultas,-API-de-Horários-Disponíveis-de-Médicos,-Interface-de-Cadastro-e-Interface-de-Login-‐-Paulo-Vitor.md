# Testes de API - LifeClinic

# API 1 - Cancelamento de Consultas

## Técnica Utilizada

**Particionamento de Equivalência**

## Endpoint

```
PATCH /api/consultas/:id/cancelar
```

## Descrição

Responsável pelo cancelamento de consultas agendadas pelo paciente.

---

# Modelagem de Testes

| Índice | Partição              | Descrição                                 | Resultado Esperado               |
| ------ | --------------------- | ----------------------------------------- | -------------------------------- |
| P1     | Consulta inexistente  | ID não cadastrado no sistema              | 404 - Consulta não encontrada    |
| P2     | Consulta válida       | Consulta existente apta para cancelamento | 200 - Consulta cancelada         |
| P3     | Consulta já cancelada | Consulta previamente cancelada            | 400 - Consulta já está cancelada |

## Casos de Teste

### CT01 - Partição P1: Consulta inexistente

```
PATCH /api/consultas/ID_INEXISTENTE/cancelar
```

**Resultado esperado**

```
{
  "error": "Consulta não encontrada."
}
```

### CT02 - Partição P2: Consulta válida

```
PATCH /api/consultas/663e7972-f2ec-4d28-b498-ae8a8861c5b0/cancelar
```

**Resultado esperado**

```
{
  "message": "Consulta cancelada."
}
```

### CT03 - Partição P3: Consulta já cancelada

```
PATCH /api/consultas/663e7972-f2ec-4d28-b498-ae8a8861c5b0/cancelar
```

**Resultado esperado**

```
{
  "error": "Consulta já está cancelada."
}
```

---

# Documentação da API - Cancelamento de Consultas

## Endpoint

```
PATCH /api/consultas/:id/cancelar
```

## Descrição

Responsável pelo cancelamento de consultas realizadas pelo paciente.

## Requisição

### Headers

| Key           | Value            |
| ------------- | ---------------- |
| Content-Type  | application/json |
| Authorization | Bearer {token}   |

## Respostas

### 200 - Consulta cancelada

```
{
  "message": "Consulta cancelada."
}
```

### 400 - Consulta já cancelada

```
{
  "error": "Consulta já está cancelada."
}
```

### 404 - Consulta não encontrada

```
{
  "error": "Consulta não encontrada."
}
```

---

# Implementação no Postman

```
PATCH http://localhost:3000/api/consultas/{{consultaId}}/cancelar
```

### Headers

| Key           | Value            |
| ------------- | ---------------- |
| Content-Type  | application/json |
| Authorization | Bearer {{token}} |

### Autenticação

Necessário token JWT obtido via:

```
POST /api/auth/login
```

---

## Caso de Teste 01 - Consulta inexistente

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```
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

```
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

```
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

```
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

```
{
  "error": "Consulta não encontrada."
}
```

### CT02 - Consulta válida

**Resultado esperado:** 200 - Consulta cancelada

**Resultado obtido:** 200 - Consulta cancelada

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```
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

```
{
  "error": "Consulta já está cancelada."
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema cancelou corretamente consultas válidas, impediu o cancelamento de consultas inexistentes e bloqueou novas tentativas de cancelamento para consultas previamente canceladas.

---

# API 2 - Horários Disponíveis de Médicos

## Técnica Utilizada

**Particionamento de Equivalência**

## Endpoint

```
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

## Descrição

Retorna os horários disponíveis e ocupados de um médico em uma data específica.

---

# Modelagem de Testes

| Índice | Partição           | Descrição                      | Resultado Esperado                 |
| ------ | ------------------ | ------------------------------ | ---------------------------------- |
| P1     | Data ausente       | Requisição sem parâmetro data  | 400 - Parâmetro data é obrigatório |
| P2     | Médico inexistente | ID de médico inválido          | 404 - Médico não encontrado        |
| P3     | Médico válido      | Médico existente e data válida | 200 - Lista de horários retornada  |

## Casos de Teste

### CT01 - Partição P1: Data ausente

```
GET /api/medicos/435f261d-373b-4ce9-b068-3b6c721c63d6/horarios-disponiveis
```

**Resultado esperado**

```
{
  "error": "Parâmetro data é obrigatório."
}
```

### CT02 - Partição P2: Médico inexistente

```
GET /api/medicos/ID_INEXISTENTE/horarios-disponiveis?data=2026-06-20
```

**Resultado esperado**

```
{
  "error": "Médico não encontrado."
}
```

### CT03 - Partição P3: Médico válido

```
GET /api/medicos/435f261d-373b-4ce9-b068-3b6c721c63d6/horarios-disponiveis?data=2026-06-20
```

**Resultado esperado**

```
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

```
GET /api/medicos/:id/horarios-disponiveis?data=YYYY-MM-DD
```

## Descrição

Retorna os horários disponíveis e ocupados de um médico para uma data específica.

## Requisição

### Headers

| Key           | Value          |
| ------------- | -------------- |
| Authorization | Bearer {token} |

## Respostas

### 200 - Horários retornados com sucesso

```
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

```
{
  "error": "Parâmetro data é obrigatório."
}
```

### 404 - Médico não encontrado

```
{
  "error": "Médico não encontrado."
}
```

---

# Implementação no Postman

```
GET http://localhost:3000/api/medicos/{{medicoId}}/horarios-disponiveis?data={{data}}
```

### Headers

| Key           | Value            |
| ------------- | ---------------- |
| Authorization | Bearer {{token}} |

### Autenticação

Necessário token JWT obtido via:

```
POST /api/auth/login
```

---

## Caso de Teste 01 - Data ausente

### Body (Request)

Não possui body.

### Testes (Postman - Tests)

```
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

```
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

```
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

```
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

```
{
  "error": "Parâmetro data é obrigatório."
}
```

### CT02 - Médico inexistente

**Resultado esperado:** 404 - Médico não encontrado

**Resultado obtido:** 404 - Médico não encontrado

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```
{
  "error": "Médico não encontrado."
}
```

### CT03 - Médico válido

**Resultado esperado:** 200 - Lista de horários retornada

**Resultado obtido:** 200 - Lista de horários retornada

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```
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
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes demonstraram que o endpoint valida corretamente a presença do parâmetro obrigatório, identifica médicos inexistentes e retorna corretamente os horários disponíveis e ocupados para médicos válidos.

---

# Testes de Interface - LifeClinic

# Interface 1 - Tela de Cadastro

## Técnica Utilizada

**Particionamento de Equivalência**

## Tela

```
http://localhost:3000/cadastro.html
```

## Descrição

Responsável pelo cadastro de novos pacientes na plataforma.

---

# Modelagem de Testes

| Índice | Partição          | Descrição                                      | Resultado Esperado                                    |
| ------ | ----------------- | ---------------------------------------------- | ----------------------------------------------------- |
| P1     | Campos vazios     | Submeter formulário sem preencher nenhum campo | Formulário bloqueado, permanece na tela de cadastro   |
| P2     | CPF inválido      | Preencher CPF com formato incorreto            | Erro de validação, permanece na tela de cadastro      |
| P3     | Dados válidos     | Preencher todos os campos corretamente         | Redirecionamento para tela de login (index.html)      |

## Casos de Teste

### CT01 - Partição P1: Campos vazios

```
Acessar http://localhost:3000/cadastro.html
Clicar no botão Cadastrar sem preencher nenhum campo
```

**Resultado esperado**

```
Formulário não submetido. Permanece na URL cadastro.html.
```

### CT02 - Partição P2: CPF inválido

```
Preencher nome: Teste Usuario
Preencher CPF: 111.111.111-11
Preencher data de nascimento: 2000-01-01
Preencher telefone: 11999999999
Preencher e-mail: teste.interface@email.com
Preencher senha: Teste123!
Marcar checkbox de termos
Clicar no botão Cadastrar
```

**Resultado esperado**

```
Erro de validação exibido. Permanece na URL cadastro.html.
```

### CT03 - Partição P3: Dados válidos

```
Preencher nome: Teste Usuario
Preencher CPF: 529.982.247-25
Preencher data de nascimento: 2000-01-01
Preencher telefone: 11999999999
Preencher e-mail: teste.interface@email.com
Preencher senha: Teste123!
Marcar checkbox de termos
Clicar no botão Cadastrar
```

**Resultado esperado**

```
Cadastro realizado com sucesso. Redirecionamento para index.html.
```

---

# Implementação — Robot Framework com SeleniumLibrary

## Arquivo: cadastro.robot

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL_CADASTRO}      http://localhost:3000/cadastro.html
${BROWSER}           chrome
${INPUT_NOME}        id=nome
${INPUT_CPF}         id=cpf
${INPUT_NASC}        id=dataNascimento
${INPUT_TEL}         id=telefone
${INPUT_EMAIL}       id=emailCad
${INPUT_SENHA}       id=senha
${INPUT_TERMS}       id=terms
${BOTAO_CADASTRAR}   css=#formCadastro button[type="submit"]

*** Test Cases ***
CT01 - Deve bloquear cadastro com campos vazios
    [Documentation]    Partição P1: Submeter formulário vazio — deve permanecer na tela de cadastro
    Open Browser    ${URL_CADASTRO}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    2s
    ${url_atual}=    Get Location
    Should Contain    ${url_atual}    cadastro
    [Teardown]    Close Browser

CT02 - Deve exibir erro com CPF inválido
    [Documentation]    Partição P2: CPF com formato inválido — deve permanecer na tela de cadastro
    Open Browser    ${URL_CADASTRO}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_NOME}        Teste Usuario
    Input Text    ${INPUT_CPF}         111.111.111-11
    Input Text    ${INPUT_NASC}        2000-01-01
    Input Text    ${INPUT_TEL}         11999999999
    Input Text    ${INPUT_EMAIL}       teste.interface@email.com
    Input Text    ${INPUT_SENHA}       Teste123!
    Click Element    ${INPUT_TERMS}
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    2s
    ${url_atual}=    Get Location
    Should Contain    ${url_atual}    cadastro
    [Teardown]    Close Browser

CT03 - Deve cadastrar com dados validos e redirecionar
    [Documentation]    Partição P3: Todos os campos válidos — redirecionamento para index.html
    Open Browser    ${URL_CADASTRO}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_NOME}        Teste Usuario
    Input Text    ${INPUT_CPF}         529.982.247-25
    Input Text    ${INPUT_NASC}        2000-01-01
    Input Text    ${INPUT_TEL}         11999999999
    Input Text    ${INPUT_EMAIL}       teste.interface@email.com
    Input Text    ${INPUT_SENHA}       Teste123!
    Click Element    ${INPUT_TERMS}
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    3s
    Wait Until Location Contains    index.html    timeout=10s
    [Teardown]    Close Browser
```

## Execução dos testes

```
robot cadastro.robot
```

---

# Relatório de Execução de Testes — Interface de Cadastro

## Tela testada

```
http://localhost:3000/cadastro.html
```

## Ambiente de testes

- Ferramenta: Robot Framework
- Biblioteca: SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Localhost
- Base URL: http://localhost:3000
- Data de execução: 07/06/2026

## Casos de Teste e Evidências

### CT01 - Campos vazios

**Resultado esperado:** Formulário bloqueado, permanece na tela de cadastro

**Resultado obtido:** Formulário bloqueado, permaneceu em cadastro.html

**Status:** Aprovado

**Evidência (log.html - Robot Framework)**

```
PASS — CT01 - Deve bloquear cadastro com campos vazios
```

### CT02 - CPF inválido

**Resultado esperado:** Erro de validação exibido, permanece na tela de cadastro

**Resultado obtido:** Permaneceu em cadastro.html com erro de validação exibido

**Status:** Aprovado

**Evidência (log.html - Robot Framework)**

```
PASS — CT02 - Deve exibir erro com CPF inválido
```

### CT03 - Dados válidos

**Resultado esperado:** Redirecionamento para index.html após cadastro

**Resultado obtido:** Redirecionado para index.html com sucesso

**Status:** Aprovado

**Evidência (log.html - Robot Framework)**

```
PASS — CT03 - Deve cadastrar com dados validos e redirecionar
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro. O sistema bloqueou corretamente tentativas com campos vazios e CPF inválido, e realizou o cadastro com sucesso redirecionando para a tela de login quando os dados foram fornecidos corretamente.

---

# Interface 2 - Tela de Login

## Técnica Utilizada

**Tabela de Decisão**

## Tela

```
http://localhost:3000/index.html
```

## Descrição

Responsável pela autenticação do paciente na plataforma.

---

# Modelagem de Testes

| Condição / Regra              | CT01 | CT02 | CT03 |
| ----------------------------- | ---- | ---- | ---- |
| R1 - E-mail preenchido        | N    | S    | S    |
| R2 - Senha preenchida         | —    | N    | S    |
| R3 - Credenciais corretas     | —    | —    | S    |
| **Resultado esperado**        | **Formulário bloqueado** | **Formulário bloqueado** | **Redirecionamento para dashboard** |

## Casos de Teste

### CT01 - Regra R1: Sem e-mail e sem senha

```
Acessar http://localhost:3000/index.html
Clicar no botão Entrar sem preencher nenhum campo
```

**Resultado esperado**

```
Formulário não submetido. Permanece na URL index.html.
```

### CT02 - Regra R2: Com e-mail, sem senha

```
Preencher e-mail: teste.api@email.com
Deixar o campo senha vazio
Clicar no botão Entrar
```

**Resultado esperado**

```
Formulário não submetido. Permanece na URL index.html.
```

### CT03 - Regra R3: Credenciais válidas

```
Preencher e-mail: teste.api@email.com
Preencher senha: Teste123!
Clicar no botão Entrar
```

**Resultado esperado**

```
Login realizado com sucesso. Redirecionamento para dashboard.html.
```

---

# Implementação — Robot Framework com SeleniumLibrary

## Arquivo: login.robot

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL_LOGIN}         http://localhost:3000/index.html
${BROWSER}           chrome
${INPUT_EMAIL}       id=email
${INPUT_SENHA}       id=password
${BOTAO_LOGIN}       css=button[type="submit"]

*** Test Cases ***
CT01 - Deve bloquear login com campos vazios
    [Documentation]    Regra R1: Submeter formulário vazio — deve permanecer na tela de login
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Click Button    ${BOTAO_LOGIN}
    Sleep    2s
    ${url_atual}=    Get Location
    Should Contain    ${url_atual}    index.html
    [Teardown]    Close Browser

CT02 - Deve bloquear login com senha vazia
    [Documentation]    Regra R2: E-mail preenchido mas senha vazia — deve permanecer na tela de login
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text    ${INPUT_EMAIL}    teste.api@email.com
    Click Button    ${BOTAO_LOGIN}
    Sleep    2s
    ${url_atual}=    Get Location
    Should Contain    ${url_atual}    index.html
    [Teardown]    Close Browser

CT03 - Deve realizar login com credenciais validas
    [Documentation]    Regra R3: Credenciais corretas — redirecionamento para dashboard
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_EMAIL}    teste.api@email.com
    Input Password    ${INPUT_SENHA}    Teste123!
    Click Button      ${BOTAO_LOGIN}
    Sleep    3s
    Wait Until Location Contains    dashboard    timeout=10s
    [Teardown]    Close Browser
```

## Execução dos testes

```
robot login.robot
```

---

# Relatório de Execução de Testes — Interface de Login

## Tela testada

```
http://localhost:3000/index.html
```

## Ambiente de testes

- Ferramenta: Robot Framework
- Biblioteca: SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Localhost
- Base URL: http://localhost:3000
- Data de execução: 07/06/2026

## Casos de Teste e Evidências

### CT01 - Sem e-mail e sem senha

**Resultado esperado:** Formulário bloqueado, permanece na tela de login

**Resultado obtido:** Formulário bloqueado, permaneceu em index.html

**Status:** Aprovado

**Evidência (log.html - Robot Framework)**

```
PASS — CT01 - Deve bloquear login com campos vazios
```

### CT02 - Com e-mail, sem senha

**Resultado esperado:** Formulário bloqueado, permanece na tela de login

**Resultado obtido:** Formulário bloqueado, permaneceu em index.html

**Status:** Aprovado

**Evidência (log.html - Robot Framework)**

```
PASS — CT02 - Deve bloquear login com senha vazia
```

### CT03 - Credenciais válidas

**Resultado esperado:** Redirecionamento para dashboard.html após login

**Resultado obtido:** Não redirecionou para dashboard.html no tempo esperado — o sistema não reconheceu as credenciais fornecidas dentro do prazo de 10 segundos

**Status:** Reprovado

**Evidência (log.html - Robot Framework)**

```
FAIL — CT03 - Deve realizar login com credenciais validas
Location did not contain 'dashboard' in 10 seconds.
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 2         | 1          |

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram resultado parcial para a tela de login. Os casos CT01 e CT02 foram aprovados, confirmando que o sistema bloqueia corretamente o envio do formulário quando os campos obrigatórios estão vazios. O CT03 foi reprovado: ao submeter credenciais válidas, o sistema não redirecionou para a URL contendo "dashboard" dentro do tempo esperado de 10 segundos, indicando que o usuário utilizado no teste não estava cadastrado no momento da execução ou que o tempo de resposta excedeu o limite configurado.
