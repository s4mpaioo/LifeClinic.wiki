# Análise e Controle de Risco de Produto

## Tabela FMEA – LifeClinic

 Escala utilizada:  
 Severidade (S), Ocorrência (O), Detecção (D): 1 a 10  
 RPN = S × O × D

| Funçao | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação Recomendada |
|---|---|---|---|---|---|---|---|---|
| Login | Usuário não consegue entrar | Acesso bloqueado | Erro de validação | 8 | 4 | 3 | 96 | Teste de autenticação |
| Login | Senha aceita incorretamente | Falha de segurança | Regra inválida | 10 | 3 | 5 | 150 | Teste de credenciais |
| Cadastro de Paciente | Dados não são salvos | Perda de cadastro | Erro no banco | 8 | 4 | 4 | 128 | Teste de persistência |
| Cadastro de Paciente | CPF duplicado permitido | Dados inconsistentes | Falta validação | 7 | 5 | 4 | 140 | Teste de unicidade |
| Cadastro de Paciente | Campos obrigatórios vazios | Cadastro incompleto | Validação ausente | 6 | 6 | 3 | 108 | Teste de formulário |
| Agendamento | Consulta em horário ocupado | Conflito de agenda | Regra falha | 9 | 5 | 5 | 225 | Teste de conflito de agenda |
| Agendamento | Consulta não registrada | Perda de atendimento | Erro de gravação | 9 | 4 | 4 | 144 | Teste de salvar consulta |
| Agendamento | Data passada aceita | Agendamento inválido | Falta de regra | 6 | 5 | 3 | 90 | Teste de data |
| Agendamento | Cancelamento não funciona | Agenda incorreta | Bug no status | 7 | 4 | 4 | 112 | Teste de cancelamento |
| Agendamento | Consulta some da agenda | Falha de visualização | Erro de listagem | 8 | 3 | 5 | 120 | Teste de listagem |
| Prontuário | Histórico não carrega | Médico sem informação | Erro de consulta | 9 | 4 | 5 | 180 | Teste de busca de prontuário |
| Prontuário | Dados errados exibidos | Diagnóstico incorreto | Associação errada | 10 | 3 | 6 | 180 | Teste de vínculo paciente |
| Prontuário | Edição não salva | Dados perdidos | Erro de update | 8 | 4 | 4 | 128 | Teste de edição |
| Prontuário | Campo de texto corta conteúdo | Informação incompleta | Limite de campo | 7 | 4 | 5 | 140 | Teste de tamanho de texto |
| Tratamento | Tratamento não vincula paciente | Controle perdido | FK incorreta | 8 | 4 | 5 | 160 | Teste de relacionamento |
| Tratamento | Status incorreto | Acompanhamento errado | Regra falha | 7 | 5 | 5 | 175 | Teste de fluxo de status |
| Tratamento | Datas trocadas | Cronograma errado | Conversão de data | 7 | 4 | 4 | 112 | Teste de datas |
| Notificação | Lembrete não enviado | Paciente falta consulta | Falha de envio | 8 | 5 | 6 | 240 | Teste de envio de notificação |
| Notificação | Lembrete duplicado | Incômodo ao usuário | Evento duplicado | 5 | 4 | 5 | 100 | Teste de eventos |
| Notificação | Horário errado | Informação incorreta | Fuso horário | 7 | 4 | 6 | 168 | Teste de timezone |
| Medicamentos | Dose errada exibida | Uso incorreto | Cadastro incorreto | 10 | 3 | 6 | 180 | Teste de dose |
| Medicamentos | Frequência errada | Tratamento prejudicado | Regra incorreta | 9 | 3 | 6 | 162 | Teste de frequência |
| Medicamentos | Lembrete não repete | Falta de adesão | Scheduler falho | 8 | 4 | 6 | 192 | Teste de recorrência |
| Relatórios | Dados incompletos | Decisão errada | Query errada | 7 | 4 | 5 | 140 | Teste de relatórios |
| Relatórios | Valores duplicados | Métricas incorretas | Join incorreto | 7 | 4 | 5 | 140 | Teste de consistência |
| Busca | Pesquisa não retorna paciente | Retrabalho | Índice com erro | 6 | 5 | 4 | 120 | Teste de busca |
| Busca | Busca lenta | Baixa usabilidade | Consulta pesada | 5 | 6 | 6 | 180 | Teste de desempenho |
| Segurança | Sessão expira cedo demais | Interrupção de uso | Timeout incorreto | 5 | 5 | 5 | 125 | Teste de sessão |
| Segurança | Usuário acessa dados indevidos | Violação de LGPD | Permissão falha | 10 | 3 | 7 | 210 | Teste de autorização |
| Backup | Dados não restauram | Perda crítica | Backup inválido | 10 | 2 | 8 | 160 | Teste de restauração |

---

## Matriz FMEA (Severidade × Ocorrência)

### Riscos Altos
- Consulta em horário ocupado (225)
- Lembrete não enviado (240)
- Usuário acessa dados indevidos (210)
- Lembrete não repete (192)
- Histórico não carrega (180)
- Dados errados exibidos no prontuário (180)
- Busca lenta (180)

### Riscos Médios
- Horário errado em notificação (168)
- Tratamento não vincula paciente (160)
- Backup não restaura (160)
- Frequência errada de medicamento (162)
- Status incorreto de tratamento (175)

### Riscos Baixos
- Data passada aceita (90)
- Lembrete duplicado (100)
- Login bloqueado (96)
- Cancelamento falho (112)