# 1 Considerações Iniciais

Este documento descreve o processo de instalação do Lemonade, particularmente referente aos módulos **Juicer, Stand, Tahiti, Limonero** e **Caipirinha**. Antes de baixar esses módulos recomenda-se a criação de um novo diretório fora da pasta /home para alocá-los. Como exemplo foi criado um novo diretório intitulado tutorial dentro do caminho /scratch/robson.campelo ([Figura 1](fig/fig1.png)). Os processos de download e execução dos módulos do Lemonade são detalhados na [Seção 2](#2-download-e-execu%C3%A7%C3%A3o-dos-m%C3%B3dulos).

![Figura 1](fig/fig1.png)

Figura 1
## 1.1 Instalação do Docker
Instale a Docker Engine e o Docker Compose de acordo com seu sistema operacional de acordo com seguintes guias oficiais:
1. [Docker Engine](https://docs.docker.com/engine/install/)
2. [Docker Compose](https://docs.docker.com/compose/install/)
# 2 Download e Execução dos Módulos

Para se baixar os módulos do Lemonade deve-se acessar seus respectivos repositórios
no github por meio da URL: https://github.com/eubr-bigsea. Não há uma ordem
específica para baixar os módulos, apenas por convenção este tutorial seguirá seguinte
ordem:

1. Stand
2. Tahiti
3. Juicer
4. Limonero
5. Capirinha

## 2.1 Stand

Ao acessarmos o repositório do Stand no github (https://github.com/eubr-bigsea/stand) devemos localizar endereço para clonagem do módulo ([Figura 2](fig/fig2.png)). Esse endereço será utilizado para execução do comando git clone para realizar a clonagem do repositório
remoto para o repositório local.
Para realizar a clonagem do repositório do Stand iremos utilizar como repositório local
o mesmo diretório tutorial mostrado na Seção 1 e o comando `git clone https://github.com/eubr-bigsea/stand.git`
([Figura 3](fig/fig3.png)).

![Figura 2](fig/fig2.png)

Figura 2

![Figura 3](fig/fig3.png)

Figura 3

Importante: Ao realizar a clonagem para o repositório local, ele estará configurado para
o ramo de desenvolvimento (branch) main do projeto. É importante antes de realizar
alterações no código criar uma branch (comando `git branch \<nome-da-branch\>`). A
Figura 4 mostra um exemplo de como foi criada uma branch dentro do diretório stand,
e a seguir foi feita a mudança da base de trabalho para a branch (comando `git checkout <nome-da-branch>`). O comando git branch mostra qual base de trabalho que está
ativa.

```git branch <nome-da-branch> #Cria uma nova branch```

```git checkout <nome-da-branch> #Altera a base de trabalho para a nova branch```

```git branch #Mostra a branch que está ativa```

![Figura 4](fig/fig4.png)

Figura 4

## 2.1.1 Criação do ambiente virtual

A etapa seguinte é a criação de um ambiente virtual para realizar as operações no módulo (instalação das bibliotecas e execução do módulo). Esse ambiente virtual deve ser
compatível com a versão do Python em que está configurado cada módulo. Para criar
um ambiente virtual utilizamos o comando virtualenv. Como estamos no módulo Stand,
a versão que ele está utilizando é o Python 3, portanto, além do comando acima deve-se
informar um parâmetro adicional apontando para o local de instalação dessa versão do
Python 3 (`virtualenv -p /usr/bin/python3 \<nome-do-ambiente\>`).
A [Figura 5](fig/fig5.png) mostra a criação do ambiente virtual intitulado venv dentro do diretório
stand. A seguir é mostrado o comando de ativação do ambiente virtual (source venv/bin/activate).
**OBS.**: para desativar o ambiente virtual basta apenas digitar o comando deactivate.
**OBS2:** O comando `virtualenv -p /usr/bin/python3 \<nome-do-ambiente\>` pode ser substituido por
`python3 -m venv \<nome-do-ambiente\>`

` virtualenv -p /usr/bin/python3 \<nome-do-ambiente\>` #Cria um ambiente virtual

`source \<nome-do-ambiente\> /bin/activate` Ativa o ambiente virtual

Para execução do módulo Stand é necessária a instalação das dependências que estão
no arquivo requirements.txt. Com o ambiente virtual ativado, a [Figura 6](fig/fig6.png) mostra a utilização do comando de instalação das dependências para o Python 3 a partir da leitura
do arquivo requirements.txt (`pip3 install -r requirements.txt`).

`pip3 install -r requirements.txt` #Instala as bibliotecas para o Python 3

![Figura 5](fig/fig5.png)

Figura 5

![Figura 6](fig/fig6.png)

Figura 6

Por fim, iremos executar o módulo Stand utilizando a linha de comando abaixo. Essa
linha de comando ativa o arquivo de configuração stand.yaml, entretanto, por motivo de
segurança este arquivo não se encontra no github devendo ser construído para execução
do Stand. OBS.: Caso o arquivo de configuração esteja localizado no diretório anterior,
altera-se no comando abaixo: =../conf/stand-config.yaml.

`PYTHONPATH=. STAND\_CONFIG=conf/stand-config.yaml python stand/app.py`

## 2.2 Tahiti

O processo de download e execução do módulo Tahiti é idêntico ao do Stand. Desse modo,
a lista abaixo resumidamente enumera os passos necessários reportando-se aos mesmos
exemplos mostrados na Seção 2.1.

1. Realizar a clonagem do repositório remoto do Tahiti para o repositório local (mesmo
   diretório criado na Seção 1), utilizando o comando: `git clone https://github.com/eubr-bigsea/tahiti.git` (ver exemplo na [Figura 3](fig/fig3.png)).
2. Acessar o diretório do tahiti, criar uma branch e realizar a mudança da base de
   trabalho para a nova branch (ver exemplo na [Figura 4](fig/fig4.png)).
3. Criar e ativar um ambiente virtual dentro do diretório tahiti (ver exemplo na
   [Figura 5](fig/fig5.png)).

4. Instalar as bibliotecas do módulo tahiti localizadas no arquivo requirements.txt (ver
   exemplo na Figura 6).
5. Executar o módulo do tahiti utilizando o comando:
   `PYTHONPATH=. TAHITI_CONFIG=<docker lemonade root>tahiti/conf/tahiti-config.yaml python tahiti/app.py`
   (É necessário antes construir o arquivo de configuração conf/tahiti-config.yaml ).

## 2.3 Juicer

O processo para instalação do módulo Juicer apresenta algumas diferenças dos módulos
anteriores. Essas diferenças referem-se à necessidade de instalação do Apache Spark (para
utilização do PySpark), do Redis (serviço de armazenamento de dados na memória) e do
Apache Hadoop (para acessar as bases de dados no HDFS - Hadoop Distributed File
System). As etapas iniciais são idênticas, enumeradas a seguir:

1. Realizar a clonagem do repositório remoto do Juicer para o repositório local (mesmo
   diretório criado na Seção 1), utilizando o comando: `git clone https://github.com/eubr-bigsea/juicer.git` (ver exemplo na [Figura 3](fig/fig3.png)).
2. Acessar o diretório do Juicer, criar uma branch e realizar a mudança da base de
   trabalho para a nova branch (ver exemplo na [Figura 4](fig/fig4.png)).
3. Criar e ativar um ambiente virtual dentro do diretório Juicer (ver exemplo na
   [Figura 5](fig/fig5.png)).
4. Instalar as bibliotecas do módulo Juicer localizadas no arquivo requirements.txt
   (Ver exemplo na [Figura 6](fig/fig6.png)).
5. Instalar o Redis (Ver instruções na Seção 2.3.1).
6. Baixar o Apache Hadoop e configurar as variáveis de ambiente necessárias (Ver
   instruções na Seção 2.3.2).
7. Executar o módulo do juicer utilizando o comando.

`PYTHONPATH=. JUICER_CONFIG=conf/juicer-config.yaml python juicer/runner/server.py -c conf/juicer-config.yaml`

(É necessário antes construir o arquivo de configuração conf/juicer-config.yaml ). 8. Caso você deseje trabalhar com a plataforma Spark, siga as instruções de instalação
e configuração mostradas na Seção 2.3.3.

Um detalhe importante do Juicer é que ele possui um serviço denominado Minion,
utilizado somente quando se deseja gerar o código-fonte final, o qual utiliza o mesmo
ambiente virtual do Juicer. Um minion é ativado para controlar um determinado fluxo de
trabalho (workflow), designado pelo número de ID do workflow. O comando de ativação
de um minion é o seguinte.

**OBS.**: Caso o arquivo de configuração esteja localizado no
diretório anterior, altera-se no comando abaixo: ../conf/juicer-config.yaml.:

`PYTHONPATH=. python juicer/app.py -c conf/juicer-config.yaml -w \<workflow-id\>`

Como o minion default do Juicer não é utilizado, antes da execução do comando acima
deve-se executar outro comando para matar qualquer minion ativo. A linha de comandos
seguinte realiza essa operação e cria um novo minion para a workflow designada pelo ID.

` $ pkill -f minion; pkill -SIGINT -f minion; PYTHONPATH=. python juicer/runner/minion.py -c conf/juicer-config.yaml -w \<workflow-id\>`

### 2.3.1 Instalação do Redis

Como pré-requisitos para a instalação do Redis recomenda-se atualizar os arquivos de
index dos pacotes do apt-get, bem como atualizar os pacotes existentes para as versões
mais recentes por meio dos seguintes comandos:

`$ sudo apt-get update`

`$ sudo apt-get upgrade`

Para a instalação do Redis no Ubuntu, executar o comando abaixo:

`$ sudo apt-get install redis-server`

A seguir deve-se habilitar o Redis a iniciar com o boot do Sistema:

`$ sudo systemctl enable redis-server.service`

### 2.3.2 Instalação do Hadoop

Para instalação do Apache Hadoop deve-se a acessar a página de download: https:
//hadoop.apache.org/releases.html (Binary download) e baixar o arquivo com a dis-
tribuição mais recente (exemplo: hadoop-2.7.0.tar.gz ). Preferencialmente no mesmo di-
retório mostrado na Seção 1 descompactar o arquivo .tgz conforme o exemplo na Figura 8.
Após a descompactação deverá ter sido gerado um diretório com as bibliotecas do Hadoop
(exemplo: hadoop-2.7).

Importante: A versão do Hadoop utilizada pelo Lemonade é compatível apenas como
o Java 8. Após a descompactação do Hadoop, deve-se localizar o arquivo hdfs-site.xml
(ex.: /scratch/robson.campelo/hadoop-2.7/etc/hadoop) e inserir/editar as seguintes
informações:

```
<configuration\>

<property\>

<name\>dfs.client.use.datanode.hostname\</name\>

<value\>true\</value\>

</property\>

</configuration\>
```

Para configurar as variáveis de ambiente recomenda-se criar um arquivo de script
(exemplo: inicia.sh), no qual serão inclusas as variáveis utilizadas pelo Hadoop conforme
o exemplo na [Figura 7](fig/fig7.png).

![Figura 7](fig/fig7.png)

Figura 7

Para criação do script no modo via terminal, utilize o comando vi. Abra o arquivo e
digite: `vi inicia.sh`
Será criado e aberto um arquivo de leitura e escrita. Pressione a tecla i (para ativar
o modo Insert) e, em seguida, digite as variáveis de ambiente e seus respectivos valores
([Figura 7](fig/fig7.png)). OBS.: Na variável HADOOP_HOME observar o caminho para o diretório
descompactado do Hadoop.
Pressione Esc e, depois, digite `:wq`. Pressione a tecla Enter para que o arquivo seja
salvo e o Vim encerrado. Para executar o script digite o comando:

`source inicia.sh`

### 2.3.3 Instalação do Spark

Para instalação do Apache Spark deve-se a acessar a página de download: https:
//spark.apache.org/downloads.html e baixar o arquivo com a distribuição mais re-
cente (exemplo: spark-2.4.3-bin-hadoop2.7.tgz ). Preferencialmente no mesmo diretório
mostrado na Seção 1 deve-se criar um novo diretório para o Spark. Descompactar o
arquivo .tgz conforme o exemplo na Figura 8.

`tar -zxvf <nome-do-arquivo>.tgz #Descompacta o arquivo`

Ao final da descompactação acessamos o diretório (cd ~) onde está localizado o arquivo
.bashrc, no qual iremos definir uma variável de ambiente SPARK_HOME que aponte para
o endereço de instalação do Spark. O comando nano .bashrc permite-nos abrir o arquivo
para edição (Figura 9).
Ao abrirmos o arquivo inserimos ao final do seu conteúdo a seguinte linha de in-
struções: export SPARK_HOME="caminho-para-o-spark", como mostra o exemplo na
Figura 10. Para salvar (Ctrl+S ) e para fechar o arquivo (Ctrl+X ). Por fim, para ativar-
mos essa alteração devemos executar o arquivo utilizando o comando:
`source .bashrc. export SPARK\_HOME="caminho-para-o-spark"` #Configura a variável de ambi-
ente
`source .bashrc ` #Ativa as alterações feitas no arquivo

## 2.4 Limonero

Para execução do módulo Limonero, pode-se utilizar um já existente. No caso, de se
optar pelo download da versão que se encontra no github, siga os seguintes passos.

1. Realizar a clonagem do repositório remoto do Limonero para o repositório local
   (mesmo diretório criado na Seção 1), utilizando o comando:

`git clone https://github.com/eubr-bigsea/limonero.git`

(ver exemplo na Figura 3).

2. Acessar o diretório do limonero, criar uma branch e realizar a mudança da base de
   trabalho para a nova branch (ver exemplo na Figura 4).
3. Criar e ativar um ambiente virtual dentro do diretório limonero (ver exemplo na
   Figura 5)
4. Instalar as bibliotecas do módulo limonero localizadas no arquivo requirements.txt
   (ver exemplo na Figura 6).
5. Executar o módulo do limonero utilizando o comando:

`PYTHONPATH=. LIMONERO\_CONFIG=conf/limonero-config.yaml python limonero/app.py`

(É necessário antes construir o arquivo de configuração conf/limonero-config.yaml ).

## 2.5 Caipirinha

Para execução do módulo Caipirinha, pode-se utilizar um já existente. No caso, de se optar pelo download da versão que se encontra no github, siga os seguintes passos.

1. Realizar a clonagem do repositório remoto do Caipirinha para o repositório local
   (mesmo diretório criado na Seção 1), utilizando o comando: `git clone https://github.com/eubr-bigsea/caipirinha.git` (ver exemplo na Figura 3).
2. Acessar o diretório do caipirinha, criar uma branch e realizar a mudança da base
   de trabalho para a nova branch (ver exemplo na Figura 4).
3. Criar e ativar um ambiente virtual dentro do diretório caipirinha (ver exemplo na
   Figura 5).
4. Instalar as bibliotecas do módulo caipirinha localizadas no arquivo requirements.txt
   (ver exemplo na Figura 6).
5. Executar o módulo do caipirinha utilizando os comandos:

`PYTHONPATH=. CAIPIRINHA\_CONFIG=conf/caipirinha-config.yaml PYTHONPATH=. python caipirinha/app.py`

(É necessário antes construir o arquivo de configuração conf/caipirinha-config.yaml ).

# 3 Considerações Finais

Neste documento foi descrito o processo de instalação de alguns dos módulos do Lemonade. Após a realização desse processo é importante verificar a documentação do Lemonade (https://docs.lemonade.org.br/). Caso você deseje trabalhar com a Plataforma
Spark, recomenda-se seguir a documentação que orienta a criação de um fluxo de trabalho
(https://docs.lemonade.org.br/spark/visualizacao_de_dados/tabela.html).
