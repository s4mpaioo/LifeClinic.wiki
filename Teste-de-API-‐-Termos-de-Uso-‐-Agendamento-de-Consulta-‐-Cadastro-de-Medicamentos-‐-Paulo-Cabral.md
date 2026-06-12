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
| `report.html` | Resumo executivo da execução dos testes | report.html |
| `log.html` | Log detalhado da execução dos testes | log.html |
| `output.xml` | Resultado bruto da execução dos testes | output.xml |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado das telas de Dashboard e Consultas, sem divergências entre os resultados esperados e os resultados obtidos.