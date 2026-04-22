## Regra: Login

| Email válido | Senha válida | Resultado |
|---|---|---|
| Sim | Sim | Login permitido |
| Sim | Não | Negado |
| Não | Sim | Negado |
| Não | Não | Negado |

### Casos derivados

| ID | Tipo | Funcionalidade | Condição | Resultado Esperado |
|---|---|---|---|---|
| TD01 | Aceite | Login | Email e senha válidos | Entrar no sistema |
| TD02 | Falha | Login | Email válido e senha inválida | Bloquear |
| TD03 | Falha | Login | Email inválido e senha válida | Bloquear |
| TD04 | Falha | Login | Ambos inválidos | Bloquear |

---

## Regra: Agendamento

| Horário livre | Data futura | Resultado |
|---|---|---|
| Sim | Sim | Agendar |
| Não | Sim | Negar |
| Sim | Não | Negar |
| Não | Não | Negar |

### Casos derivados

| ID | Tipo | Funcionalidade | Condição | Resultado Esperado |
|---|---|---|---|---|
| TD05 | Aceite | Agendamento | Livre + futura | Consulta criada |
| TD06 | Falha | Agendamento | Ocupado + futura | Rejeitar |
| TD07 | Falha | Agendamento | Livre + passada | Rejeitar |
| TD08 | Falha | Agendamento | Ocupado + passada | Rejeitar |

---

## Regra: Notificação

| Consulta cadastrada | Horário válido | Resultado |
|---|---|---|
| Sim | Sim | Notificar |
| Não | Sim | Não enviar |
| Sim | Não | Corrigir horário |
| Não | Não | Não enviar |

### Casos derivados

| ID | Tipo | Funcionalidade | Condição | Resultado Esperado |
|---|---|---|---|---|
| TD09 | Aceite | Notificação | Consulta + horário ok | Enviaar |
| TD10 | Falha | Notificação | Sem consulta | Não enviar |
| TD11 | Falha | Notificação | Horário inválido | Corrigir |
| TD12 | Falha | Notificação | Sem consulta + inválido | Não enviar |

---

# Resumo

| Técnica | Quantidade |
|---|---:|
| Partição de Equivalência | 12 |
| Valor de Borda | 12 |
| Tabela de Decisão | 12 |
| *Total* | *36* |

---