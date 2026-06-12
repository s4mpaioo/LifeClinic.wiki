# Primeiro teste de API

## Modelagem de teste de API - Particionamento de Equivalência

Endpoint

```
POST /api/auth/login
```

Partições de Equivalência - Login de Usuário

| Índice | Partição | Descrição | Resultado Esperado |
| ------ | -------- | --------- | ------------------ |
| P1 | E-mail não preenchido | Campo e-mail enviado vazio na requisição | Erro: e-mail e senha são obrigatórios |
| P2 | Senha não preenchida | Campo senha enviado vazio na requisição | Erro: e-mail e senha são obrigatórios |
| P3 | E-mail não cadastrado | E-mail válido que não existe no sistema | Erro: e-mail ou senha incorretos |
| P4 | Senha incorreta | E-mail cadastrado com senha errada | Erro: e-mail ou senha incorretos |
| P5 | Credenciais válidas | E-mail e senha corretos de usuário cadastrado | Login realizado com sucesso |

---

### Casos de teste

**CT01 - Partição P1: E-mail não preenchido**

```json
{
  "email": "",
  "senha": "senha123"
}
```

**Resultado esperado**

```
400 - E-mail e senha são obrigatórios
```

---

**CT02 - Partição P2: Senha não preenchida**

```json
{
  "email": "usuario@email.com",
  "senha": ""
}
```

**Resultado esperado**

```
400 - E-mail e senha são obrigatórios
```

---

**CT03 - Partição P3: E-mail não cadastrado**

```json
{
  "email": "naoexiste@email.com",
  "senha": "senha123"
}
```

**Resultado esperado**

```
401 - E-mail ou senha incorretos
```

---

**CT04 - Partição P4: Senha incorreta**

```json
{
  "email": "fernanda.novo@email.com",
  "senha": "senhaerrada"
}
```

**Resultado esperado**

```
401 - E-mail ou senha incorretos
```

---

**CT05 - Partição P5: Credenciais válidas**

```json
{
  "email": "fernanda.novo@email.com",
  "senha": "senha123"
}
```

**Resultado esperado**

```
200 - Login realizado com sucesso
```

---

## Documentação Endpoint

Endpoint

```
POST /api/auth/login
```

**Descrição**

Responsável pela autenticação de pacientes cadastrados no sistema. Retorna um token JWT em caso de sucesso.

**Requisição**

**Headers**

```
Content-Type application/json
```

**Body**

```json
{
  "email": "string",
  "senha": "string"
}
```

**Respostas**

**200 - Login realizado com sucesso**

```json
{
  "message": "Login realizado com sucesso!",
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
{ "error": "E-mail e senha são obrigatórios." }
```

**401 - Credenciais inválidas**

```json
{ "error": "E-mail ou senha incorretos." }
```

## Implementação no Postman

```
POST http://localhost:3000/api/auth/login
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
  "email": "",
  "senha": "senha123"
}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("E-mail e senha são obrigatórios.");
});
```

**Caso de Teste 02 - Senha não preenchida**

**Body (Request)**

```json
{
  "email": "usuario@email.com",
  "senha": ""
}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("E-mail e senha são obrigatórios.");
});
```

**Caso de Teste 03 - E-mail não cadastrado**

**Body (Request)**

```json
{
  "email": "naoexiste@email.com",
  "senha": "senha123"
}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("E-mail ou senha incorretos.");
});
```

**Caso de Teste 04 - Senha incorreta**

**Body (Request)**

```json
{
  "email": "fernanda.novo@email.com",
  "senha": "senhaerrada"
}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("E-mail ou senha incorretos.");
});
```

**Caso de Teste 05 - Credenciais válidas**

**Body (Request)**

```json
{
  "email": "fernanda.novo@email.com",
  "senha": "senha123"
}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Login realizado com sucesso!");
});
pm.test("Token JWT retornado", function () {
    var json = pm.response.json();
    pm.expect(json.token).to.be.a("string");
});
```

## Relatório de Execução de Testes — API de Login

**Endpoint testado**

```
POST /api/auth/login
```

**Ambiente de testes**

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 11/06/2026

**Casos de Teste e Evidências**

**CT01 - E-mail não preenchido**

**Resultado esperado:** 400 - E-mail e senha são obrigatórios

**Resultado obtido:** 400 - E-mail e senha são obrigatórios

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "E-mail e senha são obrigatórios." }
```

**CT02 - Senha não preenchida**

**Resultado esperado:** 400 - E-mail e senha são obrigatórios

**Resultado obtido:** 400 - E-mail e senha são obrigatórios

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "E-mail e senha são obrigatórios." }
```

**CT03 - E-mail não cadastrado**

**Resultado esperado:** 401 - E-mail ou senha incorretos

**Resultado obtido:** 401 - E-mail ou senha incorretos

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "E-mail ou senha incorretos." }
```

**CT04 - Senha incorreta**

**Resultado esperado:** 401 - E-mail ou senha incorretos

**Resultado obtido:** 401 - E-mail ou senha incorretos

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "E-mail ou senha incorretos." }
```

**CT05 - Credenciais válidas**

**Resultado esperado:** 200 - Login realizado com sucesso

**Resultado obtido:** 200 - Login realizado com sucesso

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{
  "message": "Login realizado com sucesso!",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": "a1b2c3d4",
    "nome": "Fernanda Lima",
    "email": "fernanda.novo@email.com",
    "perfil": "paciente"
  }
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 5               | 5         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou corretamente tentativas de login com e-mail ou senha ausentes, retornou erro adequado para credenciais inválidas — tanto e-mail não cadastrado quanto senha incorreta — e realizou o login com sucesso quando as credenciais eram válidas, retornando o token JWT.

---

# Segundo teste de API

## Modelagem de teste de API - Particionamento de Equivalência

Endpoint

```
DELETE /api/medicamentos/:id
```

Partições de Equivalência - Remoção de Medicamento

| Índice | Partição | Descrição | Resultado Esperado |
| ------ | -------- | --------- | ------------------ |
| P1 | Medicamento inexistente | ID inválido ou não cadastrado | Erro: medicamento não encontrado |
| P2 | Medicamento de outro paciente | ID válido mas pertence a outro usuário | Erro: acesso negado |
| P3 | Medicamento válido | ID válido pertencente ao paciente autenticado | Medicamento removido com sucesso |

---

### Casos de teste

**CT01 - Partição P1: Medicamento inexistente**

URL: `DELETE /api/medicamentos/id-inexistente`

**Resultado esperado**

```
404 - Medicamento não encontrado
```

---

**CT02 - Partição P2: Medicamento de outro paciente**

Pré-condição: usar ID de um medicamento cadastrado por outro paciente.

URL: `DELETE /api/medicamentos/{{medicamentoOutroPaciente}}`

**Resultado esperado**

```
403 - Acesso negado
```

---

**CT03 - Partição P3: Medicamento válido**

Pré-condição: usar ID de um medicamento cadastrado pelo próprio paciente autenticado.

URL: `DELETE /api/medicamentos/{{medicamentoId}}`

**Resultado esperado**

```
200 - Medicamento removido
```

---

## Documentação Endpoint

Endpoint

```
DELETE /api/medicamentos/:id
```

**Descrição**

Responsável pela remoção de um medicamento cadastrado pelo paciente autenticado.

**Requisição**

| Headers | Value |
| ------- | ----- |
| Authorization | Bearer `{token}` |

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
| --------- | ---- | --------- |
| id | string | ID do medicamento a remover |

**Respostas**

**200 - Medicamento removido com sucesso**

```json
{
  "message": "Medicamento removido."
}
```

**403 - Acesso negado**

```json
{ "error": "Acesso negado." }
```

**404 - Medicamento não encontrado**

```json
{ "error": "Medicamento não encontrado." }
```

**401 - Token não fornecido**

```json
{ "error": "Token não fornecido." }
```

## Implementação no Postman

```
DELETE http://localhost:3000/api/medicamentos/{{medicamentoId}}
```

| Key | Value |
| --- | ----- |
| Authorization | Bearer `{{token}}` |

**Autenticação**

Necessário token JWT obtido via `POST /api/auth/login`. Salvar o token na variável `{{token}}` nas variáveis de ambiente do Postman.

> **Pré-requisito:** Para CT02, cadastrar um medicamento com outro usuário e salvar o ID na variável `{{medicamentoOutroPaciente}}`. Para CT03, cadastrar um medicamento com o paciente autenticado e salvar o ID na variável `{{medicamentoId}}`.

**Caso de Teste 01 - Medicamento inexistente**

URL: `DELETE http://localhost:3000/api/medicamentos/id-inexistente`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Mensagem de medicamento não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Medicamento não encontrado.");
});
```

**Caso de Teste 02 - Medicamento de outro paciente**

URL: `DELETE http://localhost:3000/api/medicamentos/{{medicamentoOutroPaciente}}`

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

**Caso de Teste 03 - Medicamento válido**

URL: `DELETE http://localhost:3000/api/medicamentos/{{medicamentoId}}`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de remoção", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Medicamento removido.");
});
```

## Relatório de Execução de Testes — API de Remoção de Medicamento

**Endpoint testado**

```
DELETE /api/medicamentos/:id
```

**Ambiente de testes**

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: http://localhost:3000
- Data de execução: 11/06/2026

**Casos de Teste e Evidências**

**CT01 - Medicamento inexistente**

**Resultado esperado:** 404 - Medicamento não encontrado

**Resultado obtido:** 404 - Medicamento não encontrado

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "Medicamento não encontrado." }
```

**CT02 - Medicamento de outro paciente**

**Resultado esperado:** 403 - Acesso negado

**Resultado obtido:** 403 - Acesso negado

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "error": "Acesso negado." }
```

**CT03 - Medicamento válido**

**Resultado esperado:** 200 - Medicamento removido

**Resultado obtido:** 200 - Medicamento removido

**Status:** Aprovado

**Evidência (Response Body - Postman)**

```json
{ "message": "Medicamento removido." }
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O sistema rejeitou corretamente tentativas de remoção para medicamentos inexistentes e medicamentos pertencentes a outro paciente, e removeu com sucesso o medicamento quando o ID era válido e pertencia ao paciente autenticado.
