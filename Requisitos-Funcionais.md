# Requisitos Funcionais

Requisitos ordenados por prioridade: **Alta**, **Média** e **Baixa**.

---

## RF1 – Cadastro de Paciente
**Classificação: Funcional**

**Prioridade:** Alta

**Referências:** Rdn1, Rdn2, HdU2

**Descrição:**
O sistema deve permitir o cadastro de pacientes com informações como nome, CPF, telefone, endereço e data de nascimento.

**Critério de Aceitação:**
```gherkin
Dado que a recepcionista esteja na tela de cadastro de paciente.
Quando preencher todos os campos obrigatórios.
Então o sistema deve registrar o paciente com sucesso e exibir uma mensagem de confirmação.
```
---

## RF2 – Cadastro de Médico

**Classificação:** Funcional

**Prioridade:** Alta

**Referências:** Rdn3, HdU2

**Descrição:**
O sistema deve permitir o cadastro de médicos contendo informações como nome, CRM, especialidade e horários disponíveis para atendimento.

**Critério de Aceitação:**
```gherkin
Dado que o administrador esteja na tela de cadastro de médico
Quando preencher os dados obrigatórios incluindo especialidade e horários disponíveis
Então o sistema deve registrar o médico e tornar sua agenda disponível para agendamentos
```

---

## RF3 – Agendamento de Consulta

**Classificação:** Funcional

**Prioridade:** Alta

**Referências:** Rdn2, Rdn3, Rdn4, Rdn9, HdU2, HdU3

**Descrição:**
O sistema deve permitir o agendamento de consultas entre pacientes cadastrados e médicos com horário disponível, impedindo conflitos na agenda.

**Critério de Aceitação:**
Dado que exista um paciente cadastrado e um médico com horário disponível
Quando a recepcionista selecionar data e horário disponíveis e confirmar o agendamento
Então o sistema deve registrar a consulta na agenda e bloquear o horário para novos agendamentos

---

## RF4 – Cancelamento e Remarcação de Consulta

**Classificação:** Funcional

**Prioridade:** Alta

**Referências:** Rdn5, HdU2, HdU3

**Descrição:**
O sistema deve permitir o cancelamento e a remarcação de consultas agendadas, mantendo o registro no histórico independentemente do desfecho.

**Critério de Aceitação:**
```gherkin
Dado que exista uma consulta agendada
Quando a recepcionista ou o paciente solicitar o cancelamento
Então o sistema deve marcar a consulta como cancelada, liberar o horário na agenda e manter o registro no histórico
```

