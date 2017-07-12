# Introdução e motivação

O projeto Viagem Estelar guarda os dados num banco de dados disponível via webservice e utiliza-se de banco de dados MySQL Server.  

###### mini-mundo

[Descrição do Mini-Mundo](https://github.com/phoenixproject/viagemestelar/#3_mini_mundo)

# Interface

<!--[Telas do Sistema Mobile](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile)-->

# Modelo Conceitual
## Notação Entidade Relacionamento
![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_modelo_conceitual.png?raw=true "Modelo Conceitual")

## Notação UML
![Alt text](https://github.com/phoenixproject/viagemestelar/blob/master/_MEDIA/diagrama_dominio_problema_servidor.png?raw=true "Diagrama de Classe")

# Decisões de Projeto

###### decisões_de_projeto

* Combinacao: foi decidido que um usuário pode ter uma mescla de tipos de nave e tipos de arma e que estas combinações seriam armazenadas no banco de dados para jogador poder requisitar N tipos de combinações distintas já pré determinadas.
* Tipo_Arma, Tipo_Nave: foi decidido que o jogo terá 3 tipos de arma e 3 tipos de arma que serão expansíveis.
* Usuario: Guardar a informação do usuário diz respeito ter a data de criação do usuário na base de dados, armazenar seu email e password para controle de acesso e saber se qual o nível de acesso este usuário terá no sistema.
* Tipo_Usuario: Guardar as informações do usuário na tabela Usuario apenas com valores números poderia ser uma alternativa, mas isso não resolveria a forma normal para campos multi valorados, portanto a tabela Tipo_Usuario guarda não só o código referente a seu registro, mas também a descrição do tipo de permissão daquele usuário.
* Configuracao: Bem como a tabela Tipo_Usuario, a tabela Configuracao armazena dados referentes a dificuldade do jogo, tanto a descrição do nível de dificuldade, quanto um valor numérico que representa este nível.
* Tipo_Atividade: Toda a vez em que o usuário faz algum tipo de atividade que envolve o servidor, o sistema define qual o tipo de atividade qual o tipo de atividade ele estará fazendo naquele momento, portanto foi decidido que esta tabela irá armazenar a descrição para esta ação..
* Atividade: Foi definido que a tabela Atividade deverá armazenar toda a data quando o usuário fizer algum tipo de movimentação no sistema, bem o tipo de atividade que está fazendo (se é um simples login, se passou de uma fase no jogo, quando acumulou mais pontos, etc).
* Partida: A necessidade desta tabela surgiu para armazenar o total de pontos que o usuário faz a cada partida em que joga, qual a combinação de nave e arma que ele utilizou, qual o nível de dificuldade e a data do acontecimento. A função desta tabela é funcionar como uma espécie de log.

# Descrição dos dados
### Usuario
Esta tabela guarda os dados básicos de um usuário qualquer.  
* cd_usuario: guarda a chave primária contendo o código do usuário;
* email: guarda o email de um usuário, utilizado para fazer login no sistema;
* password: guarda a senha do usuário;  
* dt_criacao: guarda a data de criação do usuário no sistema;
* tp_usuario: armazena a chave que indica o tipo do usuário que faz referência a um nível de permissão de acesso;

### Tipo_Usuario
Esta tabela guarda os dados do tipo de usuário que pode acessar o sistema
* tp_usuario: guarda o código da tabela;
* ds_tp_usuario: guarda a descrição do tipo de permissão de acesso ao sistema;

### Atividade
Esta tabela guarda as informações relativas a quando o usuário se loga no sistema.
* cd_atividade: guarda o código da tabela, a chave primária;
* dt_atividade: guarda a informação de quando a atividade aconteceu no sistema;
* tp_atividade: guarda a chave que faz referência à descrição do tipo de atividade que o usuário está exercendo;

### Tipo_Atividade
Esta tabela guarda as descrição dos tipos de atividades existentes no sistema.
* tp_atividade: guarda a chave primária da tabela;
* ds_tp_atividade: guarda a descrição do tipo de atividade a que se refere o registro;

### Configuracao
Esta tabela guarda informações pertinentes ao nível de dificuldade do jogo;
* cd_configuracao: guarda o código (chave primária) da tabela em questão;
* ds_configuracao: armazena a descrição do nível de dificuldade do jogo;
* nivel_dificuldade: contém o valor númerico que representa um certo nível de dificuldade;

### Partida
Esta tabela guarda as informações referente a todas as partidas que foram finalizadas durante o jogo.
* cd_partida: guarda a chave primária da tabela;
* pontos: guarda os pontos que foram feitos durante aquela partida;
* cd_combinacao: armazena a chave que faz referência a tabela Combinacao;
* cd_configuracao: armazena a chave que faz referência a tabela que guarda o nível de dificuldade da partida;
* cd_atividade: guarda a chave da tabela que armazena informações de login;

### Tipo_Nave
Estas tabela guarda informações do tipo de nave que poderá ser utilizada durante o jogo.
* tp_nave: guarda a chave primária da tabela;
* ds_tp_nave: armazena a descrição que identifica o registro junto a seu código;

### Tipo_Arma
Esta tabela guarda a informação do tipo de arma que pode ser utilizada durante o jogo.
* tp_arma: guarda o código (chave primária) da tabela;
* ds_tp_arma: armazena a descrição do tipo de arma que pode ser utilizada;

### Combinacao
Esta tabela guarda a relação entre tipos de arma e nave.
* cd_combinacao: guarda o código (chave primária) da tabela;
* tp_nave: armazena o código referente a tabela Tipo_Nave;
* tp_arma: guarda o código referente a tabela Tipo_Arma;


# Modelo Lógico

###### modelo_logico

![Modelo Lógico](https://github.com/phoenixproject/viagemestelar/blob/development-cliente/_MEDIA/diagrama_modelo_logico_sql_developer.png)

# Modelo Físico

###### modelo_fisico

## Script de Criação das tabelas e do banco (MySQL Server)

CREATE SCHEMA IF NOT EXISTS `viagemestelar`;
USE `viagemestelar`;

CREATE TABLE IF NOT EXISTS  Tipo_Usuario (
	tp_usuario          integer not null AUTO_INCREMENT,
	ds_tp_usuario       varchar(30) not null,
	PRIMARY KEY(tp_usuario)
);

CREATE TABLE IF NOT EXISTS  Tipo_Nave (
	tp_nave		        integer not null AUTO_INCREMENT,
	ds_tp_nave          varchar(30) not null,
	PRIMARY KEY(tp_nave)
);

CREATE TABLE IF NOT EXISTS  Tipo_Arma (
	tp_arma	            integer not null AUTO_INCREMENT,
	ds_tp_arma	        varchar(30) not null,
	PRIMARY KEY(tp_arma)
);

CREATE TABLE IF NOT EXISTS  Tipo_Atividade (
	tp_atividade        integer not null AUTO_INCREMENT,
	ds_tp_atividade     varchar(30) not null,
	PRIMARY KEY(tp_atividade)
);

CREATE TABLE IF NOT EXISTS  Configuracao (
	cd_configuracao     integer not null AUTO_INCREMENT,
	ds_configuracao     varchar(50) not null,
	nivel_dificuldade 	integer not null,
	PRIMARY KEY(cd_configuracao)
);

CREATE TABLE IF NOT EXISTS Combinacao (
    cd_combinacao       integer not null AUTO_INCREMENT,
    ds_combianacao      varchar(30) not null,
    tp_nave             integer not null,
	tp_arma             integer not null,
	PRIMARY KEY(cd_combinacao)
);

CREATE TABLE IF NOT EXISTS Atividade (
    cd_atividade        integer not null AUTO_INCREMENT,
    dt_atividade        datetime not null,
	cd_usuario			integer not null,
    tp_atividade        integer not null,
	PRIMARY KEY(cd_atividade)
);

CREATE TABLE IF NOT EXISTS Partida (
    cd_partida	        integer not null AUTO_INCREMENT,
	pontos				integer not null,
	inimigos_destruidos	integer not null,
	fases_completadas	integer not null,
	cd_combinacao		integer not null,
	cd_atividade		integer not null,    
	PRIMARY KEY(cd_partida)
);

CREATE TABLE IF NOT EXISTS Usuario (
    cd_usuario          integer not null AUTO_INCREMENT,
    tp_usuario          integer not null,
	email               varchar(70) not null,
	password            varchar(30) not null,
	dt_criacao          date not null, 
	PRIMARY KEY(cd_usuario)
);

ALTER TABLE Combinacao ADD CONSTRAINT FK_Combinacao_Tipo_Nave_tp_nave FOREIGN KEY (tp_nave) REFERENCES Tipo_Nave(tp_nave);
ALTER TABLE Combinacao ADD CONSTRAINT FK_Combinacao_Tipo_Arma_tp_arma FOREIGN KEY (tp_arma) REFERENCES Tipo_Arma(tp_arma);

ALTER TABLE Usuario ADD CONSTRAINT FK_Usuario_Tipo_Usuario_tp_usuario FOREIGN KEY (tp_usuario) REFERENCES Tipo_Usuario(tp_usuario);

ALTER TABLE Atividade ADD CONSTRAINT FK_Atividade_Tipo_Atividade_tp_atividade FOREIGN KEY (tp_atividade) REFERENCES Tipo_Atividade(tp_atividade);
ALTER TABLE Atividade ADD CONSTRAINT FK_Atividade_Usuario_cd_usuario FOREIGN KEY (cd_usuario) REFERENCES Usuario(cd_usuario);

ALTER TABLE Partida ADD CONSTRAINT FK_Partida_Atividade_cd_atividade FOREIGN KEY (cd_atividade) REFERENCES Atividade(cd_atividade);
ALTER TABLE Partida ADD CONSTRAINT FK_Partida_Combinacao_cd_combinacao FOREIGN KEY (cd_combinacao) REFERENCES Combinacao(cd_combinacao);
ALTER TABLE Partida ADD CONSTRAINT FK_Partida_Configuracao_cd_configuracao FOREIGN KEY (cd_configuracao) REFERENCES Configuracao(cd_configuracao);

## Script com inserção de valores iniciais das tabelas 

-- Tabela Tipo_Usuario
insert into Tipo_Usuario values('','Admin');
insert into Tipo_Usuario values('','Usuário');

-- Tabela Tipo_Nave
insert into Tipo_Nave values('','Stardust (E27-01)');
insert into Tipo_Nave values('','Space Discovery (ASX-99)');
insert into Tipo_Nave values('','Super Estellar (D3R-777)');

-- Tabela Tipo_Arma
insert into Tipo_Arma values('','Lasershot');
insert into Tipo_Arma values('','Gun Bomb');
insert into Tipo_Arma values('','Flash Machine Gun');

-- Tabela Tipo_Atividade
insert into Tipo_Atividade values('','Login em Cliente');
insert into Tipo_Atividade values('','Login no Servidor');
insert into Tipo_Atividade values('','Pontução Básica');

-- Tabela Configuracao
insert into Configuracao values('','Easy',1);
insert into Configuracao values('','Medium',2);
insert into Configuracao values('','Hard',3);

## Script para limpeza de todas as tabelas do banco de dados

delete from Usuario;
ALTER TABLE Usuario AUTO_INCREMENT = 0;

delete from Atividade;
ALTER TABLE Atividade AUTO_INCREMENT = 0;

delete from Partida;
ALTER TABLE Partida AUTO_INCREMENT = 0;

delete from Combinacao;
ALTER TABLE Combinacao AUTO_INCREMENT = 0;

delete from Configuracao;
ALTER TABLE Configuracao AUTO_INCREMENT = 0;

delete from Tipo_Atividade;
ALTER TABLE Tipo_Atividade AUTO_INCREMENT = 0;

delete from Tipo_Usuario;
ALTER TABLE Tipo_Usuario AUTO_INCREMENT = 0;

delete from Tipo_Arma;
ALTER TABLE Tipo_Arma AUTO_INCREMENT = 0;

delete from Tipo_Nave;
ALTER TABLE Tipo_Nave AUTO_INCREMENT = 0;

# Dicionário de Dados

###### dicionario_de_dados

## Tabela Tipo_Nave 
#### Coluna: tp_nave
- Descrição: Código do Tipo de Nave
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: ds_tp_nave
- Descrição: Descrição do nome da nave
- Tipo: Varchar
- Tamanho: 30
- Observações NOT NULL

## Tabela Tipo_Arma 
#### Coluna: tp_arma
- Descrição: Código do Tipo de Arma
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: ds_tp_arma
- Descrição: Descrição do nome da arma
- Tipo: Varchar
- Tamanho: 30
- Observações NOT NULL

## Tabela Tipo_Usuario 
#### Coluna: tp_usuario
- Descrição: Código do Tipo de Usuário
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: ds_tp_usuario
- Descrição: Descrição do tipo de usuário
- Tipo: Varchar
- Tamanho: 20
- Observações NOT NULL

## Tabela Tipo_Atividade 
#### Coluna: tp_atividade
- Descrição: Código do Tipo de Atividade
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: ds_tp_atividade
- Descrição: Descrição do tipo de atividade
- Tipo: Varchar
- Tamanho: 30
- Observações NOT NULL

## Tabela Usuario 
#### Coluna: cd_usuario
- Descrição: Código do Usuário
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: email
- Descrição: Guarda o email do usuário
- Tipo: Varchar
- Tamanho: 70
- Observações NOT NULL

#### Coluna: passoword
- Descrição: Armazena a senha do usuário
- Tipo: Varchar
- Tamanho: 30
- Observações NOT NULL

#### Coluna: tp_usuario
- Descrição: Chave que identifica a tabela Tipo_Usuario
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL

## Tabela Atividade 
#### Coluna: cd_atividade
- Descrição: Código da atividade
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: dt_atividade
- Descrição: Guarda a data em que atividade aconteceu
- Tipo: Datetime
- Tamanho: Padrão Datetime
- Observações NOT NULL

#### Coluna: cd_usuario
- Descrição: Armazena a chave que faz referência à tabela Usuario
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL

#### Coluna: tp_atividade
- Descrição: Chave que identifica a tabela Tipo_Atividade
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL

## Tabela Configuracao 
#### Coluna: cd_configuracao
- Descrição: Código da Configuração do Sistema
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: ds_configuracao
- Descrição: Guarda a descrição da configuração
- Tipo: Varchar
- Tamanho: 50
- Observações NOT NULL

#### Coluna: nivel_dificuldade
- Descrição: Armazena o valor número do nível de dificuldade do jogo
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações NOT NULL

## Tabela Partida 
#### Coluna: cd_partida
- Descrição: Código da Partida do Jogo
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: pontos
- Descrição: Guarda a pontuação obtida durante a partida
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações NOT NULL

#### Coluna: cd_combinacao
- Descrição: Chave que identifica a tabela Combinacao
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL

#### Coluna: cd_configuracao
- Descrição: Chave que identifica a tabela Configuracao
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL

#### Coluna: cd_atividade
- Descrição: Chave que identifica a tabela Atividade
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL

## Tabela Combinacao
#### Coluna: cd_combinacao
- Descrição: Código da tabela Combinacao
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

#### Coluna: tp_nave
- Descrição: Chave que identifica a tabela Tipo_Nave
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL

#### Coluna: tp_arma
- Descrição: Chave que identifica a tabela Tipo_Arma
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK, NOT NULL