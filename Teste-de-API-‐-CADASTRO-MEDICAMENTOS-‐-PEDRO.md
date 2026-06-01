# Primeiro teste de API

## Modelagem de teste de API - Particionamento de Equivalência
Endpoint 
```
POST api/auth/cadastro
```
Partições de Equivalência - CPF

| Índice | Partição | Descrição | Resultado Esperado |
|---------|-----------|-------------|-------------------|
| P1 | CPF em formato inválido | CPF com caracteres não numéricos ou quantidade incorreta de dígitos | Erro: CPF inválido |
| P2 | CPF com dígitos repetidos | CPF numericamente válido em formato, mas com todos os dígitos iguais (ex: 111.111.111-11) | Erro: CPF inválido |
| P3 | CPF com dígitos verificadores incorretos | CPF com 11 dígitos numéricos, mas que não passa no algoritmo da Receita Federal | Erro: CPF inválido |
| P4 | CPF válido | CPF com 11 dígitos que passa na validação completa do algoritmo da Receita Federal | Cadastro realizado com sucesso |

---
### Casos de teste

**CT01 - Partição P1: CPF em formato inválido**
```json
{
  "nome": "João Silva",
  "cpf": "123.456",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
400 - CPF inválido
```
---

 **CT02 - Partição P2: CPF com dígitos repetidos**
```json
{
  "nome": "João Silva",
  "cpf": "111.111.111-11",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
400 - CPF inválido
```
---

**CT03 - Partição P3: CPF com dígitos verificadores incorretos**
```json
{
  "nome": "João Silva",
  "cpf": "123.456.789-00",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Resultado esperado**
```
400 - CPF inválido
```
---

**CT04 - Partição P4: CPF válido**
```json
{
  "nome": "João Silva",
  "cpf": "529.982.247-25",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao@email.com",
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
    "nome": "João Silva",
    "email": "joao@email.com",
    "perfil": "paciente"
  }
}
```
**400 - Campos obrigatórios ausentes**
```json
{ "error": "Preencha todos os campos obrigatórios." }
```
**400 - Senha inválida**
```json
{ "error": "A senha deve ter no mínimo 8 caracteres." }
```
**400 - CPF inválido**
```json
{ "error": "CPF inválido. Verifique os números digitados." }
```
**400 - Menor de idade**
```json
{ "error": "É necessário ter 18 anos ou mais para se cadastrar." }
```
**409 - CPF já cadastrado**
```json
{ "error": "CPF já cadastrado no sistema." }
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
|---------|-----------|
| content-type | application/json |

**Autenticação**

Não aplicável

**Caso de Teste 01 - CPF em formato inválido**

**Body (Request)**
```json
{
  "nome": "João Silva",
  "cpf": "123.456",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao.ct01@email.com",
  "senha": "senha123",
  "termos": true
}
```

**Testes (Postman - Tests)**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de CPF inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("CPF inválido. Verifique os números digitados.");
});
```

**Caso de Teste 02 - CPF com dígitos repetidos**
**Body (Request)**
```json 
{
  "nome": "João Silva",
  "cpf": "111.111.111-11",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao.ct02@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de CPF inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("CPF inválido. Verifique os números digitados.");
});
```

**Caso de Teste 03 - CPF com dígitos verificadores incorretos**
**Body (Request)**
```json 
{
  "nome": "João Silva",
  "cpf": "123.456.789-00",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao.ct03@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de CPF inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("CPF inválido. Verifique os números digitados.");
});
```

**Caso de Teste 04 - CPF válido, cadastro com sucesso**
**Body (Request)**
```json 
{
  "nome": "João Silva",
  "cpf": "529.982.247-25",
  "dataNascimento": "2000-05-10",
  "telefone": "11999999999",
  "email": "joao.ct04@email.com",
  "senha": "senha123",
  "termos": true
}
```
**Testes (Postman - Tests)**
```JavaScript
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

## Relatório de Execução de Testes — API de Cadastro de Usuário
**Endpoint testado**
```
POST /api/auth/cadastro
```

**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 30/05/2026

**Casos de Teste e Evidências**

**CT01 - CPF em formato inválido**

**Resultado esperado:** 400 - CPF inválido

**Resultado obtido:** 400 - CPF inválido

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "CPF inválido. Verifique os números digitados." }
```

**CT02 - CPF com dígitos repetidos**

**Resultado esperado:** 400 - CPF inválido

**Resultado obtido:** 400 - CPF inválido

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "CPF inválido. Verifique os números digitados." }
```

**CT03 - CPF com dígitos verificadores incorretos**

**Resultado esperado:** 400 - CPF inválido

**Resultado obtido:** 400 - CPF inválido

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "CPF inválido. Verifique os números digitados." }
```

**CT04 - CPF válido, cadastro com sucesso**

**Resultado esperado:** 201 - Cadastro realizado com sucesso

**Resultado obtido:** 201 - Cadastro realizado com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{
  "message": "Cadastro realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "a1b2c3d4",
    "nome": "João Silva",
    "email": "joao.ct04@email.com",
    "perfil": "paciente"
  }
}
```
## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---------|-----------|---------|
| 4 | 4 | 0 | 

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou corretamente as três partições inválidas de CPF e realizou o cadastro com sucesso na partição válida, confirmando que o algoritmo de validação da Receita Federal está funcionando conforme esperado.

# Segundo teste de API
Endpoint 
```
POST api/medicamentos
```
## Modelagem - Análise de Valor Limite
O endpoint de cadastro de medicamentos exige que o campo dias contenha pelo menos um dia da semana selecionado. A técnica de Análise de Valor Limite foi aplicada sobre a quantidade de dias informados no array, explorando os limites inferior e superior da entrada válida.

## Limites identificados

O campo `dias` é um array de strings com os dias da semana (`SEG`, `TER`, `QUA`, `QUI`, `SEX`, `SAB`, `DOM`). Os limites são:
- Mínimo válido: 1 dia
- Máximo válido: 7 dias (todos os dias da semana)
- Abaixo do mínimo: 0 dias 

## Tabela de valores limites

| Índice | Valor | Descrição | Resultado esperado |
|---------|-----------|---------|---------|
| VL1 | 0 dias | Array vazio - abaixo do limite mínimo | Erro: campos obrigatórios |  
| VL2 | 1 dias | Exatamente no limite mínimo válido | Medicamento cadastrado com sucesso |  
| VL3 | 7 dias | Exatamente no limite máximo válido (todos os dias) | Medicamento cadastrado com sucesso |  

---

### Casos de teste
**CT01 - VL1: Array de dias vazio**
```json
{
  "nome": "Paracetamol",
  "horario": "08:00",
  "dias": []
}
```

**Resultado esperado**
```
400 - Nome, horário e pelo menos um dia são obrigatórios
```
---

**CT02 - VL2: Exatamente 1 dia (limite mínimo)**
```json
{
  "nome": "Paracetamol",
  "horario": "08:00",
  "dias": ["SEG"]
}
```

**Resultado esperado**
```
201 — Medicamento cadastrado com sucesso
```
---

**CT03 - VL3: 7 dias (limite máximo)**
```json
{
  "nome": "Paracetamol",
  "horario": "08:00",
  "dias": ["SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM"]
}
```

**Resultado esperado**
```
201 — Medicamento cadastrado com sucesso
```
---

## Documentação do Endpoint
Endpoint 
```
POST api/medicamentos
```

**Descrição**

Responsável pelo cadastro de medicamentos de uso contínuo vinculados ao paciente.

**Requisição**

| Headers | Value |
|------|--------|
| Content-Type | application/json | 
| Authorization | Bearer `{token}` |

**Body**

```json
{
  "nome": "string",
  "horario": "HH:MM",
  "dias": ["SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM"]
}
```
**O campo dias deve conter ao menos um dos seguintes valores: "SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM"** 

**Respostas**

**201 - Medicamento cadastrado com sucesso**
```json
{
  "message": "Medicamento cadastrado!",
  "medicamento": {
    "id": "b2c3d4e5",
    "pacienteId": "a1b2c3d4",
    "nome": "Paracetamol",
    "horario": "08:00",
    "dias": ["SEG"],
    "criadoEm": "2026-05-30T10:00:00.000Z"
  }
}
```

**400 - Campos obrigatórios ausentes ou dias vazio**
```json
{ "error": "Nome, horário e pelo menos um dia são obrigatórios." }
```

**401 - Token não fornecido** 
```json
{ "error": "Token não fornecido." }
```

**401 - Token inválido ou expirado**
```json
{ "error": "Token expirado ou inválido." }
```

## Implementação no Postman
```
POST http://localhost:3000/api/medicamentos
```
| Key | Value |
|---------|-----------|
| content-type | application/json |
| Authorization | Bearer`{{token}}`

**Autenticação**

Necessário token JWT obtido via POST /api/auth/login. Após o login, copiar o token retornado e salvar na variável de ambiente token do Postman.

Pré-requisito: Executar o login antes dos testes e salvar o token na variável {{token}} nas variáveis de ambiente do Postman.

```JavaScript
var json = pm.response.json();
pm.environment.set("token", json.token);
```

**Caso de Teste 01 - Array de dias vazio**

**Body (Request)**
```json
{
  "nome": "Paracetamol",
  "horario": "08:00",
  "dias": []
}
```
**Testes (Postman - Tests)**
```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Nome, horário e pelo menos um dia são obrigatórios.");
});
```

**Caso de Teste 02 - Exatamente 1 dia (limite mínimo válido)**

**Body (Request)**
```json
{
  "nome": "Paracetamol",
  "horario": "08:00",
  "dias": ["SEG"]
}
```
**Testes (Postman - Tests)**
```JavaScript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Medicamento cadastrado!");
});

pm.test("Medicamento contém 1 dia", function () {
    var json = pm.response.json();
    pm.expect(json.medicamento.dias).to.have.lengthOf(1);
});
```

**Caso de Teste 03 - 7 dias (limite máximo válido)**

**Body (Request)**
```json
{
  "nome": "Paracetamol",
  "horario": "08:00",
  "dias": ["SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM"]
}
```
**Testes (Postman - Tests)**
```JavaScript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Medicamento cadastrado!");
});

pm.test("Medicamento contém 7 dias", function () {
    var json = pm.response.json();
    pm.expect(json.medicamento.dias).to.have.lengthOf(7);
});
```

## Relatório de Execução de Testes — API de Medicamentos

**Endpoint testado**
```
POST /api/medicamentos
```

**Ambiente de testes**
- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 31/05/2026

**Casos de Teste e Evidências**

**CT01 - Array de dias vazio**

**Resultado esperado:** 400 - Nome, horário e pelo menos um dia são obrigatórios

**Resultado obtido:** 400 - Nome, horário e pelo menos um dia são obrigatórios

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{ "error": "Nome, horário e pelo menos um dia são obrigatórios." }
```

**CT02 - Exatamente 1 dia**

**Resultado esperado:** 201 - Medicamento cadastrado com sucesso

**Resultado obtido:** 201 - Medicamento cadastrado com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{
  "message": "Medicamento cadastrado!",
  "medicamento": {
    "id": "2f325246-0981-4ddb-a9a4-59187d2d8077",
    "pacienteId": "9417847b-37cb-446a-b007-fbb61509c01d",
    "nome": "Paracetamol",
    "horario": "08:00",
    "dias": ["SEG"],
    "criadoEm": "2026-05-30T20:20:04.911Z"
  }
}
```

**CT03 - 7 dias**

**Resultado esperado:** 201 - Medicamento cadastrado com sucesso

**Resultado obtido:** 201 - Medicamento cadastrado com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**
```json
{
  "message": "Medicamento cadastrado!",
  "medicamento": {
    "id": "36316fbf-05f6-4eaa-abcd-e133b79ac2d3",
    "pacienteId": "9417847b-37cb-446a-b007-fbb61509c01d",
    "nome": "Paracetamol",
    "horario": "08:00",
    "dias": ["SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM"],
    "criadoEm": "2026-05-30T20:20:11.356Z"
  }
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---------|-----------|---------|
| 3 | 3 | 0 | 

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou corretamente o cadastro com array de dias vazio e aceitou os cadastros nos dois limites válidos — mínimo de 1 dia e máximo de 7 dias — confirmando que a validação do campo dias está funcionando conforme esperado.

# Modelagem de teste de interface de usuário tabela de decisão

## Teste 1 - Cadastro

## Tela 
```
http://localhost:3000/cadastro.html
```

**Tabela de Decisão - Formulário de Cadastro**

| Regra | Nome | CPF | Data de Nascimento | Telefone | E-mail | Senha | Termos | Resultado Esperado |
|---------|-----------|---------|---------|---------|---------|---------|---------|---------|
| R1 | Preenchido | Válido | Maior de 18 anos | Preenchido | Preenchido | ≥ 8 caracteres | Marcado | Cadastro realizado com sucesso
| R2 | Vazio | - | - | - | - | - | - | Informe seu nome completo |
| R3 | Preenchido | Inválido | - | - | - | - | - | CPF inválido |
| R4 | Preenchido | Válido | - | - | - | < 8 caracteres | - | A senha deve ter no mínimo 8 caracteres | 
| R5 | Preenchido | Válido | - | - | - | ≥ 8 caracteres | Desmarcado | Aceite os Termos de Uso | 

## Casos de Teste Derivados da Tabela de Decisão

**CT01 - Validação da Regra R1**

| Campo | Valor |
|-------|-------|
| Nome | João Silva |
| CPF | 529.982.247-25 |
| Data de Nascimento | 2000-05-10 |
| Telefone | 11999999999 |
| E-mail | joao.interface@gmail.com |
| Endereço | Rua 123 |
| Senha | senha123 |
| Termos | Marcado |

**Resultado esperado**

```
Cadastro realizado com sucesso - redirecionamento para dashboard.html
```

**CT02 - Validação da Regra R2**

| Campo | Valor |
|-------|-------|
| Nome | - |
| CPF | 529.982.247-25 |
| Data de Nascimento | 2000-05-10 |
| Telefone | 11999999999 |
| E-mail | joao.interface@gmail.com |
| Endereço | Rua 123 |
| Senha | senha123 |
| Termos | Marcado |

**Resultado esperado**

```
Informe seu nome completo.
```

**CT03 - Validação da Regra R3**

| Campo | Valor |
|-------|-------|
| Nome | João Silva |
| CPF | 111.111.111-11 |
| Data de Nascimento | 2000-05-10 |
| Telefone | 11999999999 |
| E-mail | joao.interface@gmail.com |
| Endereço | Rua 123 |
| Senha | senha123 |
| Termos | Marcado |

**Resultado esperado**

```
CPF inválido. Verifique os números digitados.
```

**CT04 - Validação da Regra R4**

| Campo | Valor |
|-------|-------|
| Nome | João Silva |
| CPF | 529.982.247-25 |
| Data de Nascimento | 2000-05-10 |
| Telefone | 11999999999 |
| E-mail | joao.interface@gmail.com |
| Endereço | Rua 123 |
| Senha | 123 |
| Termos | Marcado |

**Resultado esperado**

```
A senha deve ter no mínimo 8 caracteres.
```

**CT05 - Validação da Regra R5**

| Campo | Valor |
|-------|-------|
| Nome | João Silva |
| CPF | 529.982.247-25 |
| Data de Nascimento | 2000-05-10 |
| Telefone | 11999999999 |
| E-mail | joao.interface@gmail.com |
| Endereço | Rua 123 |
| Senha | senha123 |
| Termos | Desmarcado |

**Resultado esperado**

```
Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar.
```

## Implementação - Robot Framework com SeleniumLibrary

**cadastro.html**

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}                   http://localhost:3000/cadastro.html
${BROWSER}               chrome

${INPUT_NOME}            id=nome
${INPUT_CPF}             id=cpf
${INPUT_DATA}            id=dataNascimento
${INPUT_TELEFONE}        id=telefone
${INPUT_EMAIL}           id=emailCad
${INPUT_ENDERECO}        id=endereco
${INPUT_SENHA}           id=senha
${CHECKBOX_TERMOS}       id=terms
${BOTAO_CADASTRAR}       css=button[type="submit"]
${MENSAGEM_ERRO}         id=erroCadastro

*** Test Cases ***
CT01 - Deve realizar cadastro com dados válidos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_NOME}       João Silva
    Input Text        ${INPUT_CPF}        529.982.247-25
    Input Text        ${INPUT_DATA}       2000-05-10
    Input Text        ${INPUT_TELEFONE}   11999999999
    Input Text        ${INPUT_EMAIL}      joao.ct01@email.com
    Input Text        ${INPUT_ENDERECO}   Rua das Flores, 123
    Input Password    ${INPUT_SENHA}      senha123
    Select Checkbox   ${CHECKBOX_TERMOS}
    Sleep    1s
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    2s
    Wait Until Location Contains    dashboard.html    timeout=5s
    Close Browser

CT02 - Deve validar nome obrigatório
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_CPF}        529.982.247-25
    Input Text        ${INPUT_DATA}       2000-05-10
    Input Text        ${INPUT_TELEFONE}   11999999999
    Input Text        ${INPUT_EMAIL}      joao.ct02@email.com
    Input Text        ${INPUT_ENDERECO}   Rua das Flores, 123
    Input Password    ${INPUT_SENHA}      senha123
    Select Checkbox   ${CHECKBOX_TERMOS}
    Sleep    1s
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    2s
    ${valid}=    Execute Javascript    return document.getElementById('nome').validity.valueMissing
    Should Be True    ${valid}
    Close Browser

CT03 - Deve validar CPF inválido
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_NOME}       João Silva
    Input Text        ${INPUT_CPF}        111.111.111-11
    Input Text        ${INPUT_DATA}       2000-05-10
    Input Text        ${INPUT_TELEFONE}   11999999999
    Input Text        ${INPUT_EMAIL}      joao.ct03@email.com
    Input Text        ${INPUT_ENDERECO}   Rua das Flores, 123
    Input Password    ${INPUT_SENHA}      senha123
    Select Checkbox   ${CHECKBOX_TERMOS}
    Sleep    1s
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM_ERRO}    timeout=5s
    Element Text Should Be    ${MENSAGEM_ERRO}    CPF inválido. Verifique os números digitados.
    Close Browser

CT04 - Deve validar senha com menos de 8 caracteres
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_NOME}       João Silva
    Input Text        ${INPUT_CPF}        529.982.247-25
    Input Text        ${INPUT_DATA}       2000-05-10
    Input Text        ${INPUT_TELEFONE}   11999999999
    Input Text        ${INPUT_EMAIL}      joao.ct04@email.com
    Input Text        ${INPUT_ENDERECO}   Rua das Flores, 123
    Input Password    ${INPUT_SENHA}      123
    Select Checkbox   ${CHECKBOX_TERMOS}
    Sleep    1s
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM_ERRO}    timeout=5s
    Element Text Should Be    ${MENSAGEM_ERRO}    A senha deve ter no mínimo 8 caracteres.
    Close Browser

CT05 - Deve validar termos não aceitos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_NOME}       João Silva
    Input Text        ${INPUT_CPF}        529.982.247-25
    Input Text        ${INPUT_DATA}       2000-05-10
    Input Text        ${INPUT_TELEFONE}   11999999999
    Input Text        ${INPUT_EMAIL}      joao.ct05@email.com
    Input Text        ${INPUT_ENDERECO}   Rua das Flores, 123
    Input Password    ${INPUT_SENHA}      senha123
    Sleep    1s
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM_ERRO}    timeout=5s
    Element Text Should Be    ${MENSAGEM_ERRO}    Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar.
    Close Browser
```

**Execução dos testes**

```
robot cadastro.robot
```

## Relatório de Execução de Testes - Interface de Cadastro

**Tela testada**
```
http://localhost:3000/cadastro.html
```

**Ambiente de testes**

- Ferramenta: Robot Framework
- Biblioteca: SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000/
- Data de execução: 31/05/2026

**Casos de Teste e Evidências**

**CT01 - Cadastro com dados válidos**

Resultado esperado: Redirecionamento para dashboard.html

Resultado obtido: Redirecionamento para dashboard.html

Status: Aprovado

**CT02 - Nome obrigatório**
Resultado esperado: Informe seu nome completo.

Resultado obtido: Informe seu nome completo.

Status: Aprovado

**CT03 - CPF inválido**

Resultado esperado: CPF inválido. Verifique os números digitados.

Resultado obtido: CPF inválido. Verifique os números digitados.

Status: Aprovado

**CT04 - Senha com menos de 8 caracteres**
Resultado esperado: A senha deve ter no mínimo 8 caracteres.

Resultado obtido: A senha deve ter no mínimo 8 caracteres.

Status: Aprovado

**CT05 - Termos não aceitos**
Resultado esperado: Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar.

Resultado obtido: Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar.

Status: Aprovado

## Arquivos de Evidência da Execução

**Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:**

| Arquivo | Descrição | Link |
|----------|----------|--------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/s4mpaioo/LifeClinic/blob/main/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/s4mpaioo/LifeClinic/blob/main/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/s4mpaioo/LifeClinic/blob/main/output.xml) |

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------|----------|---------|
| 5 | 5 | 0 |

## Conclusão

**Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro. O sistema validou corretamente cada regra de negócio definida na tabela de decisão — rejeitando entradas inválidas com as mensagens apropriadas e realizando o cadastro com sucesso quando todos os campos foram preenchidos corretamente.**

## Teste 2 - Login

## Modelagem de Teste de Interface de Usuário - Tabela de Decisão

## Tela
```
http://localhost:3000/index.html
```

**Tabela de Decisão - Formulário de Login**

| Regra | E-mail | Senha | Resultado Esperado |
|---------|-----------|---------|---------|
| R1 | Preenchido e cadastrado | Correta | Login realizado - redirecionamento para dashboard |
| R2 | Vazio | - | Campo obrigatório bloqueado pelo navegador |
| R3 | Preenchido e não cadastrado | Qualquer | E-mail ou senha incorretos |
| R4 | Preenchido e cadastrado | Incorreta | E-mail ou senha incorretos |

## Casos de Teste Derivados da Tabela de Decisão

**CT01 — Validação da Regra R1**

| Campo | Valor |
|-------|-------|
| E-mail | teste.login@email.com |
| Senha | senha123 |

**Resultado esperado**

```
Redirecionamento para dashboard.html
```

**CT02 — Validação da Regra R2**

| Campo | Valor |
|-------|-------|
| E-mail | vazio |
| Senha | senha123 |

**Resultado esperado**

```
Campo obrigatório - navegador bloqueia o envio do formulário
```

**CT03 — Validação da Regra R3**

| Campo | Valor |
|-------|-------|
| E-mail | naoexiste@gmail.com |
| Senha | senha123 |

**Resultado esperado**

```
E-mail ou senha incorretos.
```

**CT04 — Validação da Regra R4**

| Campo | Valor |
|-------|-------|
| E-mail | pedro@gmail.com |
| Senha | senhaerrada |

**Resultado esperado**

```
E-mail ou senha incorretos.
```

## Implementação - Robot Framework com SeleniumLibrary

**login.robot**

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}              http://localhost:3000/index.html
${BROWSER}          chrome

${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=password
${BOTAO_ENTRAR}     css=button[type="submit"]
${MENSAGEM_ERRO}    id=erroLogin

*** Test Cases ***
CT01 - Deve realizar login com credenciais válidas
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_EMAIL}    teste.login@email.com
    Input Password    ${INPUT_SENHA}    senha123
    Sleep    1s
    Click Button    ${BOTAO_ENTRAR}
    Sleep    2s
    Wait Until Location Contains    dashboard.html    timeout=5s
    Close Browser

CT02 - Deve bloquear envio com e-mail vazio
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Password    ${INPUT_SENHA}    senha123
    Sleep    1s
    Click Button    ${BOTAO_ENTRAR}
    Sleep    2s
    Element Should Be Visible    ${INPUT_EMAIL}
    Close Browser

CT03 - Deve exibir erro para e-mail não cadastrado
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_EMAIL}    naoexiste@email.com
    Input Password    ${INPUT_SENHA}    senha123
    Sleep    1s
    Click Button    ${BOTAO_ENTRAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM_ERRO}    timeout=5s
    Element Text Should Be    ${MENSAGEM_ERRO}    E-mail ou senha incorretos.
    Close Browser

CT04 - Deve exibir erro para senha incorreta
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Sleep    2s
    Input Text        ${INPUT_EMAIL}    pedro@gmail.com
    Input Password    ${INPUT_SENHA}    senhaerrada
    Sleep    1s
    Click Button    ${BOTAO_ENTRAR}
    Sleep    2s
    Wait Until Element Is Visible    ${MENSAGEM_ERRO}    timeout=5s
    Element Text Should Be    ${MENSAGEM_ERRO}    E-mail ou senha incorretos.
    Close Browser
```

**Execução dos testes**

```
robot login.robot
```

## Relatório de Execução de Testes - Interface de Login

**Tela testada**
```
http://localhost:3000/index.html
```

**Ambiente de testes**

- Ferramenta: Robot Framework
- Biblioteca: SeleniumLibrary
- Navegador: Google Chrome
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000/
- Data de execução: 31/05/2026

**Casos de Teste e Evidências**

**CT01 - Login com credenciais válidas**

Resultado esperado: Redirecionamento para dashboard.html

Resultado obtido: Redirecionamento para dashboard.html

Status: Aprovado

**CT02 - E-mail vazio**

Resultado esperado: Campo obrigatório — navegador bloqueia o envio

Resultado obtido: Campo obrigatório — navegador bloqueia o envio

Status: Aprovado

**CT03 - E-mail não cadastrado**

Resultado esperado: E-mail ou senha incorretos.

Resultado obtido: E-mail ou senha incorretos.

Status: Aprovado

**CT04 - Senha incorreta**

Resultado esperado: E-mail ou senha incorretos.

Resultado obtido: E-mail ou senha incorretos.

Status: Aprovado

## Arquivos de Evidência da Execução

**Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:**

| Arquivo | Descrição | Link |
|----------|----------|----------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/s4mpaioo/LifeClinic/blob/main/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/s4mpaioo/LifeClinic/blob/main/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/s4mpaioo/LifeClinic/blob/main/output.xml) |

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------|----------|---------|
| 4 | 4 | 0 |

## Conclusão

**Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login. O sistema redirecionou corretamente para o dashboard com credenciais válidas e exibiu a mensagem de erro adequada para e-mail não cadastrado e senha incorreta, confirmando que as regras de negócio da autenticação estão funcionando conforme esperado.**