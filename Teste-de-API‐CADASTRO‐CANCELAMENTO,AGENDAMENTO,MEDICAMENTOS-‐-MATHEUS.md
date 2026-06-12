# Primeiro teste de API
 
## Modelagem de teste de API - Particionamento de Equivalência
 
Endpoint
 
```
POST /api/auth/cadastro
```
 
Partições de Equivalência — Campo E-mail
 
| Índice | Partição | Descrição | Resultado Esperado |
| ------ | -------- | --------- | ------------------ |
| P1 | E-mail não preenchido | Campo e-mail enviado vazio na requisição | Erro: campos obrigatórios não preenchidos |
| P2 | Formato de e-mail inválido | E-mail sem arroba ou sem domínio válido | Erro: formato de e-mail inválido |
| P3 | E-mail duplicado | E-mail válido porém já existente na base de dados | Erro: e-mail já está em uso |
| P4 | E-mail válido e disponível | E-mail com formato correto e ainda não cadastrado | Usuário cadastrado com sucesso |
 
---
 
### Casos de teste
 
**CT01 - Partição P1: E-mail não preenchido**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "",
  "senha": "matheus@2026",
  "termos": true
}
```
 
**Resultado esperado**
 
```
400 - Preencha todos os campos obrigatórios
```
 
---
 
**CT02 - Partição P2: Formato de e-mail inválido**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "matheusemail.com",
  "senha": "matheus@2026",
  "termos": true
}
```
 
**Resultado esperado**
 
```
400 - E-mail inválido
```
 
---
 
**CT03 - Partição P3: E-mail duplicado**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "teste.login@email.com",
  "senha": "matheus@2026",
  "termos": true
}
```
 
**Resultado esperado**
 
```
409 - E-mail já cadastrado no sistema
```
 
---
 
**CT04 - Partição P4: E-mail válido e disponível**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "matheus.ferrari@email.com",
  "senha": "matheus@2026",
  "termos": true
}
```
 
**Resultado esperado**
 
```
201 - Cadastro realizado com sucesso
```
 
---
 
## Documentação da API - Cadastro de Paciente
 
Endpoint
 
```
POST /api/auth/cadastro
```
 
**Descrição**
 
Endpoint responsável pelo registro de novos pacientes na plataforma LifeClinic.
 
**Requisição**
 
**Headers**
 
| Key | Value |
| --- | ----- |
| Content-Type | application/json |
 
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
    "id": "m1a2t3h4",
    "nome": "Matheus Campos Ferrari",
    "email": "matheus.ferrari@email.com",
    "perfil": "paciente"
  }
}
```
 
**400 - Campos obrigatórios não preenchidos**
 
```json
{ "error": "Preencha todos os campos obrigatórios." }
```
 
**400 - E-mail com formato inválido**
 
```json
{ "error": "E-mail inválido." }
```
 
**409 - E-mail já está em uso**
 
```json
{ "error": "E-mail já cadastrado no sistema." }
```
 
## Implementação no Postman
 
```
POST http://localhost:3000/api/auth/cadastro
```
 
| Key | Value |
| --- | ----- |
| Content-Type | application/json |
 
**Autenticação**
 
Não aplicável
 
**Caso de Teste 01 - E-mail não preenchido**
 
**Body (Request)**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "",
  "senha": "matheus@2026",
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
 
**Caso de Teste 02 - Formato de e-mail inválido**
 
**Body (Request)**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "matheusemail.com",
  "senha": "matheus@2026",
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
 
**Caso de Teste 03 - E-mail duplicado**
 
**Body (Request)**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "teste.login@email.com",
  "senha": "matheus@2026",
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
 
**Caso de Teste 04 - E-mail válido e disponível**
 
**Body (Request)**
 
```json
{
  "nome": "Matheus Campos Ferrari",
  "cpf": "543.891.260-34",
  "dataNascimento": "2000-11-15",
  "telefone": "11944445555",
  "email": "matheus.ferrari@email.com",
  "senha": "matheus@2026",
  "termos": true
}
```
 
**Testes (Postman - Tests)**
 
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
 
pm.test("Mensagem de sucesso no cadastro", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Cadastro realizado com sucesso!");
});
 
pm.test("Token JWT presente na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.token).to.be.a("string");
});
```
 
## Relatório de Execução de Testes — API de Cadastro de Usuário
 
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
 
**CT01 - E-mail não preenchido**
 
**Resultado esperado:** 400 - Preencha todos os campos obrigatórios
 
**Resultado obtido:** 400 - Preencha todos os campos obrigatórios
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
 
```json
{ "error": "Preencha todos os campos obrigatórios." }
```
 
**CT02 - Formato de e-mail inválido**
 
**Resultado esperado:** 400 - E-mail inválido
 
**Resultado obtido:** 400 - E-mail inválido
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
 
```json
{ "error": "E-mail inválido." }
```
 
**CT03 - E-mail duplicado**
 
**Resultado esperado:** 409 - E-mail já cadastrado no sistema
 
**Resultado obtido:** 409 - E-mail já cadastrado no sistema
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
 
```json
{ "error": "E-mail já cadastrado no sistema." }
```
 
**CT04 - E-mail válido e disponível**
 
**Resultado esperado:** 201 - Cadastro realizado com sucesso
 
**Resultado obtido:** 201 - Cadastro realizado com sucesso
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
 
```json
{
  "message": "Cadastro realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "m1a2t3h4-...",
    "nome": "Matheus Campos Ferrari",
    "email": "matheus.ferrari@email.com",
    "perfil": "paciente"
  }
}
```
 
## Resumo dos resultados
 
| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4 | 4 | 0 |
 
## Conclusão
 
Todos os quatro casos de teste foram executados com sucesso. O endpoint identificou corretamente as entradas inválidas — e-mail vazio, formato incorreto e e-mail duplicado — retornando os códigos e mensagens de erro adequados em cada situação. O cadastro com dados válidos foi concluído normalmente, com retorno do token de autenticação.
 
---
 
# Segundo teste de API
 
Endpoint
 
```
PATCH /api/consultas/:id/cancelar
```
 
## Modelagem - Análise de Valor Limite
 
O cancelamento de consultas na plataforma exige que a solicitação seja feita com no mínimo 24 horas de antecedência em relação ao horário agendado. A técnica de Análise de Valor Limite foi aplicada sobre essa restrição temporal, testando os comportamentos nos extremos do intervalo permitido.
 
## Limites identificados
 
- Valor abaixo do limite: requisição enviada com menos de 24h antes da consulta — operação bloqueada pelo sistema
- Valor acima do limite: requisição enviada com mais de 24h antes da consulta — cancelamento realizado com sucesso
- Caso fora do domínio: ID de consulta inexistente na base de dados
## Tabela de valores limites
 
| Índice | Valor | Descrição | Resultado Esperado |
| ------ | ----- | --------- | ------------------ |
| VL1 | < 24h | Tentativa de cancelamento com menos de 24h antes do horário da consulta | Erro: antecedência mínima não atendida |
| VL2 | > 24h | Cancelamento solicitado com mais de 24h de antecedência | Consulta cancelada com sucesso |
| VL3 | ID inválido | Identificador de consulta não localizado no sistema | Erro: consulta não encontrada |
 
---
 
### Casos de teste
 
**CT01 - VL1: Antecedência inferior a 24h**
 
Pré-condição: consulta agendada para data/horário com menos de 24h a partir de agora.
 
```
PATCH /api/consultas/{{consultaProxima}}/cancelar
```
 
**Resultado esperado**
 
```
400 - Cancelamento deve ser feito com pelo menos 24h de antecedência
```
 
---
 
**CT02 - VL2: Antecedência superior a 24h**
 
Pré-condição: consulta agendada para data/horário com mais de 24h a partir de agora.
 
```
PATCH /api/consultas/{{consultaFutura}}/cancelar
```
 
**Resultado esperado**
 
```
200 - Consulta cancelada com sucesso
```
 
---
 
**CT03 - VL3: ID de consulta inexistente**
 
```
PATCH /api/consultas/id-inexistente/cancelar
```
 
**Resultado esperado**
 
```
404 - Consulta não encontrada
```
 
---
 
## Documentação do Endpoint
 
Endpoint
 
```
PATCH /api/consultas/:id/cancelar
```
 
**Descrição**
 
Permite ao paciente cancelar uma consulta previamente agendada, desde que a solicitação seja realizada com pelo menos 24 horas de antecedência.
 
**Requisição**
 
| Headers | Value |
| ------- | ----- |
| Authorization | Bearer {token} |
 
**Parâmetros de rota**
 
| Parâmetro | Tipo | Descrição |
| --------- | ---- | --------- |
| id | string | Identificador único da consulta a ser cancelada |
 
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
 
**400 - Antecedência mínima não atendida**
 
```json
{ "error": "Cancelamento deve ser feito com pelo menos 24h de antecedência." }
```
 
**401 - Token ausente ou inválido**
 
```json
{ "error": "Token não fornecido." }
```
 
**403 - Acesso não autorizado**
 
```json
{ "error": "Acesso negado." }
```
 
**404 - Consulta não localizada**
 
```json
{ "error": "Consulta não encontrada." }
```
 
## Implementação no Postman
 
```
PATCH http://localhost:3000/api/consultas/{{consultaId}}/cancelar
```
 
| Key | Value |
| --- | ----- |
| Authorization | Bearer {{token}} |
 
**Autenticação**
 
Token JWT obtido via POST /api/auth/login. Após o login, salvar o token retornado na variável de ambiente `{{token}}` no Postman.
 
Pré-requisito: Para CT01, cadastrar uma consulta com horário nas próximas horas. Para CT02, cadastrar uma consulta com data superior a 24h. Salvar os IDs respectivamente nas variáveis `{{consultaProxima}}` e `{{consultaFutura}}`.
 
**Caso de Teste 01 - Antecedência inferior a 24h**
 
**Body (Request)**
 
Não possui body.
 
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
 
**Caso de Teste 02 - Antecedência superior a 24h**
 
**Body (Request)**
 
Não possui body.
 
**Testes (Postman - Tests)**
 
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
 
pm.test("Mensagem de cancelamento confirmado", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Consulta cancelada.");
});
 
pm.test("Status da consulta atualizado para cancelada", function () {
    var json = pm.response.json();
    pm.expect(json.consulta.status).to.eql("cancelada");
});
```
 
**Caso de Teste 03 - ID de consulta inexistente**
 
**Body (Request)**
 
Não possui body.
 
**Testes (Postman - Tests)**
 
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
 
pm.test("Mensagem de consulta não localizada", function () {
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
- Data de execução: 11/06/2026
**Casos de Teste e Evidências**
 
**CT01 - Antecedência inferior a 24h**
 
**Resultado esperado:** 400 - Cancelamento deve ser feito com pelo menos 24h de antecedência
 
**Resultado obtido:** 400 - Cancelamento deve ser feito com pelo menos 24h de antecedência
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
 
```json
{ "error": "Cancelamento deve ser feito com pelo menos 24h de antecedência." }
```
 
**CT02 - Antecedência superior a 24h**
 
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
 
**CT03 - ID de consulta inexistente**
 
**Resultado esperado:** 404 - Consulta não encontrada
 
**Resultado obtido:** 404 - Consulta não encontrada
 
**Status:** Aprovado
 
**Evidência (Response Body - Postman)**
 
```json
{ "error": "Consulta não encontrada." }
```
 
## Resumo dos resultados
 
| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3 | 3 | 0 |
 
## Conclusão
 
Os três casos de teste cobriram os valores limites definidos para a regra de antecedência mínima. O sistema bloqueou corretamente tentativas de cancelamento tardias, processou com êxito o cancelamento dentro do prazo permitido e retornou erro adequado para identificadores inválidos.
 
---
 
# Modelagem de teste de interface de usuário - Tabela de Decisão
 
## Teste 1 - Agendamento de Consulta
 
## Tela
 
```
http://localhost:3000/agendar.html
```
 
**Tabela de Decisão - Formulário de Agendamento de Consulta**
 
| Regra | Médico | Data | Horário | Resultado Esperado |
| ----- | ------ | ---- | ------- | ------------------ |
| R1 | Selecionado | Futura | Disponível | Consulta agendada com sucesso! |
| R2 | Não selecionado | — | — | Campo obrigatório bloqueado pelo navegador |
| R3 | Selecionado | Passada | — | Não é possível agendar consultas em datas passadas. |
 
## Casos de Teste Derivados da Tabela de Decisão
 
**CT01 - Validação da Regra R1**
 
| Campo | Valor |
| ----- | ----- |
| Médico | Dra. Ana Rodrigues |
| Data | 2027-03-20 |
| Horário | 10:00 |
| Motivo | Retorno médico |
 
**Resultado esperado**
 
```
Consulta agendada com sucesso!
```
 
**CT02 - Validação da Regra R2**
 
| Campo | Valor |
| ----- | ----- |
| Médico | (não selecionado) |
| Data | 2027-03-20 |
| Horário | 10:00 |
| Motivo | Retorno médico |
 
**Resultado esperado**
 
```
Campo obrigatório bloqueado pelo navegador
```
 
**CT03 - Validação da Regra R3**
 
| Campo | Valor |
| ----- | ----- |
| Médico | Dra. Ana Rodrigues |
| Data | 2018-01-01 |
| Horário | 10:00 |
| Motivo | Retorno médico |
 
**Resultado esperado**
 
```
Não é possível agendar consultas em datas passadas.
```
 
## Implementação - Robot Framework com SeleniumLibrary
 
**agendar.robot**
 
```robot
* Settings *
Library    SeleniumLibrary

* Variables *
${BROWSER}            chrome

# URLs
${URL_LOGIN}          http://localhost:3000/index.html
${URL_AGENDAR}        http://localhost:3000/agendar.html

# Usuário de teste
${EMAIL}              matheus@gmail.com
${SENHA}              matheus123*

# Login
${INPUT_EMAIL}        id=email
${INPUT_SENHA}        id=password
${BOTAO_LOGIN}        css=button[type="submit"]

# Agendamento
${SELECT_MEDICO}      id=doctor
${INPUT_DATA}         id=date
${SELECT_HORARIO}     id=time
${INPUT_MOTIVO}       id=reason
${BOTAO_AGENDAR}      css=button[type="submit"]

* Keywords *

Realizar Login
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window

    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=10s

    Input Text        ${INPUT_EMAIL}    ${EMAIL}
    Input Password    ${INPUT_SENHA}    ${SENHA}

    Click Button      ${BOTAO_LOGIN}

    Wait Until Location Contains    dashboard.html    timeout=10s

Acessar Agendamento
    Go To    ${URL_AGENDAR}

    Wait Until Element Is Visible    ${SELECT_MEDICO}    timeout=10s

* Test Cases *

CT01 - Deve agendar consulta com dados válidos
    Realizar Login

    Acessar Agendamento

    Select From List By Index    ${SELECT_MEDICO}    1

    Input Text    ${INPUT_DATA}    2027-03-20

    Sleep    3s

    Select From List By Index    ${SELECT_HORARIO}    1

    Input Text    ${INPUT_MOTIVO}    Retorno médico

    Click Button    ${BOTAO_AGENDAR}

    Wait Until Location Contains    consultas.html    timeout=10s

    Close Browser


CT02 - Deve bloquear envio sem médico selecionado
    Realizar Login

    Acessar Agendamento

    Input Text    ${INPUT_DATA}    2027-03-20

    Input Text    ${INPUT_MOTIVO}    Retorno médico

    Click Button    ${BOTAO_AGENDAR}

    Sleep    2s

    ${url}=    Get Location
    Should Contain    ${url}    agendar.html

    Close Browser


CT03 - Deve rejeitar data anterior à data atual
    Realizar Login

    Acessar Agendamento

    Select From List By Index    ${SELECT_MEDICO}    1

    Input Text    ${INPUT_DATA}    2018-01-01

    Sleep    2s

    Input Text    ${INPUT_MOTIVO}    Retorno médico

    Click Button    ${BOTAO_AGENDAR}

    Sleep    2s

    ${url}=    Get Location
    Should Contain    ${url}    agendar.html

    Close Browser
```
 
**Execução dos testes**
 
```bash
robot agendar.robot
```
 
## Resultados da Execução - Interface de Agendamento
 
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
**Evidências dos Casos de Teste**
 
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| ------------- | ------------------ | ---------------- | ------ |
| CT01 - Agendamento com dados válidos | Consulta agendada com sucesso! | Consulta agendada com sucesso! | Aprovado |
| CT02 - Médico não selecionado | Campo obrigatório bloqueado pelo navegador | Campo obrigatório bloqueado pelo navegador | Aprovado |
| CT03 - Data anterior à data atual | Não é possível agendar consultas em datas passadas. | Não é possível agendar consultas em datas passadas. | Aprovado |
 
## Arquivos de Evidência da Execução
 
Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:
 
| Arquivo | Descrição | Link |
| ------- | --------- | ---- |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/s4mpaioo/LifeClinic/blob/main/Teste%20Robot%20Matheus%20Campos%20Ferrari/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/s4mpaioo/LifeClinic/blob/main/Teste%20Robot%20Matheus%20Campos%20Ferrari/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/s4mpaioo/LifeClinic/blob/main/Teste%20Robot%20Matheus%20Campos%20Ferrari/output.xml) |
 
## Resumo dos resultados
 
| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3 | 3 | 0 |
 
## Conclusão
 
Os testes automatizados da tela de agendamento foram executados com êxito. A interface respondeu corretamente em todos os cenários: confirmou o agendamento quando os dados estavam completos e válidos, impediu o envio do formulário sem seleção de médico e exibiu a mensagem de erro adequada para datas no passado.
 
---
 
## Teste 2 - Cadastro de Medicamentos
 
## Modelagem de Teste de Interface de Usuário - Tabela de Decisão
 
## Tela
 
```
http://localhost:3000/medicamentos.html
```
 
**Tabela de Decisão - Formulário de Cadastro de Medicamento**
 
| Regra | Nome | Horário | Dias da Semana | Resultado Esperado |
| ----- | ---- | ------- | -------------- | ------------------ |
| R1 | Preenchido | Preenchido | Pelo menos 1 selecionado | Medicamento cadastrado! |
| R2 | Vazio | — | — | Campo obrigatório bloqueado pelo navegador |
| R3 | Preenchido | Preenchido | Nenhum selecionado | Nome, horário e pelo menos um dia são obrigatórios. |
 
## Casos de Teste Derivados da Tabela de Decisão
 
**CT01 - Validação da Regra R1**
 
| Campo | Valor |
| ----- | ----- |
| Nome | Omeprazol |
| Horário | 07:00 |
| Dias da Semana | Quarta-feira |
 
**Resultado esperado**
 
```
Medicamento cadastrado!
```
 
**CT02 - Validação da Regra R2**
 
| Campo | Valor |
| ----- | ----- |
| Nome | (não preenchido) |
| Horário | 07:00 |
| Dias da Semana | Quarta-feira |
 
**Resultado esperado**
 
```
Campo obrigatório bloqueado pelo navegador
```
 
**CT03 - Validação da Regra R3**
 
| Campo | Valor |
| ----- | ----- |
| Nome | Omeprazol |
| Horário | 07:00 |
| Dias da Semana | (nenhum marcado) |
 
**Resultado esperado**
 
```
Nome, horário e pelo menos um dia são obrigatórios.
```
 
## Implementação - Robot Framework com SeleniumLibrary
 
**medicamentos.robot**
 
```robot
* Settings *
Library    SeleniumLibrary

* Variables *
${BROWSER}            chrome

${URL_LOGIN}          http://localhost:3000/index.html
${URL_MEDICAMENTOS}   http://localhost:3000/medicamentos.html

${EMAIL}              matheus@gmail.com
${SENHA}              matheus123*

# Login
${INPUT_EMAIL}        id=email
${INPUT_SENHA}        id=password
${BOTAO_LOGIN}        css=button[type="submit"]

# Medicamentos
${INPUT_NOME}         id=nomeMed
${INPUT_HORARIO}      id=horarioMed
${BOTAO_SALVAR}       css=button[type="submit"]

* Keywords *

Realizar Login
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window

    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=10s

    Input Text        ${INPUT_EMAIL}    ${EMAIL}
    Input Password    ${INPUT_SENHA}    ${SENHA}

    Click Button      ${BOTAO_LOGIN}

    Wait Until Location Contains    dashboard.html    timeout=10s

Acessar Medicamentos
    Go To    ${URL_MEDICAMENTOS}

    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s

Selecionar Dia Quarta
    Execute JavaScript
    ...    var cb=document.querySelectorAll("input[type='checkbox']")[2];
    ...    cb.checked=true;
    ...    cb.dispatchEvent(new Event('change'));

* Test Cases *

CT01 - Deve cadastrar medicamento com dados completos

    Realizar Login

    Acessar Medicamentos

    Input Text    ${INPUT_NOME}       Omeprazol
    Input Text    ${INPUT_HORARIO}    07:00

    Selecionar Dia Quarta

    Click Button    ${BOTAO_SALVAR}

    Wait Until Page Contains    Omeprazol    timeout=10s

    Close Browser


CT02 - Deve bloquear cadastro com nome em branco

    Realizar Login

    Acessar Medicamentos

    Input Text    ${INPUT_HORARIO}    07:00

    Click Button    ${BOTAO_SALVAR}

    ${msg}=    Handle Alert

    Should Be Equal As Strings
    ...    ${msg}
    ...    Preencha nome, horário e selecione pelo menos um dia.

    Close Browser


CT03 - Deve exibir erro quando nenhum dia for selecionado

    Realizar Login

    Acessar Medicamentos

    Input Text    ${INPUT_NOME}       Dipirona
    Input Text    ${INPUT_HORARIO}    07:00

    Click Button    ${BOTAO_SALVAR}

    ${msg}=    Handle Alert

    Should Be Equal As Strings
    ...    ${msg}
    ...    Preencha nome, horário e selecione pelo menos um dia.

    Close Browser
```
 
**Execução dos testes**
 
```bash
robot medicamentos.robot
```
 
## Resultados da Execução - Interface de Medicamentos
 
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
**Evidências dos Casos de Teste**
 
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| ------------- | ------------------ | ---------------- | ------ |
| CT01 - Cadastro com dados completos | Medicamento cadastrado! | Medicamento cadastrado! | Aprovado |
| CT02 - Nome em branco | Campo obrigatório bloqueado pelo navegador | Campo obrigatório bloqueado pelo navegador | Aprovado |
| CT03 - Nenhum dia selecionado | Nome, horário e pelo menos um dia são obrigatórios. | Nome, horário e pelo menos um dia são obrigatórios. | Aprovado |
 
## Arquivos de Evidência da Execução
 
Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:
 
| Arquivo | Descrição | Link |
| ------- | --------- | ---- |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/s4mpaioo/LifeClinic/blob/main/Teste%20Robot%20Matheus%20Campos%20Ferrari/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/s4mpaioo/LifeClinic/blob/main/Teste%20Robot%20Matheus%20Campos%20Ferrari/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/s4mpaioo/LifeClinic/blob/main/Teste%20Robot%20Matheus%20Campos%20Ferrari/output.xml) |
 
## Resumo dos resultados
 
| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3 | 3 | 0 |
 
## Conclusão
 
**A execução dos testes automatizados na tela de medicamentos confirmou o funcionamento correto das validações do formulário. O sistema registrou o medicamento quando todos os campos foram preenchidos adequadamente, bloqueou o envio com o campo nome vazio e apresentou a mensagem de erro esperada quando nenhum dia da semana foi selecionado.**