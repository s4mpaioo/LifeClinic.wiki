# Modelagem

## Casos de Teste - LifeClinic

Esta página reúne os casos de teste modelados com técnicas de caixa preta:

- Partição de Equivalência
- Análise de Valor de Borda
- Tabela de Decisão

---

# 1. Partição de Equivalência 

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

---

# 2. Análise de Valor de Borda 

| ID | Tipo | Funcionalidade | Campo | Valor Testado | Resultado Esperado |
|---|---|---|---|---|---|
| VB01 | Aceite | Login | Senha | 8 caracteres | Aceita |
| VB02 | Falha | Login | Senha | 7 caracteres | Rejeitada |
| VB03 | Aceite | Cadastro | Nome | 100 caracteres | Aceito |
| VB04 | Falha | Cadastro | Nome | 101 caracteres | Rejeitado |
| VB05 | Aceite | CPF | CPF | 11 dígitos | Aceito |
| VB06 | Falha | CPF | CPF | 10 dígitos | Rejeitado |
| VB07 | Aceite | Agendamento | Hora | 08:00 | Permitido |
| VB08 | Falha | Agendamento | Hora | 07:59 | Bloqueado |
| VB09 | Aceite | Agendamento | Hora | 18:00 | Permitido |
| VB10 | Falha | Agendamento | Hora | 18:01 | Bloqueado |
| VB11 | Aceite | Observação médica | Texto | 500 chars | Salvo |
| VB12 | Falha | Observação médica | Texto | 501 chars | Cortado/Rejeitado |

---

# 3. Tabela de Decisão 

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
| TD09 | Aceite | Notificação | Consulta + horário ok | Enviar |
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

## Objetivo
Padronizar a criação de casos de teste do projeto **LifeClinic**, garantindo rastreabilidade, clareza e cobertura das principais funcionalidades do sistema.

---

## Template de Caso de Teste

| Campo | Descrição |
|------|----------|
| ID do Teste | Código único do teste (ex: TC01, TC02) |
| Técnica | Técnica utilizada (Partição de Equivalência, Valor de Borda, Tabela de Decisão) |
| Tipo | Teste de Aceite ou Controle de Falha |
| Funcionalidade | Área/funcionalidade do sistema testada |
| Objetivo | O que o teste valida |
| Pré-condição | Estado necessário antes da execução |
| Entradas | Dados informados no teste |
| Passos | Etapas para execução do teste |
| Resultado Esperado | Comportamento esperado do sistema |
| Status | Pendente / Aprovado / Reprovado |

---

## Exemplo de Caso de Teste

### Caso 1 – Login válido

| Campo | Descrição |
|------|----------|
| ID do Teste | TC01 |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Funcionalidade | Login do usuário |
| Objetivo | Validar login com credenciais válidas |
| Pré-condição | Usuário cadastrado no sistema |
| Entradas | Email e senha válidos |
| Passos | 1. Acessar tela de login <br> 2. Inserir email e senha <br> 3. Clicar em "Entrar" |
| Resultado Esperado | Usuário autenticado e redirecionado para o sistema |
| Status | Pendente |

---

## Instruções

1. Todo teste deve possuir um ID único.  
2. O objetivo deve ser claro e mensurável.  
3. O resultado esperado deve ser verificável.  
4. Os testes devem estar relacionados às funcionalidades reais do sistema.  
5. Sempre indicar se o teste é de aceite ou controle de falha.  