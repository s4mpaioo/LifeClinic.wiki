<html><head></head><body><h1>Primeiro teste de API</h1>
<h2>Modelagem de teste de API - Análise de Valor Limite</h2>
<p>Endpoint</p>
<pre><code>POST /api/auth/cadastro
</code></pre>
<p>Análise de Valor Limite - Campo Data de Nascimento</p>
<p>O campo <code>dataNascimento</code> exige que o usuário tenha 18 anos ou mais. A técnica de Análise de Valor Limite foi aplicada explorando os limites entre usuários menores e maiores de idade.</p>
<h2>Limites identificados</h2>
<ul>
<li>Abaixo do limite: menos de 18 anos — inválido</li>
<li>No limite: exatamente 18 anos — válido</li>
<li>Acima do limite: mais de 18 anos — válido</li>
</ul>
<h2>Tabela de Valores Limite</h2>

Índice | Valor | Descrição | Resultado Esperado
-- | -- | -- | --
VL1 | Menos de 18 anos | Usuário menor de idade | Erro: é necessário ter 18 anos ou mais
VL2 | Exatamente 18 anos | Usuário no limite da maioridade | Cadastro realizado com sucesso
VL3 | Mais de 18 anos | Usuário maior de idade | Cadastro realizado com sucesso


<h2>Conclusão</h2>
<p>Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de medicamentos. O sistema cadastrou corretamente com dados válidos e rejeitou o cadastro com nome vazio e sem dias selecionados.</p></body></html><html><head></head><body><h1>Primeiro teste de API</h1>
<h2>Modelagem de teste de API - Análise de Valor Limite</h2>
<p>Endpoint</p>
<pre><code>POST /api/auth/cadastro
</code></pre>
<p>Análise de Valor Limite - Campo Data de Nascimento</p>
<p>O campo <code>dataNascimento</code> exige que o usuário tenha 18 anos ou mais. A técnica de Análise de Valor Limite foi aplicada explorando os limites entre usuários menores e maiores de idade.</p>
<h2>Limites identificados</h2>
<ul>
<li>Abaixo do limite: menos de 18 anos — inválido</li>
<li>No limite: exatamente 18 anos — válido</li>
<li>Acima do limite: mais de 18 anos — válido</li>
</ul>
<h2>Tabela de Valores Limite</h2>

Índice | Valor | Descrição | Resultado Esperado
-- | -- | -- | --
VL1 | Menos de 18 anos | Usuário menor de idade | Erro: é necessário ter 18 anos ou mais
VL2 | Exatamente 18 anos | Usuário no limite da maioridade | Cadastro realizado com sucesso
VL3 | Mais de 18 anos | Usuário maior de idade | Cadastro realizado com sucesso


<h2>Conclusão</h2>
<p>Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de medicamentos. O sistema cadastrou corretamente com dados válidos e rejeitou o cadastro com nome vazio e sem dias selecionados.</p></body></html>