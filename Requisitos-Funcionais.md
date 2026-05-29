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

## RF5 – Registro de Prontuário

**Classificação:** Funcional

**Prioridade:** Alta

**Referências:** Rdn6, Rdn7, HdU1

**Descrição:**
O sistema deve permitir que o médico responsável registre e edite informações clínicas no prontuário do paciente após a realização da consulta.

**Critério de Aceitação:**
Dado que o médico esteja autenticado no sistema
Quando acessar o prontuário de um paciente após a consulta
Então o sistema deve permitir registrar e salvar as informações clínicas do atendimento


---

## RF6 – Consulta ao Histórico de Atendimentos

**Classificação:** Funcional

**Prioridade:** Média

**Referências:** Rdn5, Rdn6, Rdn7, HdU1, HdU2

**Descrição:**
O sistema deve permitir a consulta ao histórico de atendimentos de um paciente, exibindo consultas realizadas e canceladas.

**Critério de Aceitação:**
Dado que o médico ou a recepcionista esteja autenticado no sistema
Quando acessar o perfil de um paciente e selecionar a opção de histórico
Então o sistema deve exibir a lista de consultas realizadas e canceladas com data, horário e médico responsável


---

## RF7 – Lembrete de Consulta

**Classificação:** Funcional

**Prioridade:** Média

**Referências:** Rdn8, Rdn9, HdU3

**Descrição:**
O sistema deve enviar notificações automáticas aos pacientes lembrando-os sobre consultas agendadas com antecedência.

**Critério de Aceitação:**
```gherkin
Dado que um paciente possua uma consulta agendada
Quando chegar o prazo definido antes do horário da consulta
Então o sistema deve enviar uma notificação de lembrete ao paciente com data, horário e nome do médico
```

---

## RF8 – Cadastro de Medicamentos

**Classificação:** Funcional

**Prioridade:** Média

**Referências:** Rdn2, Rdn10, HdU4

**Descrição:**
O sistema deve permitir que pacientes cadastrados registrem medicamentos de uso contínuo, informando nome, horários de uso e frequência semanal.

**Critério de Aceitação:**
Dado que o paciente esteja autenticado no sistema
Quando cadastrar um medicamento informando nome, horários e frequência semanal
Então o sistema deve registrar o medicamento no perfil do paciente e ativá-lo para envio de lembretes


---

## RF9 – Lembrete de Medicamentos

**Classificação:** Funcional

**Prioridade:** Baixa

**Referências:** Rdn11, HdU4

**Descrição:**
O sistema deve enviar notificações automáticas aos pacientes nos horários cadastrados para cada medicamento registrado.

**Critério de Aceitação:**
Dado que o paciente tenha medicamentos cadastrados com horários definidos
Quando chegar o horário de uso de um medicamento
Então o sistema deve enviar uma notificação de lembrete ao paciente identificando o medicamento correspondente