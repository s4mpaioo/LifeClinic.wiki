## Identificação dos Requisitos

| Código | Requisito |
|---|---|
| R1 | O sistema deve permitir login de usuários cadastrados |
| R2 | O sistema deve permitir cadastro de pacientes |
| R3 | O sistema deve permitir agendamento de consultas |
| R4 | O sistema deve permitir registro e consulta de prontuários |
| R5 | O sistema deve permitir acompanhamento de tratamentos |
| R6 | O sistema deve enviar lembretes de consultas |
| R7 | O sistema deve enviar lembretes de medicamentos |
| R8 | O sistema deve permitir busca de pacientes |
| R9 | O sistema deve gerar relatórios básicos |
| R10 | O sistema deve proteger dados por controle de acesso |

---

## Identificação dos Modos de Falha

| Código | Modo de Falha |
|---|---|
| F1 | Usuário não consegue entrar |
| F2 | Senha aceita incorretamente |
| F3 | Dados de paciente não são salvos |
| F4 | CPF duplicado permitido |
| F5 | Consulta em horário ocupado |
| F6 | Consulta não registrada |
| F7 | Histórico não carrega |
| F8 | Dados errados no prontuario |
| F9 | Lembrete não enviado |
| F10 | Lembrete duplicado |
| F11 | Horário errado na notificaçao |
| F12 | Usuário acessa dados indevidos |
| F13 | Busca lenta |
| F14 | Backup não restaura |
| F15 | Lembrete de medicamento não repete |

---

# Testes de Aceite


| Código | Descrição |
|---|---|
| T1 | Validar login com credenciais corretas |
| T2 | Validar bloqueio com senha incorreta |
| T3 | Cadastrar novo paciente com dados válidos |
| T4 | Impedir cadastro com CPF duplicado |
| T5 | Editar dados do paciente |
| T6 | Agendar consulta em horário livre |
| T7 | Impedir agendamento em horário ocupado |
| T8 | Cancelar consulta agendada |
| T9 | Reagendar consulta existente |
| T10 | Listar consultas do dia |
| T11 | Criar prontuário para paciente |
| T12 | Consultar histórico clínico |
| T13 | Editar prontuário existente |
| T14 | Salvar observações médicas extensas |
| T15 | Vincular tratamento ao paciente |
| T16 | Alterar status do tratamento |
| T17 | Registrar datas do tratamento |
| T18 | Finalizar tratamento |
| T19 | Enviar lembrete de consulta |
| T20 | Enviar lembrete de medicamento |
| T21 | Exibir horário correto da notificaçao |
| T22 | Buscar paciente por nome |
| T23 | Buscar paciente por CPF |
| T24 | Gerar relatório de atendimentos |
| T25 | Gerar relatório de pacientes |
| T26 | Restringir acesso por perfil |
| T27 | Manter sessão ativa corretamente |
| T28 | Restaurar backup |
| T29 | Navegar entre telas principais |
| T30 | Validar desempenho da busca |

---

# Testes de Controle de Falha


| Código | Descrição |
|---|---|
| TF1 | Testar falha de login válido |
| TF2 | Testar aceitação indevida de senha |
| TF3 | Testar perda de dados no cadastro |
| TF4 | Testar duplicidade de CPF |
| TF5 | Testar conflito de agenda |
| TF6 | Testar falha ao salvar consulta |
| TF7 | Testar carregamento de histórico |
| TF8 | Testar associação errada de prontuário |
| TF9 | Testar não envio de lembrete |
| TF10 | Testar envio duplicado |
| TF11 | Testar erro de fuso horário |
| TF12 | Testar acesso indevido |
| TF13 | Testar lentidão na busca |
| TF14 | Testar restauração de backup |
| TF15 | Testar recorrência de medicamento |
| TF16 | Testar timeout de sessão |
| TF17 | Testar corte de texto no prontuário |
| TF18 | Testar falha de edição |
| TF19 | Testar erro no relatório |
| TF20 | Testar duplicação em relatório |
| TF21 | Testar datas inválidas |
| TF22 | Testar status incorreto |
| TF23 | Testar falha no vínculo tratamento |
| TF24 | Testar busca sem retorno |
| TF25 | Testar erro de listagem |
| TF26 | Testar cancelamento inválido |
| TF27 | Testar consulta em data passada |
| TF28 | Testar dose errada |
| TF29 | Testar frequência errada |
| TF30 | Testar sessão encerrada cedo |

---

# Matriz de Rastreabilidade

- P = Pendente  
- C = Em construção  
- I = Implementado  
- A = Aprovado  
- R = Reprovado  
- "-" = Não se aplica  


| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T1 | Aprovado   | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T2 | Aprovado   | - | - | - | - | - | - | - | - | Aprovado   | - | Aprovado   | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - |
| T3 | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - |
| T4 | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - |
| T6 | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - |
| T11 | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - |
| T15 | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T19 | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - |
| T20 | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Aprovado   |
| T22 | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Aprovado   | - | - |
| T24 | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| T26 | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - | - | - | - | - | - | - | - | - | Aprovado   | - | - | - |
| TF1 | - | - | - | - | - | - | - | - | - | - | Em construção  | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF2 | - | - | - | - | - | - | - | - | - | - | - | Em construção  | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF3 | - | - | - | - | - | - | - | - | - | - | - | - | Pendente  | - | - | - | - | - | - | - | - | - | - | - | - |
| TF5 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | I | - | - | - | - | - | - | - | - | - | - |
| TF7 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Em construção  | - | - | - | - | - | - | - | - |
| TF9 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Pendente   | - | - | - | - | - | - |
| TF12 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Reprovado | - | - | - |
| TF13 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Em construção  | - | - |
| TF14 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Implementado | - |
| TF15 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | Em construção |

