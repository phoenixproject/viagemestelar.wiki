# Análise de Sistemas

###### analise_de_sistemas

## Subsistemas

###### subsistemas

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_de_subsistemas.png?raw=true "Diagrama de Subsistemas")

# Diagramas de Casos de Uso

###### diagramas_de_caso_de_uso

Diagrama de Caso de Uso do jogo: Escolher Jogar

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Escolher Jogar | 
| Objetivo: |  |
| RFs: | RF02 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 1 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento de usuários e do game prontos. | 
| Frequência de uso: | Toda a vez em que alguém precisar acessar o jogo. | 
| Campos: | Jogar, Opções, Login. | 
| Fluxo Principal: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Jogar. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | - |
| Validações | - | 

Protótipo de tela inicial:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/01_tela_inicial_cliente.png?raw=true "Tela Inicial - Cliente - Escolher Jogar")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_tela_inicial_cliente.png?raw=true "Caso de Uso - Logar no Jogo)")

Diagrama de Caso de Uso do jogo: Parametrizar Jogo

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Parametrizar Jogo | 
| Objetivo: |  |
| RFs: | RF01, RF03, RF13 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 1 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento de usuários e do game prontos. | 
| Frequência de uso: | Toda a vez em que alguém precisar alterar parâmetros do jogo. | 
| Campos: | Jogar, Opções, Login. | 
| Fluxo Principal: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Opções. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | - |
| Validações | - | 

Protótipo de tela de login:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/01_tela_inicial_cliente.png?raw=true "Tela Inicial - Cliente - Parametrizar Jogo")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_tela_inicial_cliente.png?raw=true "Caso de Uso - Logar no Jogo)")

Diagrama de Caso de Uso do jogo: Escolher Login

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Escolher Login | 
| Objetivo: |  |
| RFs: | RF13 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 1 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento de usuários pronta. | 
| Frequência de uso: | Toda a vez em que alguém precisar acessar o jogo. | 
| Campos: | Jogar, Opções, Login. | 
| Fluxo Principal: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Login. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | - |
| Validações | - | 

Protótipo de tela de inicial:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/01_tela_inicial_cliente.png?raw=true "Tela Inicial - Cliente - Escolher Login")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_tela_inicial_cliente.png?raw=true "Caso de Uso - Logar no Jogo)")

Diagrama de Caso de Uso do jogo: Logar no Cliente

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Logar no cliente | 
| Objetivo: | Efetuar login no sistema para validar as informações do usuário no servidor |
| RFs: | RF12 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 2 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento de usuários pronta. | 
| Frequência de uso: | Toda a vez em que for necessário o envio e recebimento de informações do servidor. | 
| Campos: | email e password. | 
| Fluxo Principal: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela de login e password é exibida. <br/> c) O usuário digita seu login, password e clica no botão login. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela de login e password é exibida. <br/> c) O usuário digita seu login, password e clica no botão login. <br/> d) O email ou senha digitados estão incorretos. <br/> e) Volta para o item "b" ou clica no botão fazer um novo cadastro |
| Validações | Os campos email e password são tidos como de preenchimento obrigatórios. | 

Protótipo de tela de login:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/02_tela_login_cliente.png?raw=true "Tela de Login - Cliente")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_logar_jogo_cliente.png?raw=true "Caso de Uso - Logar no Jogo)")

Diagrama de Caso de Uso do jogo: Alterar Opções no Cliente

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Alterar Opções no cliente | 
| Objetivo: | Alterar nível de dificuldade do jogo |
| RFs: | RF01 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 2 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento de jogo pronta. | 
| Frequência de uso: | Quando se quiser alterar o nível de dificuldade do jogo. | 
| Campos: | nível de dificuldade, voltar para a tela inicial. | 
| Fluxo Principal: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Opções. <br/> d) Em seguida, na tela em que se abrirá ele poderá alterar o nível de dificuldade clicando ao lado do direito da caixa onde está escrito nível de dificuldade e alterando os parâmetros númericos com o teclado. <br/> e) Clica no botão voltar para tela inicial. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | - |
| Validações | O parâmetro nível de dificuldade só permite valores entre 1 e 3 | 

Protótipo de tela de login:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/04_tela_opcoes_jogo.png?raw=true "Tela de opções de Jogo - Cliente")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_alterar_parametros_cliente.png?raw=true "Caso de Uso - Alterar Parâmetros do Jogo)")

Diagrama de Caso de Uso do jogo: Cadastrar Login

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Cadastrar Login | 
| Objetivo: | Cadastrar um novo Login no servidor caso o usuário não tenha um. |
| RFs: | RF14 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 2 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento de jogo pronta. | 
| Frequência de uso: | Quando se quiser alterar o nível de dificuldade do jogo. | 
| Campos: | email, password, botão cadastrar, voltar para a tela inicial. | 
| Fluxo Principal: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Login. <br/> d) Em seguida, na tela em que se abrirá ele poderá cadastrar um novo login clicando no lado inferior direito da tela. <br/> e) O usuário digita seu login e password e clica no botão Cadastrar. <br/> f) Clica no botão voltar para a tela inicial. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção 1: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Login. <br/> d) Em seguida, na tela em que se abrirá ele poderá cadastrar um novo login clicando no lado inferior direito da tela. <br/> e) O usuário digita seu login e password e clica no botão Cadastrar. <br/> f) É informado que o email cadastrado tem formato inválido. |
| Fluxo de Exceção 2: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Login. <br/> d) Em seguida, na tela em que se abrirá ele poderá cadastrar um novo login clicando no lado inferior direito da tela. <br/> e) O usuário digita seu login e password e clica no botão Cadastrar. <br/> f) É informado que o email já está cadastrado na base de dados. |
| Fluxo de Exceção 3: | a) O usuário (jogador) mandar executar o aplicativo do jogo. <br/> b) Uma tela cotendo os itens Jogar, Opções e Login é exibida. <br/> c) O usuário clica no link Login. <br/> d) Em seguida, na tela em que se abrirá ele poderá cadastrar um novo login clicando no lado inferior direito da tela. <br/> e) O usuário digita seu login e password e clica no botão Cadastrar. <br/> f) É informado que a senha não contém número de caracteres mínimos necessários. |
| Validações | O campo password não aceita senha com míninos de 6 caracteres e de máximo 20. | 

Protótipo de tela de cadastro de login:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/03_tela_cadastro_login_cliente.png?raw=true "Tela de Cadastro de Jogo - Cliente")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_alterar_parametros_cliente.png?raw=true "Caso de Uso - Alterar Parâmetros do Jogo)")

Diagrama de Caso de Uso do jogo: Atirar com a Nave

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Atirar com a Nave | 
| Objetivo: |  |
| RFs: | RF04, RF05 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 1 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento do game pronto. | 
| Frequência de uso: | Toda a vez em que alguém precisar iniciar uma nova partida. | 
| Campos: | - | 
| Fluxo Principal: | a) O usuário (jogador) controle a nave a partir das setas do teclado e atira nos inimigos com o a tecla espaço. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | a) O usuário (jogador) controle a nave a partir das setas do teclado e atira nos inimigos com o a tecla espaço. <br/> b) Ao encostar em alguma nave ou asteroid a nave do jogador é destruída. |
| Validações | - | 

Protótipo de tela do jogo:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/05_tela_jogo_cliente.png?raw=true "Tela Inicial - Cliente - Atirar com a Nave")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_atirar_nave_cliente.png?raw=true "Caso de Uso - Atirar com a Nave)")

Diagrama de Caso de Uso do jogo: Ver ranking do jogo

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Ver ranking do jogo | 
| Objetivo: |  |
| RFs: | RF06 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 4 |
| Pré condições: | O sistema deve estar estruturado com toda a rotina que diz respeito ao gerenciamento do game. | 
| Frequência de uso: | Toda a vez em que alguém acabar uma partida. | 
| Campos: | - | 
| Fluxo Principal: | a) O usuário (jogador) controle a nave a partir das setas do teclado e atira nos inimigos com o a tecla espaço. b) Ao completar chegar no fim da fase a tela do jogo se fecha mostrando sua pontuação. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | a) O usuário (jogador) controle a nave a partir das setas do teclado e atira nos inimigos com o a tecla espaço. <br/> b) Ao encostar em alguma nave ou asteroid a nave do jogador é destruída. |
| Validações | - | 

Protótipo de Ranking:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/06_fim_jogo_cliente.png?raw=true "Tela De Ranking - Cliente - Ver ranking do jogo")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_ver_ranking_jogo_cliente.png?raw=true "Caso de Uso - Atirar com a Nave)")

Diagrama de Caso de Uso do jogo: Logar no Servidor

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Logar no Servidor | 
| Objetivo: | Efetuar login no sistema para validar as informações do usuário no servidor |
| RFs: | RF09 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 3 |
| Pré condições: | O sistema do servidor deverá estar estruturado com todas as suas rotinas e hospedado em algum site. | 
| Frequência de uso: | Toda a vez em que um usuário desejar se logar no servidor. | 
| Campos: | email e password. | 
| Fluxo Principal: | a) O usuário (jogador) digita o endereço do site do jogo no navegador. <br/> b) Uma tela de login e password é exibida. <br/> c) O usuário digita seu login, password e clica no botão login. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | a) O usuário (jogador) digita o endereço do site do jogo no navegador. <br/> b) Uma tela de login e password é exibida. <br/> c) O usuário digita seu login, password e clica no botão login. <br/> d) O email ou senha digitados estão incorretos. <br/> e) Volta para o item "b" ou clica no botão fazer um novo cadastro |
| Validações | Os campos email e password são tidos como de preenchimento obrigatórios. | 

Protótipo de tela de login:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/07_tela_login_servidor.png?raw=true "Tela de Login - Servidor")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_logar_servidor.png?raw=true "Caso de Uso - Logar no Servidor)")

Diagrama de Caso de Uso do jogo: Ver ranking do jogo no servidor

| Atributo | Valor |
| --- | --- | 
| Nome do Caso de Uso | Ver ranking do jogo no servidor | 
| Objetivo: |  |
| RFs: | RF08 |
| Atores: | Usuário (jogador) | 
| Prioridade: | 4 |
| Pré condições: | O sistema deve estar hospedado em um servidor e estruturado com rotina que recebe dados vindos do cliente, bem como as tela de grid para exibir as informações. | 
| Frequência de uso: | Toda a vez em que alguém se logar no servidor e clicar em dados das partidas. | 
| Campos: | - | 
| Fluxo Principal: | a) O usuário (jogador) controle a nave a partir das setas do teclado e atira nos inimigos com o a tecla espaço. <br/> b) Ao completar chegar no fim da fase a tela do jogo se fecha mostrando sua pontuação. | 
| Fluxo Alternativo: | - | 
| Fluxo de Exceção: | a) O usuário (jogador) controle a nave a partir das setas do teclado e atira nos inimigos com o a tecla espaço. <br/> b) Ao encostar em alguma nave ou asteroid a nave do jogador é destruída. |
| Validações | - | 

Protótipo de Ranking:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_PROTOTIPO/08_dados_servidor.png?raw=true "Tela De Ranking - Servidor - Ver ranking do jogo no servidor")

Digrama de Caso de Uso:

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_caso_de_uso_ver_ranking_jogo_servidor.png?raw=true "Caso de Uso - Ver ranking no servidor)")

# Modelo Conceitual

###### modelo_conceitual

(Subsistema Cliente) Modelo Conceitual representando a rotina do Usuário no Cliente.

###### modelo_conceitual_cliente

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_modelo_conceitual_cliente_usuario.png?raw=true "Modelo Conceitual - Cliente (Usuario)")

(Subsistema Servidor) Modelo Conceitual representando a rotina do Usuário no Servidor.

###### modelo_conceitual_usuario_servidor

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_modelo_conceitual_servidor_usuario.png?raw=true "Modelo Conceitual - Cliente (Usuario)")

(Subsistema Servidor) Modelo Conceitual representando a rotina do Administrador no Servidor.

###### modelo_conceitual_administrador_servidor

![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_modelo_conceitual_servidor_administrador.png?raw=true "Modelo Conceitual - Cliente (Usuario)")

<br>
protótipos: https://balsamiq.com/products/mockups/
fonte: https://pt.slideshare.net/natanaelsimoes/descrio-formal-de-casos-de-uso