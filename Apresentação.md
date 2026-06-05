<html><head></head><body><h1>Roteiro de Apresentação — LifeClinic</h1>
<hr>
<h2>1. Objetivo Geral</h2>
<p>O <strong>LifeClinic</strong> é um sistema de gestão para clínicas de saúde que auxilia na organização do atendimento médico, permitindo o cadastro de pacientes, agendamento de consultas, registro de prontuários clínicos e acompanhamento de tratamentos médicos.</p>
<p>O sistema também tem como objetivo auxiliar pacientes no acompanhamento de sua saúde por meio de lembretes de consultas e notificações para o uso correto de medicamentos, contribuindo para a melhoria da organização do atendimento e da adesão aos tratamentos.</p>
<blockquote>
<p><strong>Fonte:</strong> <a href="https://github.com/s4mpaioo/LifeClinic/wiki/Objetivo%E2%80%90geral">Objetivo Geral</a></p>
</blockquote>
<hr>
<h2>2. Objetivos Específicos</h2>
<p>Foram selecionados 3 objetivos específicos para apresentação:</p>
<ol>
<li>Permitir o cadastro e gerenciamento de pacientes.</li>
<li>Realizar o agendamento de consultas médicas, incluindo cancelamento e remarcação.</li>
<li>Enviar notificações para lembrar os pacientes de tomar seus medicamentos, cadastrados com horários e frequência semanal.</li>
</ol>
<blockquote>
<p><strong>Fonte:</strong> <a href="https://github.com/s4mpaioo/LifeClinic/wiki/Objetivos%E2%80%90espec%C3%ADficos">Objetivos Específicos</a></p>
</blockquote>
<hr>
<h2>3. Regras de Negócio</h2>
<p><strong>Rdn4 – Horário</strong></p>
<p>Um médico não pode possuir duas consultas marcadas no mesmo horário.</p>
<blockquote>
<p><strong>Fonte:</strong> <a href="https://github.com/s4mpaioo/LifeClinic/wiki/Regras-de-neg%C3%B3cio">Regras de Negócio</a></p>
</blockquote>
<hr>
<h2>4. História de Usuário</h2>
<h3>Persona — Paciente</h3>
<p>Um paciente de uma clínica médica que precisa agendar sua consulta com antecedência para garantir atendimento no horário disponível e receber o cuidado médico necessário.</p>
<h3>HdU3 — Paciente</h3>
<p>Um paciente de uma clínica médica precisa agendar sua consulta com antecedência para garantir atendimento no horário disponível e receber o cuidado médico necessário.</p>
<p><strong>Critério de Aceite:</strong>
O paciente deve conseguir agendar uma consulta escolhendo data e horário disponíveis, e o sistema deve confirmar o agendamento sem gerar conflito com outros horários já marcados.</p>
<blockquote>
<p><strong>Fonte:</strong> <a href="https://github.com/s4mpaioo/LifeClinic/wiki/Hist%C3%B3rico-de-Usu%C3%A1rio">Histórico de Usuário</a></p>
</blockquote>
<hr>
<h2>5. Requisitos Funcionais</h2>
<h3>RF2 – Agendamento de Consulta</h3>
<p><strong>Classificação:</strong> Funcional</p>
<p><strong>Referências:</strong> Rdn3, Rdn4, Rdn9, HdU2</p>
<p><strong>Descrição:</strong> O sistema deve permitir o agendamento de consultas entre pacientes e médicos.</p>
<p><strong>Critério de Aceitação:</strong></p>
<pre><code>Dado que exista um paciente cadastrado
E um médico disponível
Quando a recepcionista selecionar data e horário disponíveis
Então o sistema deve registrar a consulta na agenda
</code></pre>
<blockquote>
<p><strong>Fonte:</strong> <a href="https://github.com/s4mpaioo/LifeClinic/wiki/Requisitos-Funcionais">Requisitos Funcionais</a></p>
</blockquote>
<hr>
<h2>6. Plano de Qualidade</h2>
<h3>Atributo selecionado: Usabilidade</h3>
<p><strong>Meta:</strong></p>
<ul>
<li>Usuários devem conseguir realizar tarefas básicas (cadastro de pacientes e consulta de informações) em até 3 minutos.</li>
<li>Durante os testes, pelo menos 90% das tarefas devem ser concluídas sem necessidade de ajuda.</li>
<li>A quantidade de erros cometidos durante as tarefas principais deve ser inferior a 10%.</li>
</ul>
<p><strong>Métrica:</strong></p>
<ul>
<li>Tempo de conclusão das tarefas.</li>
<li>Taxa de sucesso sem ajuda.</li>
<li>Taxa de erros durante as tarefas.</li>
</ul>
<p><strong>Metodologia de Validação:</strong>
Testes de usabilidade realizados com participantes (recepcionistas e médicos), seguidos de questionários de usabilidade para avaliar a experiência do usuário após a execução das tarefas.</p>
<blockquote>
<p><strong>Fonte:</strong> <a href="https://github.com/s4mpaioo/LifeClinic/wiki/Plano-de-qualidade">Plano de Qualidade</a></p>
</blockquote>
<hr>
<h2>7. FMEA — Análise e Controle de Risco de Produto</h2>
<p>A FMEA foi aplicada ao LifeClinic com foco em possíveis falhas de produto relacionadas às funcionalidades do software. O objetivo é identificar modos de falha, seus efeitos, possíveis causas, criticidade e ações de controle baseadas em testes.</p>
<p><strong>Escala utilizada:</strong></p>
<ul>
<li><strong>Severidade (S):</strong> impacto da falha no usuário/sistema</li>
<li><strong>Ocorrência (O):</strong> probabilidade da falha acontecer</li>
<li><strong>Detecção (D):</strong> dificuldade de detectar a falha</li>
<li><strong>RPN = S × O × D</strong></li>
</ul>
<h3>Tabela FMEA (resumo dos principais riscos)</h3>

ID | Função | Modo de Falha | Efeito | S | O | D | RPN | Ação Recomendada
-- | -- | -- | -- | -- | -- | -- | -- | --
F8 | Agendar consulta em horário disponível | Consulta criada em horário ocupado | Conflito de agenda | 9 | 5 | 5 | 225 | Teste de conflito
F21 | Enviar lembrete automático de consulta | Lembrete não enviado | Falta do paciente | 8 | 5 | 6 | 240 | Teste de notificação
F29 | Restringir acesso conforme perfil do usuário | Usuário acessa dados indevidos | Violação de privacidade | 10 | 3 | 7 | 210 | Teste de autorização
F14 | Associar prontuário ao paciente correto | Dados de outro paciente exibidos | Risco clínico grave | 10 | 3 | 6 | 180 | Teste de vínculo


<p>Os testes automatizados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro. O sistema validou corretamente cada regra de negócio definida na tabela de decisão.</p></body></html># Roteiro de Apresentação — LifeClinic

---

## 1. Objetivo Geral

O **LifeClinic** é um sistema de gestão para clínicas de saúde que auxilia na organização do atendimento médico, permitindo o cadastro de pacientes, agendamento de consultas, registro de prontuários clínicos e acompanhamento de tratamentos médicos.

O sistema também tem como objetivo auxiliar pacientes no acompanhamento de sua saúde por meio de lembretes de consultas e notificações para o uso correto de medicamentos, contribuindo para a melhoria da organização do atendimento e da adesão aos tratamentos.

> **Fonte:** [[Objetivo Geral](https://github.com/s4mpaioo/LifeClinic/wiki/Objetivo%E2%80%90geral)](https://github.com/s4mpaioo/LifeClinic/wiki/Objetivo%E2%80%90geral)

---

## 2. Objetivos Específicos

Foram selecionados 3 objetivos específicos para apresentação:

1. Permitir o cadastro e gerenciamento de pacientes.
2. Realizar o agendamento de consultas médicas, incluindo cancelamento e remarcação.
3. Enviar notificações para lembrar os pacientes de tomar seus medicamentos, cadastrados com horários e frequência semanal.

> **Fonte:** [[Objetivos Específicos](https://github.com/s4mpaioo/LifeClinic/wiki/Objetivos%E2%80%90espec%C3%ADficos)](https://github.com/s4mpaioo/LifeClinic/wiki/Objetivos%E2%80%90espec%C3%ADficos)

---

## 3. Regras de Negócio

**Rdn4 – Horário**

Um médico não pode possuir duas consultas marcadas no mesmo horário.

> **Fonte:** [[Regras de Negócio](https://github.com/s4mpaioo/LifeClinic/wiki/Regras-de-neg%C3%B3cio)](https://github.com/s4mpaioo/LifeClinic/wiki/Regras-de-neg%C3%B3cio)

---

## 4. História de Usuário

### Persona — Paciente

Um paciente de uma clínica médica que precisa agendar sua consulta com antecedência para garantir atendimento no horário disponível e receber o cuidado médico necessário.

### HdU3 — Paciente

Um paciente de uma clínica médica precisa agendar sua consulta com antecedência para garantir atendimento no horário disponível e receber o cuidado médico necessário.

**Critério de Aceite:**
O paciente deve conseguir agendar uma consulta escolhendo data e horário disponíveis, e o sistema deve confirmar o agendamento sem gerar conflito com outros horários já marcados.

> **Fonte:** [[Histórico de Usuário](https://github.com/s4mpaioo/LifeClinic/wiki/Hist%C3%B3rico-de-Usu%C3%A1rio)](https://github.com/s4mpaioo/LifeClinic/wiki/Hist%C3%B3rico-de-Usu%C3%A1rio)

---

## 5. Requisitos Funcionais

### RF2 – Agendamento de Consulta

**Classificação:** Funcional

**Referências:** Rdn3, Rdn4, Rdn9, HdU2

**Descrição:** O sistema deve permitir o agendamento de consultas entre pacientes e médicos.

**Critério de Aceitação:**

```
Dado que exista um paciente cadastrado
E um médico disponível
Quando a recepcionista selecionar data e horário disponíveis
Então o sistema deve registrar a consulta na agenda
```

> **Fonte:** [[Requisitos Funcionais](https://github.com/s4mpaioo/LifeClinic/wiki/Requisitos-Funcionais)](https://github.com/s4mpaioo/LifeClinic/wiki/Requisitos-Funcionais)

---

## 6. Plano de Qualidade

### Atributo selecionado: Usabilidade

**Meta:**
- Usuários devem conseguir realizar tarefas básicas (cadastro de pacientes e consulta de informações) em até 3 minutos.
- Durante os testes, pelo menos 90% das tarefas devem ser concluídas sem necessidade de ajuda.
- A quantidade de erros cometidos durante as tarefas principais deve ser inferior a 10%.

**Métrica:**
- Tempo de conclusão das tarefas.
- Taxa de sucesso sem ajuda.
- Taxa de erros durante as tarefas.

**Metodologia de Validação:**
Testes de usabilidade realizados com participantes (recepcionistas e médicos), seguidos de questionários de usabilidade para avaliar a experiência do usuário após a execução das tarefas.

> **Fonte:** [[Plano de Qualidade](https://github.com/s4mpaioo/LifeClinic/wiki/Plano-de-qualidade)](https://github.com/s4mpaioo/LifeClinic/wiki/Plano-de-qualidade)

---

## 7. FMEA — Análise e Controle de Risco de Produto

A FMEA foi aplicada ao LifeClinic com foco em possíveis falhas de produto relacionadas às funcionalidades do software. O objetivo é identificar modos de falha, seus efeitos, possíveis causas, criticidade e ações de controle baseadas em testes.

**Escala utilizada:**
- **Severidade (S):** impacto da falha no usuário/sistema
- **Ocorrência (O):** probabilidade da falha acontecer
- **Detecção (D):** dificuldade de detectar a falha
- **RPN = S × O × D**

### Tabela FMEA (resumo dos principais riscos)

| ID | Função | Modo de Falha | Efeito | S | O | D | RPN | Ação Recomendada |
|----|--------|---------------|--------|---|---|---|-----|-----------------|
| F8 | Agendar consulta em horário disponível | Consulta criada em horário ocupado | Conflito de agenda | 9 | 5 | 5 | **225** | Teste de conflito |
| F21 | Enviar lembrete automático de consulta | Lembrete não enviado | Falta do paciente | 8 | 5 | 6 | **240** | Teste de notificação |
| F29 | Restringir acesso conforme perfil do usuário | Usuário acessa dados indevidos | Violação de privacidade | 10 | 3 | 7 | **210** | Teste de autorização |
| F14 | Associar prontuário ao paciente correto | Dados de outro paciente exibidos | Risco clínico grave | 10 | 3 | 6 | **180** | Teste de vínculo |

> A tabela completa com 30 modos de falha está disponível na página [[Análise e Controle de Risco de Produto](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto)](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto).

### Matriz FMEA (Severidade × Ocorrência)

| Classificação | RPN | Falhas |
|---------------|-----|--------|
| **Alto** | ≥ 180 | F8 (225), F21 (240), F24 (192), F29 (210), F13, F14, F25, F28 (180) |
| **Médio** | 120 a 179 | F2, F3, F4, F5, F9, F12, F15, F17, F18, F20, F23, F26, F27, F30 |
| **Baixo** | < 120 | F1, F6, F7, F10, F11, F19, F22 |

### Modo de Falha Selecionado — F8

| Campo | Valor |
|-------|-------|
| **ID** | F8 |
| **Função** | Agendar consulta em horário disponível |
| **Modo de Falha** | Consulta criada em horário ocupado |
| **Efeito** | Conflito de agenda |
| **Causa** | Regra de agenda falha |
| **Severidade** | 9 |
| **Ocorrência** | 5 |
| **Detecção** | 5 |
| **RPN** | **225** (maior RPN da tabela) |

### Teste/Ação de Controle — TC8

| Teste | Descrição | Falha Controlada |
|-------|-----------|-----------------|
| TC8 | Tentar agendar horário ocupado e validar que o sistema bloqueia o conflito | F8 |

> **Fonte:** [[Análise e Controle de Risco de Produto](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto)](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto)

---

## 8. Modelagem

### 8.1 Partição de Equivalência (PE)

Técnica que divide os dados de entrada em grupos onde o sistema se comporta da mesma forma, testando um representante de cada grupo.

**Funcionalidade: Agendamento de Consulta**

| ID | Tipo | Funcionalidade | Entrada | Classe | Resultado Esperado |
|----|------|----------------|---------|--------|--------------------|
| PE05 | Aceite | Agendamento | Horário livre | Válida | Consulta criada |
| PE06 | Falha | Agendamento | Horário ocupado | Inválida | Sistema bloqueia |

> **Fonte:** [[Partição de Equivalência](https://github.com/s4mpaioo/LifeClinic/wiki/Parti%C3%A7%C3%A3o-de-Equival%C3%AAncia)](https://github.com/s4mpaioo/LifeClinic/wiki/Parti%C3%A7%C3%A3o-de-Equival%C3%AAncia)

---

### 8.2 Análise de Valor de Borda (BVA)

Técnica que testa os valores nos limites das partições, onde erros costumam aparecer com mais frequência.

**Funcionalidade: Agendamento — campo Hora**

Limites: mínimo válido = **08:00** | máximo válido = **18:00**

| ID | Tipo | Campo | Valor Testado | Resultado Esperado |
|----|------|-------|---------------|--------------------|
| VB07 | Aceite | Hora | 08:00 | Permitido |
| VB08 | Falha | Hora | 07:59 | Bloqueado |
| VB09 | Aceite | Hora | 18:00 | Permitido |
| VB10 | Falha | Hora | 18:01 | Bloqueado |

> **Fonte:** [[Análise de Valor de Borda](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-de-Valor-de-Borda)](https://github.com/s4mpaioo/LifeClinic/wiki/An%C3%A1lise-de-Valor-de-Borda)

---

### 8.3 Tabela de Decisão (TD)

Técnica que modela situações onde o resultado depende de uma combinação de condições, garantindo cobertura de todas as combinações possíveis.

**Regra: Agendamento**

| Horário livre | Data futura | Resultado |
|---------------|-------------|-----------|
| Sim | Sim | Agendar |
| Não | Sim | Negar |
| Sim | Não | Negar |
| Não | Não | Negar |

**Casos derivados:**

| ID | Tipo | Condição | Resultado Esperado |
|----|------|----------|--------------------|
| TD05 | Aceite | Horário livre + data futura | Consulta criada |
| TD06 | Falha | Horário ocupado + data futura | Rejeitar |
| TD07 | Falha | Horário livre + data passada | Rejeitar |
| TD08 | Falha | Horário ocupado + data passada | Rejeitar |

> **Fonte:** [[Tabela de Decisão](https://github.com/s4mpaioo/LifeClinic/wiki/Tabela-de-Decis%C3%A3o)](https://github.com/s4mpaioo/LifeClinic/wiki/Tabela-de-Decis%C3%A3o)

---

## 9. Testes Práticos

### 9.1 Teste de API — Cadastro de Paciente

> **Fonte:** [[Teste de API – CADASTRO USUARIO – MEDICAMENTOS – LOGIN – PEDRO](https://github.com/s4mpaioo/LifeClinic/wiki/Teste-de-API-%E2%80%90-CADASTRO-USUARIO-%E2%80%90-MEDICAMENTOS-%E2%80%90-LOGIN-%E2%80%90-PEDRO)](https://github.com/s4mpaioo/LifeClinic/wiki/Teste-de-API-%E2%80%90-CADASTRO-USUARIO-%E2%80%90-MEDICAMENTOS-%E2%80%90-LOGIN-%E2%80%90-PEDRO)

#### Modelagem — Partição de Equivalência aplicada ao campo CPF

**Endpoint:** `POST /api/auth/cadastro`

| Partição | Descrição | Resultado Esperado |
|----------|-----------|-------------------|
| P1 | CPF em formato inválido (dígitos insuficientes ou caracteres não numéricos) | 400 – CPF inválido |
| P2 | CPF com dígitos repetidos (ex: 111.111.111-11) | 400 – CPF inválido |
| P3 | CPF com dígitos verificadores incorretos | 400 – CPF inválido |
| P4 | CPF válido (passa no algoritmo da Receita Federal) | 201 – Cadastro realizado com sucesso |

#### Implementação — Postman

**Exemplo: CT04 — CPF válido (Partição P4)**

Request:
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

Script de teste (Postman):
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

| Total de testes | Aprovados | Reprovados | Data de execução |
|-----------------|-----------|------------|-----------------|
| 4 | 4 | 0 | 31/05/2026 |

Todos os casos de teste apresentaram conformidade com o comportamento esperado. O sistema rejeitou corretamente as três partições inválidas de CPF e realizou o cadastro com sucesso na partição válida.

---

### 9.2 Teste de Interface — Tela de Cadastro

> **Fonte:** [[Teste de API – CADASTRO USUARIO – MEDICAMENTOS – LOGIN – PEDRO](https://github.com/s4mpaioo/LifeClinic/wiki/Teste-de-API-%E2%80%90-CADASTRO-USUARIO-%E2%80%90-MEDICAMENTOS-%E2%80%90-LOGIN-%E2%80%90-PEDRO)](https://github.com/s4mpaioo/LifeClinic/wiki/Teste-de-API-%E2%80%90-CADASTRO-USUARIO-%E2%80%90-MEDICAMENTOS-%E2%80%90-LOGIN-%E2%80%90-PEDRO)

#### Modelagem — Tabela de Decisão aplicada ao formulário de cadastro

**Tela:** `http://localhost:3000/cadastro.html`

| Regra | Condição principal | Resultado Esperado |
|-------|--------------------|--------------------|
| R1 | Todos os campos válidos + termos marcados | Cadastro realizado com sucesso |
| R2 | Nome vazio | Informe seu nome completo |
| R3 | CPF inválido | CPF inválido. Verifique os números digitados. |
| R4 | Senha com menos de 8 caracteres | A senha deve ter no mínimo 8 caracteres |
| R5 | Termos não aceitos | Você precisa aceitar os Termos de Uso e a Política de Privacidade para continuar |

#### Implementação — Robot Framework com SeleniumLibrary

**Exemplo: CT03 — CPF inválido (Regra R3)**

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

Execução:
```
robot cadastro.robot
```

#### Resultado

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|------------------|--------|
| CT01 – Cadastro com dados válidos | Cadastro realizado com sucesso | Cadastro realizado com sucesso | ✅ Aprovado |
| CT02 – Nome obrigatório | Informe seu nome completo | Informe seu nome completo | ✅ Aprovado |
| CT03 – CPF inválido | CPF inválido. Verifique os números digitados. | CPF inválido. Verifique os números digitados. | ✅ Aprovado |
| CT04 – Senha com menos de 8 caracteres | A senha deve ter no mínimo 8 caracteres. | A senha deve ter no mínimo 8 caracteres. | ✅ Aprovado |
| CT05 – Termos não aceitos | Você precisa aceitar os Termos de Uso... | Você precisa aceitar os Termos de Uso... | ✅ Aprovado |

| Total de testes | Aprovados | Reprovados | Data de execução |
|-----------------|-----------|------------|-----------------|
| 5 | 5 | 0 | 31/05/2026 |

Os testes automatizados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro. O sistema validou corretamente cada regra de negócio definida na tabela de decisão.