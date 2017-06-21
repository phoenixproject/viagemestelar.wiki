# Introdução e motivação

O projeto Viagem Estelar guarda os dados num banco de dados disponível via webservice e utiliza-se de banco de dados MySQL Server.  

# Mini-Mundo

<!--[Descrição do Mini-Mundo](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#mini-mundo)-->

# Interface

<!--[Telas do Sistema Mobile](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile)-->

# Modelo Conceitual
## Notação Entidade Relacionamento
<!--![Modelo Conceitual](http://i.imgur.com/wTWrzs3.jpg)-->

## Notação UML
<!--![diagrama de classe](http://i.imgur.com/1grgBpM.png)-->

# Decisões de projeto
* Imagem: decidimos guardar as imagens em uma tabela separada. Na verdade, não guardamos a imagem no banco de dados, e sim o path onde esta imagem pode ser encontrada no diretório do servidor
* Participante_Aprender, Participante_Ensinar e Participante_Hobbie: escolhemos centralizar os itens numa única tabela e guardar as relações em tabelas separadas para facilitar a utilização do banco nas funções de match do aplicativo mobile e aumentar a clareza na visualização do banco
* Usuario: escolhemos centralizar o login tanto de participante quanto NAC em uma única tabela, para facilitar modularizar o código e a aplicação de criptografia no futuro
* Area_atuação: resolvemos guardar as áreas de atuação dos NAC separadamente para facilitar a criação de relações entre NAC's num projeto futuro

# Descrição dos dados
### Usuário
Esta tabela guarda os dados básicos de um usuário qualquer.  
* email: guarda o email de um usuário, utilizado para fazer login no sistema
* senha: guarda a senha do usuário  

### Participante
Esta tabela guarda os dados de um participante registrado no aplicativo mobile.  
* nome: guarda o nome de um participante
* dt_nascimento: guarda a data de nascimento de um participante
* telefone: guarda o telefone de um participante
* geolocalização: guarda a localização atual de um participante
* imagem: guarda a fotografia de um participante  

### Item
Esta tabela guarda os diversos tipos de preferências de cada participante.  
* nome: guarda o nome de um item (futebol, violão, php, etc)  

### NAC
Esta tabela guarda os NAC's de cada campus do IFES.  
* nome_representante: guarda o nome do responsável por um NAC
* telefone: guarda o telefone de contato do NAC  

### Campus
Esta tabela guarda os diversos campus do IFES.  
* local: guarda o nome do local onde fica o respectivo campus do IFES  

### Area_atuação
Esta classe guarda as diversas áreas de atuação dos NAC.  
* nome: guarda uma área de atuação de um NAC  

### Participante_Hobbie, Participante_Aprender e Participante_Ensinar
Estas tabelas guardam as diferentes relações entre participantes e itens.  

### Nac_Area_Atuação
Esta tabela guarda as relações entre NAC's e áreas de atuação.

# Modelo Lógico
![Modelo Lógico](http://i.imgur.com/lVSTcEA.jpg)

# Modelo Físico
O SQL de criação do banco pode ser encontrado no [GitHub forkado do Prof. Moisés](https://github.com/cayodonatti/Topicos-Trabalho-BD2). O nome do arquivo é CreateDBPostgres.sql.


# Insert Aplicado nas Tabelas do Banco de Dados

## Detalhamento das Informações  

<!--O nosso grupo optou por construir nossa própria biblioteca de geração de dados, focada diretamente no escopo do nosso trabalho. Para tal, foram utilizados três listas contendo todos os nomes, nomes do meio e sobrenomes registrados nos Estados Unidos.  

Essa biblioteca gera objetos do tipo participante (utilizados pelo sistema mobile para trabalhar com os participantes inscritos no aplicativo), e foi implementado um cursor para cada banco onde são feitas a carga de dados para o banco.  
Nosso grupo optou por fazer a carga utilizando as funções que serão posteriormente citadas, construídas especificamente para ser utilizadas em testes. Essas funções fazem verificação de dados no banco para validar uma inserção, por isso são bem mais lentas que um INSERT cru.  

O tempo para executar o insert inicial foi de 31 horas. Foram inseridos 250 mil participantes, cada um gerando um total de 1 milhão de linhas em cada uma das três tabelas de relações entre participante/item.  
Após diversas otimizações nas procedures visando aumento na performance, o tempo total para inserir a mesma quantidade de dados foi o seguinte:  

![Tempo total](http://i.imgur.com/8co2DRp.png)  

Lembrando que a segunda carga foi feita com o banco já populado, enquanto a primeira foi feita com o banco vazio. Logo, o tempo pós-otimização poderia ser ainda menor!  
Já no SQL Server, tivemos o seguinte resultado:  

![](http://i.imgur.com/T6CiZNA.png)  
Diferença razoável, né?  

Os arquivos de nomes podem ser obtidos no link http://www.outpost9.com/files/WordLists.html.-->

[foo](https://github.com/phoenixproject/viagemestelar/wiki/Banco-de-Dados---MySQL-Server/foo)
## Inclusão do Script para criação de tabela e inserção dos dados  

<!--O script de geração de dados está neste repositório do github, na pasta [MimAcher.GeradorDados](https://github.com/gmatozinho/MimAcher/tree/master/MimAcher.GeradorDados). O script de inserção está em [MimAcher.Postgres](https://github.com/gmatozinho/MimAcher/tree/master/MimAcher.Postgres). Conforme dito anteriormente, os Insert's foram feitos utilizando as functions do banco, que serão detalhadas posteriormente.-->
