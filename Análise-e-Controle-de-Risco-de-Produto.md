## Introdução

A análise FMEA foi aplicada ao **LifeClinic**, com foco em possíveis falhas de produto relacionadas às funcionalidades do software.
O objetivo é identificar modos de falha, seus efeitos, possíveis causas, criticidade e ações de controle baseadas em testes.
 
# Tabela FMEA – LifeClinic

Escala utilizada:  
**Severidade (S)** = impacto da falha no usuário/sistema  
**Ocorrência (O)** = probabilidade da falha acontecer  
**Detecção (D)** = dificuldade de detectar a falha  
**RPN = S × O × D**

| ID | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação Recomendada |
|---|---|---|---|---|---:|---:|---:|---:|---|
| F1 | Autenticar usuário com e-mail e senha válidos | Usuário não consegue entrar | Bloqueio de acesso ao sistema | Validação incorreta | 8 | 4 | 3 | 96 | Teste de login válido |
| F2 | Validar credenciais antes de liberar acesso | Senha incorreta é aceita | Acesso indevido | Falha de autenticação | 10 | 3 | 5 | 150 | Teste de senha inválida |
| F3 | Encerrar sessão após logout | Sessão continua ativa | Risco de segurança | Token não invalidado | 8 | 3 | 6 | 144 | Teste de logout |
| F4 | Registrar novo paciente com dados obrigatórios | Dados não são salvos | Cadastro perdido | Erro de persistência | 8 | 4 | 4 | 128 | Teste de cadastro |
| F5 | Impedir duplicidade de pacientes por CPF | CPF duplicado permitido | Inconsistência cadastral | Falta de validação | 7 | 5 | 4 | 140 | Teste de unicidade |
| F6 | Validar preenchimento dos campos obrigatórios | Cadastro incompleto é aceito | Dados insuficientes | Regra ausente | 6 | 6 | 3 | 108 | Teste de formulário |
| F7 | Permitir edição de dados do paciente | Alterações não são salvas | Informações desatualizadas | Falha no update | 7 | 4 | 4 | 112 | Teste de edição |
| F8 | Agendar consulta em horário disponível | Consulta criada em horário ocupado | Conflito de agenda | Regra de agenda falha | 9 | 5 | 5 | 225 | Teste de conflito |
| F9 | Registrar consulta confirmada na agenda | Consulta não aparece na agenda | Perda de atendimento | Erro de gravação | 9 | 4 | 4 | 144 | Teste de agendamento |
| F10 | Impedir agendamento em data passada | Data inválida aceita | Consulta inconsistente | Falta de validação | 6 | 5 | 3 | 90 | Teste de data |
| F11 | Cancelar consulta previamente agendada | Cancelamento não atualiza agenda | Agenda incorreta | Falha de status | 7 | 4 | 4 | 112 | Teste de cancelamento |
| F12 | Reagendar consulta existente | Nova data não substitui anterior | Duplicidade/confusão | Erro de atualização | 7 | 4 | 5 | 140 | Teste de reagendamento |
| F13 | Exibir histórico clínico do paciente | Histórico não carrega | Médico sem informações | Erro de consulta | 9 | 4 | 5 | 180 | Teste de prontuário |
| F14 | Associar prontuário ao paciente correto | Dados de outro paciente exibidos | Risco clínico grave | Associação errada | 10 | 3 | 6 | 180 | Teste de vínculo |
| F15 | Salvar anotações médicas no prontuário | Texto é perdido ou cortado | Informação incompleta | Limite de campo | 8 | 4 | 5 | 160 | Teste de texto longo |
| F16 | Editar prontuário existente | Alterações não persistem | Histórico incorreto | Erro de update | 8 | 4 | 4 | 128 | Teste de edição clínica |
| F17 | Vincular tratamento ao paciente | Tratamento não vinculado | Falha de acompanhamento | FK incorreta | 8 | 4 | 5 | 160 | Teste de relacionamento |
| F18 | Atualizar status do tratamento | Status incorreto exibido | Controle incorreto | Regra falha | 7 | 5 | 5 | 175 | Teste de status |
| F19 | Registrar datas de início/fim do tratamento | Datas trocadas | Cronograma errado | Conversão inválida | 7 | 4 | 4 | 112 | Teste de datas |
| F20 | Finalizar tratamento concluído | Tratamento continua ativo | Informação incorreta | Regra de encerramento falha | 6 | 4 | 5 | 120 | Teste de finalização |
| F21 | Enviar lembrete automático de consulta | Lembrete não enviado | Falta do paciente | Falha de envio | 8 | 5 | 6 | 240 | Teste de notificação |
| F22 | Enviar apenas um lembrete por evento | Lembrete duplicado | Incômodo ao usuário | Evento repetido | 5 | 4 | 5 | 100 | Teste de duplicidade |
| F23 | Exibir horário correto no lembrete | Horário incorreto enviado | Usuário perde consulta | Erro de fuso horário | 7 | 4 | 6 | 168 | Teste de timezone |
| F24 | Enviar lembrete recorrente de medicamento | Notificação não repete | Falta de adesão | Scheduler falho | 8 | 4 | 6 | 192 | Teste de recorrência |
| F25 | Exibir dose correta do medicamento | Dose errada informada | Uso incorreto | Cadastro inválido | 10 | 3 | 6 | 180 | Teste de dose |
| F26 | Exibir frequência correta do medicamento | Frequência errada | Tratamento prejudicado | Regra incorreta | 9 | 3 | 6 | 162 | Teste de frequência |
| F27 | Buscar paciente por nome ou CPF | Busca não retorna resultado existente | Retrabalho | Erro de filtro | 6 | 5 | 4 | 120 | Teste de busca |
| F28 | Retornar busca com desempenho aceitável | Busca lenta | Baixa usabilidade | Consulta pesada | 5 | 6 | 6 | 180 | Teste de performance |
| F29 | Restringir acesso conforme perfil do usuário | Usuário acessa dados indevidos | Violação de privacidade | Permissão falha | 10 | 3 | 7 | 210 | Teste de autorização |
| F30 | Restaurar dados a partir de backup válido | Backup não restaura dados | Perda crítica de dados | Arquivo inválido | 10 | 2 | 8 | 160 | Teste de restauração |


# Matriz FMEA (Severidade × Ocorrência)

A matriz posiciona cada modo de falha conforme sua **Severidade (S)** no eixo vertical e sua **Ocorrência (O)** no eixo horizontal.

| S \ O | O = 2 | O = 3 | O = 4 | O = 5 | O = 6 |
|-------|-------|-------|-------|-------|-------|
| **S = 10** | F30 | F2 · F14 · F25 · F29 | - | - | - |
| **S = 9** | - | F26 | F13 · F9 | F8 | - |
| **S = 8** | - | F3 | F4 · F15 · F16 · F17 | F21 | F24 |
| **S = 7** | - | - | F5 · F7 · F11 · F12 · F19 | F18 · F27 | - |
| **S ≤ 6** | - | - | F22 · F20 | F10 · F6 | F28 |

### Legenda de risco

| Nível | Critério | Falhas |
|-------|----------|--------|
| Alto  | RPN >= 180 | F8 (225), F21 (240), F24 (192), F29 (210), F13 (180), F14 (180), F25 (180), F28 (180) |
| Médio | RPN 120–179 | F2, F3, F4, F5, F9, F12, F15, F17, F18, F20, F23, F26, F27, F30 |
| Baixo | RPN < 120 | F1, F6, F7, F10, F11, F19, F22 |

---

## Riscos Médios (RPN 120 a 179)

F2, F3, F4, F5, F9, F12, F15, F17, F18, F20, F23, F26, F27, F30

## Riscos Baixos (RPN < 120)

F1, F6, F7, F10, F11, F19, F22

# Controle de Risco

## Ações de Controle Baseadas em Teste

| Teste | Descrição básica | Falha Controlada |
|---|---|---|
| TC1 | Validar login com dados corretos | F1 |
| TC2 | Testar login com senha incorreta | F2 |
| TC3 | Realizar logout e tentar reutilizar sessão | F3 |
| TC4 | Cadastrar paciente e validar persistência | F4 |
| TC5 | Tentar cadastrar CPF duplicado | F5 |
| TC6 | Enviar formulário incompleto | F6 |
| TC7 | Editar paciente e validar alteração | F7 |
| TC8 | Tentar agendar horário ocupado | F8 |
| TC9 | Criar consulta e validar agenda | F9 |
| TC10 | Tentar agendar data passada | F10 |
| TC11 | Cancelar consulta existente | F11 |
| TC12 | Reagendar consulta | F12 |
| TC13 | Abrir histórico clínico | F13 |
| TC14 | Validar vínculo prontuário/paciente | F14 |
| TC15 | Inserir texto longo em prontuário | F15 |
| TC16 | Editar prontuário salvo | F16 |
| TC17 | Vincular tratamento | F17 |
| TC18 | Alterar status do tratamento | F18 |
| TC19 | Validar datas do tratamento | F19 |
| TC20 | Finalizar tratamento | F20 |
| TC21 | Validar envio de lembrete | F21 |
| TC22 | Garantir lembrete único | F22 |
| TC23 | Validar horário da notificação | F23 |
| TC24 | Validar recorrência de medicamento | F24 |
| TC25 | Conferir dose exibida | F25 |
| TC26 | Conferir frequência exibida | F26 |
| TC27 | Buscar paciente existente | F27 |
| TC28 | Medir tempo de resposta da busca | F28 |
| TC29 | Testar permissões de acesso | F29 |
| TC30 | Restaurar backup salvo | F30 |
