<html><head></head><body><h1>Primeiro teste de API</h1>
<h2>Modelagem de teste de API - Particionamento de Equivalência</h2>
<p>Endpoint</p>
<pre><code>POST /api/auth/cadastro
</code></pre>
<p>Partições de Equivalência — Campo E-mail</p>

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | E-mail não preenchido | Campo e-mail enviado vazio na requisição | Erro: campos obrigatórios não preenchidos
P2 | Formato de e-mail inválido | E-mail sem arroba ou sem domínio válido | Erro: formato de e-mail inválido
P3 | E-mail duplicado | E-mail válido porém já existente na base de dados | Erro: e-mail já está em uso
P4 | E-mail válido e disponível | E-mail com formato correto e ainda não cadastrado | Usuário cadastrado com sucesso


<h2>Conclusão</h2>
<p><strong>A execução dos testes automatizados na tela de medicamentos confirmou o funcionamento correto das validações do formulário. O sistema registrou o medicamento quando todos os campos foram preenchidos adequadamente, bloqueou o envio com o campo nome vazio e apresentou a mensagem de erro esperada quando nenhum dia da semana foi selecionado.</strong></p></body></html>