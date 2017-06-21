# Definição da arquitetura de software  
## Diagramas para exemplificar a solução  
<!--### Diagrama de Projeto de Domínio a partir do EDMX do Entity Framework no modelo Database First.-->

# Arquitetura_de_Software

### CDP - Camada de Domínio do Problema

Projeto responsável por abrigar as classes que representam o contexto do domínio do problema. As classes dessa camada são utilizadas por todo o projeto.

### CGD - Camada de Infraestrutura ou DAO

Projeto que contém a chamada camada DAO (Data Access Object). Nela estão contidos as classes do sistema responsável por fazer a interlocução entre banco de dados e gerência de dados.

Este projeto segue o padrão chamado de modelo de Domínio e trabalha com o modo de mapeamento de classes do pacote DotNet chamado Database First. Modalidade em que a criação das classes do Domínio são criadas a partir do modelo utilizado no banco de dados.

### CGT - Camada de Gerência de Tarefa

Projeto baseado no chamado Controle de Gerência de Tarefa (CGT no modelo MVC), na qual se encontra a regra de negócio do sistema. Sua função principal é intermediar as requisições feitas por outros projetos para que não tenham acesso direto a camada de repositório de dados. É o local onde a Regra de Negócio do sistema é aplicada.

### CIH/CCI - Camada de Interface Humana ou Interface com o Usuário e Camada de Controle de Interface

Projeto responsável pela interface com o usuário. Neste caso em específico ela é divida em dois projetos, um responsável pelas telas do sistema e outra por intermediar a comunicação das telas com a camada de gerência de tarefas.

### WS - Camada de Webservice

O Projeto de Webservice é responsável por levar até a camada de gerência de tarefa todas as requisições vindas do cliente.ao servidor.