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
