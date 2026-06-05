# Apresentação — LifeClinic

## 1. Objetivo Geral

O **LifeClinic** é um sistema de gestão para clínicas de saúde que auxilia na organização do atendimento médico, permitindo o cadastro de pacientes, agendamento de consultas, registro de prontuários clínicos e acompanhamento de tratamentos médicos.

O sistema também tem como objetivo auxiliar pacientes no acompanhamento de sua saúde por meio de lembretes de consultas e notificações para o uso correto de medicamentos, contribuindo para a melhoria da organização do atendimento e da adesão aos tratamentos.

> Fonte: [Objetivo Geral](https://github.com/s4mpaioo/LifeClinic/wiki/Objetivo%E2%80%90geral)

---

## 2. Objetivos Específicos

1. Permitir o cadastro e gerenciamento de pacientes.
2. Realizar o agendamento de consultas médicas, incluindo cancelamento e remarcação.
3. Enviar notificações para lembrar os pacientes de tomar seus medicamentos, cadastrados com horários e frequência semanal.

> Fonte: [Objetivos Específicos](https://github.com/s4mpaioo/LifeClinic/wiki/Objetivos%E2%80%90espec%C3%ADficos)

---

## 3. Regra de Negócio

**Rdn4 – Horário**

Um médico não pode possuir duas consultas marcadas no mesmo horário.

> Fonte: [Regras de Negócio](https://github.com/s4mpaioo/LifeClinic/wiki/Regras-de-neg%C3%B3cio)

---

## 4. História de Usuário

### Persona — Paciente

Um paciente de uma clínica médica que precisa agendar sua consulta com antecedência para garantir atendimento no horário disponível e receber o cuidado médico necessário.

### HdU3 — Agendamento de Consulta

Como **paciente**, quero agendar minha consulta escolhendo data e horário disponíveis, para garantir atendimento sem conflito de agenda.

**Critério de Aceite:** O sistema deve confirmar o agendamento sem gerar conflito com outros horários já marcados.

> Fonte: [Histórias de Usuário](https://github.com/s4mpaioo/LifeClinic/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio)

---

## 5. Requisitos Funcionais

### RF2 – Agendamento de Consulta

| Campo | Valor |
|---|---|
| **Classificação** | Funcional |
| **Referências** | Rdn3, Rdn4, Rdn9, HdU2 |
| **Descrição** | O sistema deve permitir o agendamento de consultas entre pacientes e médicos. |

**Critério de Aceitação:**

```
Dado que exista um paciente cadastrado
E um médico disponível
Quando a recepcionista selecionar data e horário disponíveis
Então o sistema deve registrar a consulta na agenda
```

> Fonte: [Requisitos Funcionais](https://github.com/s4mpaioo/LifeClinic/wiki/Requisitos-Funcionais)

---

## 6. Plano de Qualidade

### Atributo: Usabilidade

| Campo | Descrição |
|---|---|
| **Meta** | Usuários realizam tarefas básicas em até 3 min; ≥ 90% sem ajuda; < 10% de erros |
| **Métricas** | Tempo de conclusão · Taxa de sucesso sem ajuda · Taxa de erros |
| **Metodologia de Validação** | Testes com recepcionistas e médicos + questionários de usabilidade pós-tarefa |

> Fonte: [Plano de Qualidade](https://github.com/s4mpaioo/LifeClinic/wiki/Plano-de-qualidade)

---

## 7. FMEA — Análise e Controle de Risco de Produto

**Escala:** Severidade (S) · Ocorrência (O) · Detecção (D) · **RPN = S × O × D**

### Tabela FMEA

| ID | Função | Modo de Falha | Efeito | S | O | D | RPN | Ação Recomendada |
|---|---|---|---|---|---|---|---|---|
| F8 | Agendar consulta em horário disponível | Consulta criada em horário ocupado | Conflito de agenda | 9 | 5 | 5 | **225** | Teste de conflito |
| F21 | Enviar lembrete automático de consulta | Lembrete não enviado | Falta do paciente | 8 | 5 | 6 | **240** | Teste de notificação |
| F29 | Restringir acesso conforme perfil | Usuário acessa dados indevidos | Violação de privacidade | 10 | 3 | 7 | **210** | Teste de autorização |
| F14 | Associar prontuário ao paciente correto | Dados de outro paciente exibidos | Risco clínico grave | 10 | 3 | 6 | **180** | Teste de vínculo |

> Tabela completa em: [Análise e Controle de Risco de Produto](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto)

### Matriz FMEA (Classificação por RPN)

| Classificação | Faixa de RPN | Falhas |
|---|---|---|
| Alto | ≥ 180 | F8 (225), F21 (240), F24 (192), F29 (210), F13, F14, F25, F28 (180) |
| Médio | 120 – 179 | F2, F3, F4, F5, F9, F12, F15, F17, F18, F20, F23, F26, F27, F30 |
| Baixo | < 120 | F1, F6, F7, F10, F11, F19, F22 |

### Modo de Falha Selecionado — F8

| Campo | Valor |
|---|---|
| **ID** | F8 |
| **Função** | Agendar consulta em horário disponível |
| **Modo de Falha** | Consulta criada em horário ocupado |
| **Efeito** | Conflito de agenda |
| **Causa** | Regra de agenda falha |
| **S / O / D** | 9 / 5 / 5 |
| **RPN** | **225** (maior RPN da tabela) |

### Teste/Ação de Controle — TC8

| Teste | Descrição | Falha Controlada |
|---|---|---|
| TC8 | Tentar agendar horário ocupado e validar que o sistema bloqueia o conflito | F8 |

> Fonte: [Análise e Controle de Risco de Produto](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto)

---

## 8. Modelagem

### 8.1 Partição de Equivalência (PE)

Técnica que divide os dados de entrada em grupos onde o sistema se comporta da mesma forma, testando um representante de cada grupo.

**Funcionalidade: Agendamento de Consulta**

| ID | Tipo | Entrada | Classe | Resultado Esperado |
|---|---|---|---|---|
| PE05 | Aceite | Horário livre | Válida | Consulta criada |
| PE06 | Falha | Horário ocupado | Inválida | Sistema bloqueia |

> Fonte: [Partição de Equivalência](https://github.com/s4mpaioo/LifeClinic/wiki/Parti%C3%A7%C3%A3o-de-Equival%C3%AAncia)

---

### 8.2 Análise de Valor de Borda (BVA)

Técnica que testa os valores nos limites das partições, onde erros costumam aparecer com mais frequência.

**Campo: Hora — Limites: 08:00 (mín) | 18:00 (máx)**

| ID | Tipo | Valor Testado | Resultado Esperado |
|---|---|---|---|
| VB07 | Aceite | 08:00 | Permitido |
| VB08 | Falha | 07:59 | Bloqueado |
| VB09 | Aceite | 18:00 | Permitido |
| VB10 | Falha | 18:01 | Bloqueado |

> Fonte: [Análise de Valor de Borda](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-de-Valor-de-Borda)

---

### 8.3 Tabela de Decisão (TD)

Técnica que modela situações onde o resultado depende de uma combinação de condições.

**Regra: Agendamento de Consulta**

| Horário livre | Data futura | Resultado |
|---|---|---|
| Sim | Sim | Agendar |
| Não | Sim | Negar |
| Sim | Não | Negar |
| Não | Não | Negar |

**Casos derivados:**

| ID | Tipo | Condição | Resultado Esperado |
|---|---|---|---|
| TD05 | Aceite | Horário livre + data futura | Consulta criada |
| TD06 | Falha | Horário ocupado + data futura | Rejeitar |
| TD07 | Falha | Horário livre + data passada | Rejeitar |
| TD08 | Falha | Horário ocupado + data passada | Rejeitar |

> Fonte: [Tabela de Decisão](https://github.com/s4mpaioo/LifeClinic/wiki/Tabela-de-Decis%C3%A3o)

---

## 9. Testes Práticos

### 9.1 Teste de API — Cadastro de Paciente

**Endpoint:** `POST /api/auth/cadastro`

#### Modelagem — Partição de Equivalência (campo CPF)

| Partição | Descrição | Resultado Esperado |
|---|---|---|
| P1 | CPF em formato inválido | 400 – CPF inválido |
| P2 | CPF com dígitos repetidos (ex: 111.111.111-11) | 400 – CPF inválido |
| P3 | CPF com dígitos verificadores incorretos | 400 – CPF inválido |
| P4 | CPF válido (algoritmo Receita Federal) | 201 – Cadastro realizado com sucesso |

#### Implementação — Postman (CT04 — CPF válido)

**Request:**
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

**Script de teste:**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Cadastro realizado com sucesso!");
});
```

#### Resultado

| Total | Aprovados | Reprovados | Data |
|---|---|---|---|
| 4 | 4 | 0 | 31/05/2026 |

Todos os casos apresentaram conformidade. O sistema rejeitou corretamente as três partições inválidas de CPF e realizou o cadastro com sucesso na partição válida.

> Fonte: [Teste de API – CADASTRO USUARIO – MEDICAMENTOS – LOGIN – PEDRO](https://github.com/s4mpaioo/LifeClinic/wiki/Teste-de-API-%E2%80%90-CADASTRO-USUARIO-%E2%80%90-MEDICAMENTOS-%E2%80%90-LOGIN-%E2%80%90-PEDRO)

---

### 9.2 Teste de Interface — Tela de Cadastro

**URL:** `http://localhost:3000/cadastro.html`

#### Modelagem — Tabela de Decisão (formulário de cadastro)

| Regra | Condição | Resultado Esperado |
|---|---|---|
| R1 | Todos os campos válidos + termos marcados | Cadastro realizado com sucesso |
| R2 | Nome vazio | Informe seu nome completo |
| R3 | CPF inválido | CPF inválido. Verifique os números digitados. |
| R4 | Senha com menos de 8 caracteres | A senha deve ter no mínimo 8 caracteres |
| R5 | Termos não aceitos | Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar |

#### Implementação — Robot Framework com SeleniumLibrary (CT03 — CPF inválido)

```robot
CT03 - Deve validar CPF inválido
    Open Browser    http://localhost:3000/cadastro.html    chrome
    Maximize Browser Window
    Sleep    2s
    Input Text        id=nome       João Silva
    Input Text        id=cpf        111.111.111-11
    Input Text        id=dataNascimento    2000-05-10
    Input Text        id=telefone   11999999999
    Input Text        id=emailCad   joao.ct03@email.com
    Input Password    id=senha      senha123
    Select Checkbox   id=terms
    Click Button      css=button[type="submit"]
    Sleep    2s
    Wait Until Element Is Visible    id=erroCadastro    timeout=5s
    Element Text Should Be    id=erroCadastro
    ...    CPF inválido. Verifique os números digitados.
    Close Browser
```

**Execução:** `robot cadastro.robot`

#### Resultado

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 – Cadastro com dados válidos | Cadastro realizado com sucesso | Cadastro realizado com sucesso | Aprovado |
| CT02 – Nome obrigatório | Informe seu nome completo | Informe seu nome completo | Aprovado |
| CT03 – CPF inválido | CPF inválido. Verifique os números digitados. | CPF inválido. Verifique os números digitados. | Aprovado |
| CT04 – Senha < 8 caracteres | A senha deve ter no mínimo 8 caracteres. | A senha deve ter no mínimo 8 caracteres. | Aprovado |
| CT05 – Termos não aceitos | Você precisa aceitar os Termos de Uso... | Você precisa aceitar os Termos de Uso... | Aprovado |

| Total | Aprovados | Reprovados | Data |
|---|---|---|---|
| 5 | 5 | 0 | 31/05/2026 |

Os testes automatizados com Robot Framework e SeleniumLibrary apresentaram conformidade total com o comportamento esperado da tela de cadastro.

> Fonte: [Teste de API – CADASTRO USUARIO – MEDICAMENTOS – LOGIN – PEDRO](https://github.com/s4mpaioo/LifeClinic/wiki/Teste-de-API-%E2%80%90-CADASTRO-USUARIO-%E2%80%90-MEDICAMENTOS-%E2%80%90-LOGIN-%E2%80%90-PEDRO)