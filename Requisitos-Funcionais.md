## RF1 – Cadastro de Paciente

Classificação: Funcional

Referência: Regra de Negócio 1, Regra de Negócio 2, História de Usuário 2.

Descrição:
O sistema deve permitir o cadastro de pacientes contendo informações como nome, CPF, telefone, endereço e data de nascimento.

Critério de Aceitação:
Dado que a recepcionista esteja na tela de cadastro de paciente.
Quando preencher os dados obrigatórios.
Então o sistema deve registrar o paciente com sucesso.

## RF2 – Agendamento de Consulta

Classificação: Funcional

Referências: Regra de Negócio 3, Regra de Negócio 4, Regra de Negócio 9, História de Usuário 2.

Descrição:

O sistema deve permitir o agendamento de consultas entre pacientes e médicos.

Critério de Aceitação:
Dado que exista um paciente cadastrado.
E um médico disponível.
Quando a recepcionista selecionar data e horário disponíveis.
Então o sistema deve registrar a consulta na agenda.

## RF3 – Registro de Prontuário

Classificação: Funcional.

Referências: Regra de Negócio 6, Regra de Negócio 7, Historia de Usuário 1.

Descrição:

O sistema deve permitir que médicos registrem informações no prontuário do paciente.

Critério de Aceitação:
Dado que o médico esteja autenticado no sistema.
Quando acessar o prontuário de um paciente.
Então o sistema deve permitir registrar informações da consulta.

## RF4 – Cadastro de Medicamentos.

Classificação: Funcional

Referências: Regra de Negócio 2, Historia de Usuário 3.

Descrição:

O sistema deve permitir que pacientes registrem medicamentos indicando horários e frequência semanal.

Critério de Aceitação:
Dado que o paciente esteja autenticado no sistema.
Quando cadastrar um medicamento com horários definidos.
Então o sistema deve registrar o medicamento no perfil do paciente.

## RF5 – Lembrete de Medicamentos.

Classificação: Funcional

Referências: Regra de Negócio 8, Historia de Usuário 3.

Descrição:

O sistema deve enviar notificações para lembrar os pacientes de tomar seus medicamentos.

Critério de Aceitação.
Dado que o paciente tenha medicamentos cadastrados.
Quando chegar o horário definido.
Então o sistema deve enviar uma notificação de lembrete.