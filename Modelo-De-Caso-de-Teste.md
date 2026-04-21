# Modelo de Caso de Teste – LifeClinic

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