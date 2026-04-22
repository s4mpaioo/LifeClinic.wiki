| ID | Tipo | Funcionalidade | Entrada | Classe | Resultado Esperado |
|---|---|---|---|---|---|
| PE01 | Aceite | Login | Email e senha válidos | Válida | Login realizado |
| PE02 | Falha | Login | Senha incorreta | Inválida | Acesso negado |
| PE03 | Aceite | Cadastro paciente | CPF novo | Válida | Cadastro salvo |
| PE04 | Falha | Cadastro paciente | CPF duplicado | Inválida | Cadastro rejeitado |
| PE05 | Aceite | Agendamento | Horário livre | Válida | Consulta criada |
| PE06 | Falha | Agendamento | Horário ocupado | Inválida | Sistema bloqueia |
| PE07 | Aceite | Busca | Nome existente | Válida | Paciente encontrado |
| PE08 | Falha | Busca | Nome inexistente | Inválida | Nenhum resultado |
| PE09 | Aceite | Notificação | Consulta futura | Válida | Lembrete criado |
| PE10 | Falha | Notificação | Consulta sem data | Inválida | Erro exibido |
| PE11 | Aceite | Prontuário | Paciente válido | Válida | Histórico exibido |
| PE12 | Falha | Prontuário | Paciente removido | Inválida | Erro informado |
