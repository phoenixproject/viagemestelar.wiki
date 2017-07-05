###### padroes_de_projeto

No diagrama abaixo é destacado o padrão de projeto método fábrica que foi utilizado para melhorar a coesão e diminiuir o acoplamento entre as clases do sistema. O pode-se notar a classe FabricaDeFormatos cria os objetos FormatoPng, FormatoJpeg e FormatoGif tirando a dependencia entre a classes Main e essas classes. Vale ressaltar que o padrão utiliza um Interface Formato para diminiuir o acoplamento entre as classes.

![Alt text](https://github.com/felipefo/poo2/blob/master/Padroes_de_Projeto/Cria%C3%A7%C3%A3o/metodo_fabrica/ImagemMetodoFabrica/padrao_metodo_fabrica_conversao_imagem.png)

O padrão foi utilizado para resolver o problema de .....

O padrão foi utilizado para resolver o problema de .....

# Descrição dos padrões de projeto utilizados

### Padrão: Fachada
**Onde foi utilizado:** Projeto ViagemEstelar.CCI: Camada de Controle de Interface.  

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_padrao_projeto_fachada.png?raw=true "Diagrama de Padrão Fachada")

**Justificativa:** o sistema tem diversas requisições geradas a partir das views (na Camada de Interface Humana) e que são direcionadas para um único controller (fazendo o papel de fachada) que instancia determinada determinada classe ou redireciona para determinada camada baseado no tipo de requisição centralizada que recebe.

### Padrão: DAO 
**Onde foi utilizado:** Projeto ViagemEstelar.CGD: Controle de Gerência de Dados.  

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_padrao_projeto_dao.png?raw=true "Diagrama de Arquitetura DAO")

**Justificativa:** o padrão Data Access Objeto é utilizado para separar lógica de negócio da camada de persistência de dados e foi especialmente escolhido para centralizar todas as operações básicas de inserção, remoção, listagem e alteração de dados numa só classe genérica (GenericDao) utilizando reflection.

### Padrão: Método Fábrica 
**Onde foi utilizado:** Projeto ViagemEstelar.CGT: Camada de Gerência de Tarefa.  

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_padrao_projeto_metodo_fabrica.png?raw=true "Diagrama de Método Fábrica")

**Justificativa:** Como todas as requisições feitas para se obter uma combinação entre tipos de nave e tipos de arma distintos recebam o a chave primária de cada um tipo, foi decidido pela utilização de uma fábrica de combinações de tipos de nave e de arma a partir da classe AplCombinacao que fabrica esse resultado a partir das chaves que o compõe..

### Padrão: Arquitetura de Projeto
**Onde foi utilizado:** Projeto ViagemEstelar: projeto contendo 6 padrões arquiteturais.  

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_arquitetura_software.png?raw=true "Diagrama de Arquitetura de Software")

**Justificativa:** [Justificativa dos Padrões de Arquitetura de Projeto](https://github.com/phoenixproject/viagemestelar/wiki/Projeto-Detalhado-(Web)#arquitetura_de_software) 