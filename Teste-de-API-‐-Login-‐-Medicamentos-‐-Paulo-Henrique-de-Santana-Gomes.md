# Primeiro teste de API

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
- Data de execução: 12/06/2026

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

---

# Teste de interface 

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
