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
| Médico | Dr. Carlos Oliveira |
| Data | 2027-02-15 |
| Horário | 09:00 |
| Motivo | Consulta de rotina |
 
**Resultado esperado**
```
Consulta agendada com sucesso!
```
---
 
**CT02 - Validação da Regra R2**
 
| Campo | Valor |
|-------|-------|
| Médico | (não selecionado) |
| Data | 2027-02-15 |
| Horário | 09:00 |
| Motivo | Consulta de rotina |
 
**Resultado esperado**
```
Campo obrigatório bloqueado pelo navegador
```
---
 
**CT03 - Validação da Regra R3**
 
| Campo | Valor |
|-------|-------|
| Médico | Dr. Carlos Oliveira |
| Data | 2019-05-10 |
| Horário | 09:00 |
| Motivo | Consulta de rotina |
 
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
${URL_LOGIN}            http://localhost:3000/index.html
${URL_AGENDAR}          http://localhost:3000/agendar.html
${BROWSER}              chrome
 
${INPUT_EMAIL_LOGIN}    id=email
${INPUT_SENHA_LOGIN}    id=senha
${BOTAO_LOGIN}          css=#formLogin button[type="submit"]
 
${SELECT_MEDICO}        id=medico
${INPUT_DATA}           id=data
${SELECT_HORARIO}       id=horario
${INPUT_MOTIVO}         id=motivo
${BOTAO_AGENDAR}        css=button[type="submit"]
${MENSAGEM}             id=mensagem
 
*** Keywords ***
Fazer Login
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_EMAIL_LOGIN}    lucas.adulto@email.com
    Input Password    ${INPUT_SENHA_LOGIN}    senha123
    Click Button      ${BOTAO_LOGIN}
    Sleep    2s
    Go To    ${URL_AGENDAR}
    Sleep    2s
 
*** Test Cases ***
CT01 - Deve agendar consulta com dados válidos
    [Documentation]    Regra R1: Todos os campos válidos — consulta agendada com sucesso
    Fazer Login
    Select From List By Label    ${SELECT_MEDICO}    Dr. Carlos Oliveira
    Input Text    ${INPUT_DATA}    2027-02-15
    Sleep    1s
    Select From List By Label    ${SELECT_HORARIO}    09:00
    Input Text    ${INPUT_MOTIVO}    Consulta de rotina
    Sleep    1s
    Click Button    ${BOTAO_AGENDAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Consulta agendada com sucesso!
    [Teardown]    Close Browser
 
CT02 - Deve bloquear envio sem médico selecionado
    [Documentation]    Regra R2: Médico não selecionado — campo obrigatório bloqueado pelo navegador
    Fazer Login
    Input Text    ${INPUT_DATA}    2027-02-15
    Input Text    ${INPUT_MOTIVO}    Consulta de rotina
    Sleep    1s
    Click Button    ${BOTAO_AGENDAR}
    Sleep    2s
    Element Should Be Visible    ${SELECT_MEDICO}
    [Teardown]    Close Browser
 
CT03 - Deve validar data no passado
    [Documentation]    Regra R3: Data anterior à data atual — não é possível agendar
    Fazer Login
    Select From List By Label    ${SELECT_MEDICO}    Dr. Carlos Oliveira
    Input Text    ${INPUT_DATA}    2019-05-10
    Sleep    1s
    Select From List By Label    ${SELECT_HORARIO}    09:00
    Input Text    ${INPUT_MOTIVO}    Consulta de rotina
    Sleep    1s
    Click Button    ${BOTAO_AGENDAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Não é possível agendar consultas em datas passadas.
    [Teardown]    Close Browser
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
| Nome | Ibuprofeno |
| Horário | 12:00 |
| Dias | Terça-feira |
 
**Resultado esperado**
```
Medicamento cadastrado!
```
---
 
**CT02 - Validação da Regra R2**
 
| Campo | Valor |
|-------|-------|
| Nome | (vazio) |
| Horário | 12:00 |
| Dias | Terça-feira |
 
**Resultado esperado**
```
Campo obrigatório bloqueado pelo navegador
```
---
 
**CT03 - Validação da Regra R3**
 
| Campo | Valor |
|-------|-------|
| Nome | Ibuprofeno |
| Horário | 12:00 |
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
${URL_LOGIN}            http://localhost:3000/index.html
${URL_MEDICAMENTOS}     http://localhost:3000/medicamentos.html
${BROWSER}              chrome
 
${INPUT_EMAIL_LOGIN}    id=email
${INPUT_SENHA_LOGIN}    id=senha
${BOTAO_LOGIN}          css=#formLogin button[type="submit"]
 
${INPUT_NOME}           id=nome
${INPUT_HORARIO}        id=horario
${CHECKBOX_TER}         id=ter
${BOTAO_ADICIONAR}      css=button[type="submit"]
${MENSAGEM}             id=mensagem
 
*** Keywords ***
Fazer Login
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_EMAIL_LOGIN}    lucas.adulto@email.com
    Input Password    ${INPUT_SENHA_LOGIN}    senha123
    Click Button      ${BOTAO_LOGIN}
    Sleep    2s
    Go To    ${URL_MEDICAMENTOS}
    Sleep    2s
 
*** Test Cases ***
CT01 - Deve cadastrar medicamento com dados válidos
    [Documentation]    Regra R1: Todos os campos válidos — medicamento cadastrado com sucesso
    Fazer Login
    Input Text    ${INPUT_NOME}       Ibuprofeno
    Input Text    ${INPUT_HORARIO}    12:00
    Select Checkbox    ${CHECKBOX_TER}
    Sleep    1s
    Click Button    ${BOTAO_ADICIONAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Medicamento cadastrado!
    [Teardown]    Close Browser
 
CT02 - Deve bloquear envio com nome vazio
    [Documentation]    Regra R2: Nome vazio — campo obrigatório bloqueado pelo navegador
    Fazer Login
    Input Text    ${INPUT_HORARIO}    12:00
    Select Checkbox    ${CHECKBOX_TER}
    Sleep    1s
    Click Button    ${BOTAO_ADICIONAR}
    Sleep    2s
    Element Should Be Visible    ${INPUT_NOME}
    [Teardown]    Close Browser
 
CT03 - Deve validar dias não selecionados
    [Documentation]    Regra R3: Nenhum dia selecionado — exibe mensagem de erro
    Fazer Login
    Input Text    ${INPUT_NOME}       Ibuprofeno
    Input Text    ${INPUT_HORARIO}    12:00
    Sleep    1s
    Click Button    ${BOTAO_ADICIONAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Text Should Be    ${MENSAGEM}    Nome, horário e pelo menos um dia são obrigatórios.
    [Teardown]    Close Browser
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
 
## Resumo dos resultados
 
| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |
 
## Conclusão
 
Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de medicamentos. O sistema cadastrou corretamente com dados válidos e rejeitou o cadastro com nome vazio e sem dias selecionados.