# Primeiro teste de API
 
## Modelagem de teste de API - Análise de Valor Limite
Endpoint
```
POST /api/auth/cadastro
```
Análise de Valor Limite - Campo Data de Nascimento
 
O campo dataNascimento exige que o usuário tenha 18 anos ou mais. A técnica de Análise de Valor Limite foi aplicada explorando os limites entre usuários menores e maiores de idade.
 
## Limites identificados
 
- Abaixo do limite: menos de 18 anos — inválido
- No limite: exatamente 18 anos — válido
- Acima do limite: mais de 18 anos — válido
## Tabela de Valores Limite
 
| Índice | Valor | Descrição | Resultado Esperado |
|--------|-------|-----------|-------------------|
| VL1 | Menos de 18 anos | Usuário menor de idade | Erro: é necessário ter 18 anos ou mais |
| VL2 | Exatamente 18 anos | Usuário no limite da maioridade | Cadastro realizado com sucesso |
| VL3 | Mais de 18 anos | Usuário maior de idade | Cadastro realizado com sucesso |
 
---
### Casos de teste
 
**CT01 - VL1: Menos de 18 anos**
```json
{
  "nome": "Lucas Souza",
  "cpf": "284.887.114-84",
  "dataNascimento": "2015-06-01",
  "telefone": "11999999999",
  "email": "lucas.menor@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
400 - É necessário ter 18 anos ou mais para se cadastrar
```
---
 
**CT02 - VL2: Exatamente 18 anos**
```json
{
  "nome": "Lucas Souza",
  "cpf": "856.983.649-07",
  "dataNascimento": "2008-06-02",
  "telefone": "11999999999",
  "email": "lucas.18anos@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
201 - Cadastro realizado com sucesso
```
---
 
**CT03 - VL3: Mais de 18 anos**
```json
{
  "nome": "Lucas Souza",
  "cpf": "559.034.257-04",
  "dataNascimento": "1990-01-01",
  "telefone": "11999999999",
  "email": "lucas.adulto@email.com",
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
 
Responsável pelo cadastro de novos pacientes no sistema. Exige maioridade (18 anos ou mais).
 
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
    "nome": "Lucas Souza",
    "email": "lucas.18anos@email.com",
    "perfil": "paciente"
  }
}
```
 
**400 - Menor de idade**
```json
{ "error": "É necessário ter 18 anos ou mais para se cadastrar." }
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
 
**Caso de Teste 01 - Menos de 18 anos**
 
**Body (Request)**
```json
{
  "nome": "Lucas Souza",
  "cpf": "284.887.114-84",
  "dataNascimento": "2015-06-01",
  "telefone": "11999999999",
  "email": "lucas.menor@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de menor de idade", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("É necessário ter 18 anos ou mais para se cadastrar.");
});
```
 
**Caso de Teste 02 - Exatamente 18 anos**
 
**Body (Request)**
```json
{
  "nome": "Lucas Souza",
  "cpf": "856.983.649-07",
  "dataNascimento": "2008-06-02",
  "telefone": "11999999999",
  "email": "lucas.18anos@email.com",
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
 
**Caso de Teste 03 - Mais de 18 anos**
 
**Body (Request)**
```json
{
  "nome": "Lucas Souza",
  "cpf": "559.034.257-04",
  "dataNascimento": "1990-01-01",
  "telefone": "11999999999",
  "email": "lucas.adulto@email.com",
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
 
## Relatório de Execução de Testes — API de Cadastro (Data de Nascimento)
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
 
**CT01 - Menos de 18 anos**
 
**Resultado esperado:** 400 - É necessário ter 18 anos ou mais para se cadastrar
 
**Resultado obtido:** 400 - É necessário ter 18 anos ou mais para se cadastrar
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
```json
{ "error": "É necessário ter 18 anos ou mais para se cadastrar." }
```
 
**CT02 - Exatamente 18 anos**
 
**Resultado esperado:** 201 - Cadastro realizado com sucesso
 
**Resultado obtido:** 201 - Cadastro realizado com sucesso
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
```json
{
  "message": "Cadastro realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "e3f4g5h6-...",
    "nome": "Lucas Souza",
    "email": "lucas.18anos@email.com",
    "perfil": "paciente"
  }
}
```
 
**CT03 - Mais de 18 anos**
 
**Resultado esperado:** 201 - Cadastro realizado com sucesso
 
**Resultado obtido:** 201 - Cadastro realizado com sucesso
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
```json
{
  "message": "Cadastro realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "f4g5h6i7-...",
    "nome": "Lucas Souza",
    "email": "lucas.adulto@email.com",
    "perfil": "paciente"
  }
}
```
 
## Resumo dos resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |
 
## Conclusão
 
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou corretamente o cadastro de menores de idade e aceitou usuários com exatamente 18 anos e com mais de 18 anos, confirmando que a validação de maioridade está funcionando conforme esperado.
 
---
 
# Segundo teste de API
 
## Modelagem de teste de API - Particionamento de Equivalência
Endpoint
```
PUT /api/consultas/:id/remarcar
```
Partições de Equivalência - Remarcação de Consulta
 
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Consulta inexistente | ID inválido ou não cadastrado | Erro: consulta não encontrada |
| P2 | Data no passado | Nova data anterior à data atual | Erro: não é possível remarcar para datas passadas |
| P3 | Horário ocupado | Novo horário já agendado para o médico | Erro: horário já ocupado |
| P4 | Remarcação válida | Nova data futura com horário disponível | Consulta remarcada com sucesso |
 
---
### Casos de teste
 
**CT01 - Partição P1: Consulta inexistente**
 
URL: `PUT /api/consultas/id-inexistente/remarcar`
 
```json
{
  "data": "2027-02-10",
  "horario": "09:00"
}
```
**Resultado esperado**
```
404 - Consulta não encontrada
```
---
 
**CT02 - Partição P2: Data no passado**
```json
{
  "data": "2020-01-01",
  "horario": "09:00"
}
```
**Resultado esperado**
```
400 - Não é possível remarcar para datas passadas
```
---
 
**CT03 - Partição P3: Horário ocupado**
```json
{
  "data": "2027-01-10",
  "horario": "08:00"
}
```
**Resultado esperado**
```
409 - Horário já ocupado. Escolha outro horário
```
---
 
**CT04 - Partição P4: Remarcação válida**
```json
{
  "data": "2027-03-15",
  "horario": "10:00"
}
```
**Resultado esperado**
```
200 - Consulta remarcada com sucesso
```
---
 
## Documentação Endpoint
Endpoint
```
PUT /api/consultas/:id/remarcar
```
**Descrição**
 
Responsável pela remarcação de uma consulta agendada para nova data e horário disponíveis.
 
**Requisição**
 
| Headers | Value |
|---------|-------|
| Content-Type | application/json |
| Authorization | Bearer `{token}` |
 
**Parâmetros de rota**
 
| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| id | string | ID da consulta a remarcar |
 
**Body**
```json
{
  "data": "YYYY-MM-DD",
  "horario": "HH:MM"
}
```
 
**Respostas**
 
**200 - Consulta remarcada com sucesso**
```json
{
  "message": "Consulta remarcada com sucesso!",
  "consulta": {
    "id": "a1b2c3d4",
    "data": "2027-03-15",
    "horario": "10:00",
    "status": "agendada"
  }
}
```
 
**400 - Data no passado**
```json
{ "error": "Não é possível remarcar para datas passadas." }
```
 
**404 - Consulta não encontrada**
```json
{ "error": "Consulta não encontrada." }
```
 
**409 - Horário ocupado**
```json
{ "error": "Horário já ocupado. Escolha outro horário." }
```
 
**401 - Token não fornecido**
```json
{ "error": "Token não fornecido." }
```
 
## Implementação no Postman
```
PUT http://localhost:3000/api/consultas/{{consultaId}}/remarcar
```
| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer `{{token}}` |
 
**Autenticação**
 
Necessário token JWT obtido via `POST /api/auth/login`. Salvar o token na variável `{{token}}` nas variáveis de ambiente do Postman.
 
> **Pré-requisito:** Agendar uma consulta via `POST /api/consultas` e salvar o ID retornado na variável `{{consultaId}}`.
 
**Caso de Teste 01 - Consulta inexistente**
 
URL: `PUT http://localhost:3000/api/consultas/id-inexistente/remarcar`
 
**Body (Request)**
```json
{
  "data": "2027-02-10",
  "horario": "09:00"
}
```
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
 
**Caso de Teste 02 - Data no passado**
 
**Body (Request)**
```json
{
  "data": "2020-01-01",
  "horario": "09:00"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de data passada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Não é possível remarcar para datas passadas.");
});
```
 
**Caso de Teste 03 - Horário ocupado**
 
**Body (Request)**
```json
{
  "data": "2027-01-10",
  "horario": "08:00"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});
pm.test("Mensagem de horário ocupado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Horário já ocupado. Escolha outro horário.");
});
```
 
**Caso de Teste 04 - Remarcação válida**
 
**Body (Request)**
```json
{
  "data": "2027-03-15",
  "horario": "10:00"
}
```
**Testes (Postman - Tests)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Consulta remarcada com sucesso!");
});
pm.test("Status da consulta é agendada", function () {
    var json = pm.response.json();
    pm.expect(json.consulta.status).to.eql("agendada");
});
```
 
## Relatório de Execução de Testes — API de Remarcação de Consulta
**Endpoint testado**
```
PUT /api/consultas/:id/remarcar
```
 
**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 11/06/2026
**Casos de Teste e Evidências**
 
**CT01 - Consulta inexistente**
 
**Resultado esperado:** 404 - Consulta não encontrada
 
**Resultado obtido:** 404 - Consulta não encontrada
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
```json
{ "error": "Consulta não encontrada." }
```
 
**CT02 - Data no passado**
 
**Resultado esperado:** 400 - Não é possível remarcar para datas passadas
 
**Resultado obtido:** 400 - Não é possível remarcar para datas passadas
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
```json
{ "error": "Não é possível remarcar para datas passadas." }
```
 
**CT03 - Horário ocupado**
 
**Resultado esperado:** 409 - Horário já ocupado
 
**Resultado obtido:** 409 - Horário já ocupado
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
```json
{ "error": "Horário já ocupado. Escolha outro horário." }
```
 
**CT04 - Remarcação válida**
 
**Resultado esperado:** 200 - Consulta remarcada com sucesso
 
**Resultado obtido:** 200 - Consulta remarcada com sucesso
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
```json
{
  "message": "Consulta remarcada com sucesso!",
  "consulta": {
    "id": "f1e2d3c4-...",
    "data": "2027-03-15",
    "horario": "10:00",
    "status": "agendada"
  }
}
```
 
## Resumo dos resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |
 
## Conclusão
 
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou remarcações para consultas inexistentes, datas passadas e horários ocupados, e remarcou com sucesso quando todos os dados eram válidos.
 
# Teste de interface 

## Interface

http://localhost:5501/frontend/dashboard.html
http://localhost:5501/frontend/consultas.html

## Tabela de Decisão

| Condição / Regra | CT05 | CT06 |
|---|---|---|
| R1 — Token válido no localStorage | Sim | Sim |
| R2 — Tela Dashboard acessada | Sim | Não |
| R3 — Tela Consultas acessada | Não | Sim |
| Resultado esperado | Dashboard carregado | Consultas carregada |

## Casos de Teste Derivados da Tabela de Decisão

*CT05 — Validação da Regra*

| Campo | Valor |
|---|---|
| lc_token | token_teste |
| lc_usuario | {"nome":"Pedro"} |
| Tela acessada | dashboard.html |

*Resultado esperado:*


Dashboard carregado exibindo: "Bem-vindo", "Agendar Consulta", "Minhas Consultas", "Meus Medicamentos" e elemento nomeUsuario visível.


*CT06 — Validação da Regra*

| Campo | Valor |
|---|---|
| lc_token | token_teste |
| lc_usuario | {"nome":"Pedro"} |
| Tela acessada | consultas.html |

*Resultado esperado:*


Tela de consultas carregada exibindo: "Histórico e Agendamentos", "Nova Consulta", tabela tabelaConsultas, botões btnAnterior e btnProximo visíveis.


## Implementação — Robot Framework com SeleniumLibrary

*Suite de Teste — ui_tests.robot*

robot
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


*Comando de execução utilizado*

bash
python -m robot ui_tests.robot


## Resultados da Execução

*Ambiente de Testes*

| Item | Valoor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5501/frontend/ |
| Data de execução | 12/06/2026 |

*Evidências dos Casos de Teste*

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT05 — Validar Dashboard | Dashboard carregado com textos e elemento nomeUsuario visível | Dashboard carregado com textos e elemento nomeUsuario visível | Aprovado |
| CT06 — Validar Tela Consultas | Tela carregada com tabela e botões de paginação visíveis | Tela carregada com tabela e botões de paginação visíveis | Aprovado |

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução dos testes | report.html |
| log.html | Log detalhado da execução dos testes | log.html |
| output.xml | Resultado bruto da execução dos testes | output.xml |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado das telas de Dashboard e Consultas, sem divergências entre os resultados esperados e os resultados obtidos.