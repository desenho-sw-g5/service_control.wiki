# Sumário

1. [Bem Vindo ao Service Control Center](#1-bem-vindo-ao-service-control-center)

    1.1. [O que é?](#11-o-que-é)

    1.2. [Como Isso Funciona?](#12-como-isso-funciona)

2. [Getting Started](#2-getting-started)

    2.1. [Como Instalar?](#21-como-instalar)

    2.2. [Como Instanciar?](#22-como-instanciar)


3. [Status do Código](#3-status-do-código)

4. [Licença](#4-licença)


# 1. Bem vindo ao Service Control Center
## 1.1. O que é?
O Service Control Center é um framework para a gestão de módulos sob demanda. Com ele será possível tornar seus apps "plugáveis", ou seja, você poderá "ligar" e "desligar" partes do seu sistema através de uma central de administração.

## 1.2. Como isso funciona?
### 1.2.1. Tecnologias
Este framework é construído utilizando a linguagem de programação [Python](https://www.python.org/), utilizando-se o [Virtual Env](https://virtualenv.pypa.io/en/stable/) para criar ambientes isolados.
![](http://blog.aeguana.com/wp-content/uploads/2015/06/python-virtualenv.jpg)

Além disso, é utilizado o framework de desenvolvimento web [Django](https://www.djangoproject.com/).



<img src="https://www.fullstackpython.com/img/logos/django.png" width="700px"/>



### 1.2.2 Tipo de Framework
### 1.2.3. Spots
#### 1.2.3.1 Hot Spots
#### 1.2.3.2 Frozen Spots
<Mostrar diagrama de classe>
<Mostrar diagrama de pacotes>

# 2. Getting Started
## 2.1. Como instalar?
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

## 2.2. Como instanciar?

# 3. Status do Código
<p align="center">

[![codebeat badge](https://codebeat.co/badges/403ef07c-c97d-4431-a326-fa5ffd58f980)](https://codebeat.co/projects/github-com-desenho-sw-g5-service_control-master)
[![Build Status](https://travis-ci.org/desenho-sw-g5/service_control.svg?branch=master)](https://travis-ci.org/desenho-sw-g5/service_control)
[![Coverage Status](https://coveralls.io/repos/github/desenho-sw-g5/service_control/badge.svg)](https://coveralls.io/github/desenho-sw-g5/service_control)

</p>

# 4. Licença
O Service Control Center é lançado sob a [licença MIT](https://opensource.org/licenses/MIT). Isto significa que o código fonte pode ser lido, baixado, modificado, redistribuído sem problema algum!