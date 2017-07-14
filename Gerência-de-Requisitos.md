## 1 - Motivação e Propósito do Sistema 

###### motivacao_e_proposito

O projeto Viagem Estelar surgiu a partir da necessidade de se construir um jogo não só com características de um shooter, mas também, desejavelmente, de estimular o raciocínio para montar quebra cabeças durante a execução do jogo. Este jogo preza pela simplicidade tanto em uso, quanto descrição.

## 2 - Personas

###### personas

Os usuários deste sistema de jogo prezam prezam pela ação e interação constante que estimule a adrenalina e que também são em sua maioria público casual, pessoas que não tem pretensão de se ater a jogos com histórias longas ou grandes tramas. O público casual gosta de jogar tanto em salas de espera em consultórios médicos, quanto em transportes coletivos apenas com o intuito de se distrair ou passar o tempo.

## 3 - Mini Mundo

###### minimundo

Viagem Estelar se trata de um jogo de tiro no estilo nave (shooter) que permite ao usuário percorrer por um trajeto em um ambiente espacial onde outros inimigos poderão ser abatidos para acumular pontos para abrir caminho durante o jogo e desejavelmente, ao mesmo tempo montar um quebra cabeças, fazer combinações entre tipos de armas e naves distintas, armazenando as pontuações no servidor, bem como os tipos de atividades que estão acontecendo (login, ganhou, perdeu, etc).

O jogo exibe uma nave que percorre o Universo lançado seus tiros em asteróides e naves inimigas com o intuito de ganhar pontuação para serem posteriormente armazenadas em um servidor na internet. Este servidor possui uma área para gerenciamento de dados pessoais que o usuário poderá acessar e que os administradores do sistema poderão retirar relatórios de atividades ou gerenciar atividades do usuário.

## 4 - Requisitos de Usuários

###### requisitos_de_usuarios

### 4.1	Requisitos Funcionais (Histórias de Usuário)

###### requisitos_funcionais

| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | Sendo eu um usuário gostaria de na tela inicial escolher o nível de dificuldade do jogo. | Essencial | 2 |
| RF02 | Como um usuário, quero escolher iniciar o jogo imediatamente a partir da tela principal. | Essencial | 3 |
| RF03 | Sendo eu um usuário, ao entrar no menu de opções do game quero personalizar o máximo que consigo em relação a quantidade de vidas e continue. | Importante | 2 |
| RF04 | Como um usuário eu posso movimentar a nave com as teclas que compõe o direcional do teclado. | Essencial | 1 |
| RF05 | Sendo eu um usuário quero pressionar um botão que "solta" tiros em outros inimigos e asteróides. | Essencial | 1 |
| RF06 | Como um usuário, quero no final do jogo poder ver meu ranking junto com o dos outros usuários. | Importante | 2 |
| RF07 | Para acessar as minhas informações usando o navegador, como um usuário gostaria de apenas digitar meu email e senha. | Importante | 2 |
| RF08 | Sendo eu um usuário quero ter acesso a todas as informações referentes ao que fiz no jogo, minhas conquistas e pontuações. | Importante | 2 |
| RF09 | Como um usuário administrador quero ter acesso a todas as informações referentes feitas no jogo a partir de relatórios num navegador na internet. | Importante | 2 |
| RF10 | Como um usuário quero poder jogar tanto no celular quanto no desktop e te acesso ao mesmo tipo de informação. | Importante | 2 |
| RF11 | Sendo eu um usuário quero poder compartilhar o meu hanking nas redes socias. | Importante | 1 |
| RF12 | Para acessar as minhas informações no jogo, como um usuário gostaria de apenas digitar meu email e senha. | Importante | 2 |
| RF13 | Sendo eu um usuário gostaria de na tela inicial poder escolher se desejo fazer login no servidor ou não. | Essencial | 2 |
| RF14 | Sendo eu um usuário gostaria de fazer um cadastro de meu email e senha na tela login do jogo. | Essencial | 1 |

### 4.2	Requisitos Não Funcionais

###### requisitos_nao_funcionais

| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | Ao escolher o modo para iniciar o jogo o usuário deverá aguardar no máximo 5 segundos até que o jogo se inicie  | Desejável | 3 | Eficiência | RF03 | 
| RNF02 | Ao acessar o endereço na web utilizando o navegador o usuário poderá acessar página de login do sistema que armazena os hankings de todos os usuários.  | Desejável | 3 | Portabilidade | RF07 | 
| RNF03 | Ao testar o acesso a internet utilizando o cliente (jogo), o mesmo não poderá transmitir nenhum erro não tratado ao usuário, delimitando-se apenas a uma mensagem informando que a conexão no existe.  | Desejável | 3 | Disponibilidade | RF07 | 
| RNF04 | A tela de abertura do jogo deverá ter menus de fácil acesso se concentrando em no máximo três e que não se expandam em submenus.  | Desejável | 3 | Usabilidade | RF07 | 
| RNF05 | O jogo será tanto portado para desktop quanto para dispositivos mobile e permitindo o usuário o mesmo nível de interação nas duas plataformas.  | Desejável | 3 | Portabilidade | RF10 | 
| RNF06 | O admnistrador terá facilidade para gerar relatórios devido ao tipo de linguagem utilizada para criação do software no servidor.  | Desejável | 2 | Manutenbilidade | RF09 | 
| RNF07 | O jogo terá um controle simplificado de operações no intuito de facilitar a experiência do usuário.  | Desejável | 3 | Usabilidade | RF01 | 

### 4.3	Regras de Negócio

###### regras_de_negocio

| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | O tamanho da cadeia de caracteres do nome do usuário é de no máximo 40. | Essencial |
| RN02 | O tamanho da cadeia de caracteres da senha do usuário é de no máximo 20. | Essencial |
| RN03 | O usuário não terá seu nome no hanking se não tiver criado seu cadastro. | Essencial |
| RN04 | A cada 100 pontos o usuário ganha uma prêmiação de mais um nível. | Essencial |
| RN05 | O jogador poderá combinar a cada fase um tipo de nave e arma diferentes. | Desejável |