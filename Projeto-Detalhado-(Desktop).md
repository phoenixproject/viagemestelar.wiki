# Definição da arquitetura de software  

###### diagrama_para_exemplificar_a_solução  

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_arquitetura_software.png?raw=true "Diagrama de Arquitetura de Software")

# Padrão de Lógica de Negócio

###### padrao_de_logica_negocio

### Modelo de Domínio

Justificativa do Uso: o modelo de domínio se baseia na existência de classes que já tem acesso ao de banco de dados no mesmo local onde é definido domínio e limitando-se a transações que utilizam apenas a este. Portanto no projeto Desktop este modelo é utilizado, pois para que exista a iteração/integração entre a ferramenta engine Unity e o código C# é necessário que as classes associadas na Engine tenham atributos da classe, e consequentemente todo acesso da ferramenta sempre será a partir da classe de domínio. Visto isso, será a partir dessas classes que o acesso a gerência de tarefas (como acesso a web services) serão feitas, impondo a si mesmo a responsabilidade de tomada de decisões.

### Roteiro de Transação

Justificativa do não Uso: o modelo de roteiro de transação baseia-se na aplicação de casos de uso da regra de negócio. O não uso de classes Apl (de aplicação) neste cliente desktop dá-se pelo fato de que todas as requisições feitas para o controle de gerência de tarefa são a partir de classes de domínio..

# Arquitetura de Software

###### arquitetura_de_software

## Cliente

Este projeto segue o padrão chamado de modelo de Domínio e trabalha com o modo de mapeamento de classes do pacote DotNet chamado Database First. Modalidade em que a criação das classes do Domínio são criadas a partir do modelo utilizado no banco de dados.

### CIH/CCI/CDP - Camada de Interface Humana ou Interface com o Usuário, Camada de Controle de Interface e Camada de Domínio do Problema

Projeto responsável pela interface com o usuário (CIU). Neste caso em específico ela também é divida em dois projetos, um responsável pela tela do jogo e outro por intermediar a comunicação das telas com a camada de gerência de tarefas, que por sua vez, especificamente na engine Unity, a camada de Domínio de Problema trabalha integrada a Camada de Controle de Interface.

### CGT - Camada de Gerência de Tarefa

Na camada de Lógica de Negócio (CLN) Projeto baseado no chamado Controle de Gerência de Tarefa (CGT no modelo MVC), na qual se encontra a regra de negócio do sistema. Sua função principal é intermediar as requisições feitas por outros projetos para que não tenham acesso direto a camada de repositório de dados (como no servidor). É o local onde a Regra de Negócio do sistema é aplicada.

### CS - Camada de Serviço

O cliente Unity não possui a Camada de Gerência de Dados (CGD), portanto todo o papel de consulta e inserção de dados é assumido pelo projeto de Webservice, que é responsável por levar até a Camada de Serviço do servidor todas as requisições vindas a partir do mesmo.