# 1.1 Identificação dos atributos relevantes

Com base no modelo de qualidade da ISO 25010, foram selecionados alguns atributos considerados relevantes para o sistema LifeClinic, sendo esses: 

- Segurança  
A segurança é importante para proteger os dados pessoais e informações médicas dos pacientes. O sistema deve garantir que apenas usuários autorizados possam acessar ou modificar essas informações.

- Usabilidade  
O sistema será utilizado por recepcionistas e médicos durante suas atividades. Por isso, a interface deve ser simples, e fácil de utilizar, permitindo que as tarefas sejam realizadas de forma rápida e eficiente.

- Confiabilidade  
O sistema deve funcionar de forma estável, garantindo que informações importantes, como consultas agendadas e registros de atendimento, não sejam perdidas.

- Eficiência de desempenho  
O sistema deve apresentar respostas rápidas durante seu uso, como consulta de agendas, cadastro de pacientes e acesso aos registro, evitando atrasos no fluxo de trabalho.

- Como tais métodos seriam aplicados em um cenário real?  
Em um cenário real, irão ser realizados testes e monitoramento constante para avaliar o desempenho, a confiabilidade e a segurança do sistema ao longo de seu uso.

# 2.1 Ferramentas ou procedimentos de medição

Para garantir a qualidade do sistema LifeClinic, serão utilizados alguns procedimentos e ferramentas que ajudam a verificar se o sistema está funcionando corretamente, se é fácil de usar e se apresenta um bom desempenho.

### # Testes Funcionais

Os testes funcionais serão realizados para verificar se as funcionalidades do sistema estão funcionando conforme os requisitos definidos. Serão criados casos de teste baseados nos requisitos funcionais, como cadastro de pacientes, agendamento de consultas, registro de prontuários e cadastro de medicamentos.

Esses testes poderão ser realizados manualmente, utilizando planilhas para registrar os resultados dos testes e verificar se o sistema apresenta o comportamento esperado.

### # Testes de Desempenho

Os testes de desempenho servem para avaliar o tempo de resposta do sistema ao executar determinadas ações, como cadastrar um paciente ou agendar uma consulta.

Ferramentas como o postman podem ser utilizadas para simular requisições ao sistema e verificar se o tempo de resposta está dentro do esperado.

### # Testes de Usabilidade

Os testes de usabilidade têm como objetivo verificar se o sistema é fácil de usar para os usuários. Para isso, algumas pessoas podem ser convidadas a utilizar o sistema e realizar tarefas simples, como agendar uma consulta ou cadastrar um medicamento.

Durante o uso, será observado se os usuários conseguem utilizar o sistema sem dificuldades, além da coleta de feedback sobre a experiência de uso.

### # Análise de Qualidade de Código

A análise de qualidade de código pode ser feita utilizando ferramentas que verificam possíveis erros, duplicação de código ou problemas de organização no software.

Uma das ferramentas que podem ser utilizadas para isso é o SonarQube, que permite analisar o código e gerar relatórios sobre a qualidade do software.

# 2.2 Ferramentas ou Procedimentos de Medição # 

Para apoiar a avaliação da qualidade do sistema, serão utilizadas algumas ferramentas e procedimentos de medição.

## Postman ## 

### O Postman será utilizado para enviar requisições ao sistema e medir o tempo de resposta das funcionalidades principais. Dessa forma, será possível avaliar a eficiência de desempenho do sistema. ### 

## Planilhas de Teste ## 

### Planilhas serão utilizadas para registrar os resultados dos testes funcionais. Nelas serão anotados a funcionalidade testada, o resultado esperado e o resultado obtido, facilitando o acompanhamento da qualidade do sistema. ### 

## SonarQube ## 

### O SonarQube será utilizado para analisar automaticamente o código-fonte do sistema. A ferramenta permite identificar possíveis bugs, duplicação de código e vulnerabilidades, contribuindo para melhorar a manutenibilidade e a segurança do software. ### 

## Questionários de Usabilidade ## 

### Após os testes de usabilidade, os participantes poderão responder a questionários simples sobre a facilidade de uso do sistema. Esses dados ajudam a avaliar a experiência do usuário. ### 

## Métodos utilizados em ambiente profissional ## 

### Em um ambiente profissional, também poderiam ser utilizados testes de carga e ferramentas de monitoramento contínuo, que simulam vários usuários utilizando o sistema ao mesmo tempo e acompanham métricas de desempenho em tempo real. ### 