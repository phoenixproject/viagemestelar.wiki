# Definição da arquitetura de software  

## Subsistemas

###### subsistemas

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_de_subsistemas.png?raw=true "Diagrama de Subsistemas")

## Diagrama de Arquitetura de Software

###### diagrama_para_exemplificar_a_solução    

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_arquitetura_software.png?raw=true "Diagrama de Arquitetura de Software")

# Padrão de Lógica de Negócio

###### padrao_de_logica_negocio

### Modelo de Domínio

Justificativa de Não Uso: o modelo de domínio se baseia na existência de classes que já tem acesso ao de banco de dados no mesmo local onde é definido domínio e limitando-se a transações que utilizam apenas a este. Portanto o não uso desta lógica de negócio justifica-se pelo fato de existirem serviços externos (web services) que precisam acessar diretamente a área de banco de dados sem utilizar o domínio.

### Roteiro de Transação

Justificativa do Uso: o modelo de roteiro de transação baseia-se na aplicação de casos de uso da regra de negócio. O uso de classes Apl (de aplicação) é utilizado por conta de acesso tanto de web services quanto de camada de interface humana e que dessas originam-se requisições de diferente natureza do domínio do problema.

# Arquitetura de Software

###### arquitetura_de_software

## Servidor

### CDP - Camada de Domínio do Problema

Projeto responsável por abrigar as classes que representam o contexto do domínio do problema. As classes dessa camada são utilizadas por todo o projeto.

### CGD - Camada de Infraestrutura ou DAO

Projeto que contém a chamada camada DAO (Data Access Object). Nela estão contidos as classes do sistema responsável por fazer a interlocução entre banco de dados e gerência de dados.

Este projeto segue o padrão chamado de modelo de Domínio e trabalha com o modo de mapeamento de classes do pacote DotNet chamado Database First. Modalidade em que a criação das classes do Domínio são criadas a partir do modelo utilizado no banco de dados.

### CGT - Camada de Gerência de Tarefa

Projeto baseado no chamado Controle de Gerência de Tarefa (CGT no modelo MVC), na qual se encontra a regra de negócio do sistema. Sua função principal é intermediar as requisições feitas por outros projetos para que não tenham acesso direto a camada de repositório de dados. É o local onde a Regra de Negócio do sistema é aplicada.

### CIH/CCI - Camada de Interface Humana ou Interface com o Usuário e Camada de Controle de Interface

Projeto responsável pela interface com o usuário. Neste caso em específico ela é divida em dois projetos, um responsável pelas telas do sistema e outra por intermediar a comunicação das telas com a camada de gerência de tarefas.

### CS - Camada de Webservice

O Projeto de Webservice é responsável por levar até a camada de gerência de tarefa todas as requisições vindas do cliente.ao servidor.