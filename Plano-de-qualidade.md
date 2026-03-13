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

Pastas:
Mede a quantidade de arquivos de código presentes no projeto, ajuda a acompanhar a evolução da estrutura e identificar coisas no geral do sistema.

Funçoes:
Representa o número de funções existentes no código fonte. Auxilia na análise da modularização do sistema.

Complexidade:
Indica o nível de complexidade do código, quanto maior a complexidade, maior a dificuldade de manutenção e de testes.

comentadas no código:
Refere-se à densidade de linhas comentadas no código, avalia o nível de documentação interna do software que facilita a manutenção e a compreensão.

Linhas de código duplicadas:
A duplicação pode indicar problemas de reutilização.

Cobertura:
Basicamente é o percentual de código executado durante os testes automatizados, indica o nível de verificação das funcionalidades do sistema.

NCLOC:
É a quantidade de linhas de código que não são comentários. Isso permite que voce consiga ver o tamanho real do código.

Testes:
Mede a quantidade de testes que foram usados, como o teste de integração e unitário. Demonstra o nível de validação do sistema

Testes errados:
É a quantidade de testes que falharam, basicamente foram testes que não foi executado como o esperado.

Tempo de execução:
Tempo total de execução dos testes automatizados, ajuda a avaliar a eficiência do processo de testes.

Segurança:
Ele avalia o nível de segurança do código, objetivo da métrica é manter o resultado como esperado, sem críticas. Considerando falhas e vulnerabilidades.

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