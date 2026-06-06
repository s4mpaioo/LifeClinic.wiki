# Tabela de Decisão

## Regra: Login

| Regra | Email válido | Senha válida | Resultado       |
|-------|-------------|--------------|-----------------|
| R1    | Sim         | Sim          | Permitir        |
| R2    | Sim         | Não          | Negar           |
| R3    | Não         | Sim          | Negar           |
| R4    | Não         | Não          | Negar           |

### Casos derivados

| ID   | Tipo   | Condição                      | Resultado Esperado |
|------|--------|-------------------------------|--------------------|
| TD01 | Aceite | Email e senha válidos         | Entrar no sistema  |
| TD02 | Falha  | Email válido e senha inválida | Bloquear           |
| TD03 | Falha  | Email inválido e senha válida | Bloquear           |
| TD04 | Falha  | Ambos inválidos               | Bloquear           |

---

## Regra: Agendamento

| Regra | Horário livre | Data futura | Resultado |
|-------|--------------|-------------|-----------|
| R1    | Sim          | Sim         | Permitir  |
| R2    | Sim          | Não         | Negar     |
| R3    | Não          | Sim         | Negar     |
| R4    | Não          | Não         | Negar     |

### Casos derivados

| ID   | Tipo   | Condição           | Resultado Esperado |
|------|--------|--------------------|--------------------|
| TD05 | Aceite | Livre + futura     | Consulta criada    |
| TD06 | Falha  | Ocupado + futura   | Rejeitar           |
| TD07 | Falha  | Livre + passada    | Rejeitar           |
| TD08 | Falha  | Ocupado + passada  | Rejeitar           |

---

## Regra: Notificação

| Regra | Consulta cadastrada | Horário válido | Resultado        |
|-------|--------------------:|----------------|------------------|
| R1    | Sim                 | Sim            | Notificar        |
| R2    | Sim                 | Não            | Corrigir horário |
| R3    | Não                 | Sim            | Não enviar       |
| R4    | Não                 | Não            | Não enviar       |

### Casos derivados

| ID   | Tipo   | Condição                | Resultado Esperado  |
|------|--------|-------------------------|---------------------|
| TD09 | Aceite | Consulta + horário ok   | Enviar              |
| TD10 | Falha  | Horário inválido        | Corrigir            |
| TD11 | Falha  | Sem consulta            | Não enviar          |
| TD12 | Falha  | Sem consulta + inválido | Não enviar          |