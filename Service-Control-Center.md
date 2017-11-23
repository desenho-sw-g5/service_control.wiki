# Bem vindo ao Service Control Center
## O que é?
O Service Control Center é um framework para a gestão de módulos sob demanda.

## Como isso funciona?
### Linguagens
Este framework é construído utilizando a linguagem de programação Python, utilizando-se do framework de desenvolvimento web Django.

<Mostrar diagrama de classe>
<Mostrar diagrama de pacotes>

# Getting Started
## Como instalar?
Para começar, é necessário instalar o gerenciador de pacotes python PIP:
```bash
$ sudo apt-get install python-pip
```

Após isso, instale o virtualenv, para possibilitar a criação de ambientes isolados.
```bash
$ sudo pip install virtualenv
```

Crie um ambiente utilizando Python 3.5
```
$ virtualenv nome_do_ambiente -p /usr/bin/python3.5

$ source nome_do_ambiente/bin/activate
```

Vá para a raiz do projeto e instale as dependências necessárias.
```
$ pip install -r requirements/dev.txt
```


## Como instanciar?

## Status do Código
<p align="center">

[![codebeat badge](https://codebeat.co/badges/403ef07c-c97d-4431-a326-fa5ffd58f980)](https://codebeat.co/projects/github-com-desenho-sw-g5-service_control-master)
[![Build Status](https://travis-ci.org/desenho-sw-g5/service_control.svg?branch=master)](https://travis-ci.org/desenho-sw-g5/service_control)
[![Coverage Status](https://coveralls.io/repos/github/desenho-sw-g5/service_control/badge.svg)](https://coveralls.io/github/desenho-sw-g5/service_control)

</p>

## Licença
O Service Control Center é lançado sob a [licença MIT](https://opensource.org/licenses/MIT). Isto significa que o código fonte pode ser lido, baixado, modificado, redistribuído sem problema algum!