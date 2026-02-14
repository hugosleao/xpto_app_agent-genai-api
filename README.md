## {{cookiecutter.name}}

{{cookiecutter.description}}

## Pré-requisito

Ter o python instalado na versão **3.9** ou superior e o **pip** instalado. 
Para verificar se possui o python e sua versão instalada utilize um prompt de comando e execute o comando 

`python --version`

E para verificar a versão do pip instalada execute o comando 

`pip --version ou python -m pip --version`

## Criando um ambiente virtual

    *Caso esteja utilizando a WVD talvez não tenha permissão de criar o ambiente virtual e terá que executar diretamente.

Dentro da sua pasta do seu projeto execute no prompt de comando:

`python -m venv env`

Para ativar o ambiente virtual 
* No Linux:
`source env/bin/activate`

* No Windows:
`env\Scripts\Activate`

Para desativar o ambiente virtual 

`deactivate`

## Instalando os pacotes

Depois do ambiente virtual criado instale as dependências do arquivo requirements.txt através do comando:

`python -m pip install -r requirements.txt`

## Executando o projeto

Verifique se o seu terminal está na raiz do projeto e rode a aplicação através do comando:

`python main.py`

- [Documentação de referência Chassi da API Python Cielo](https://jiracielo.atlassian.net/l/cp/n8y2VVaf)
