# Sumário

1. [Bem Vindo ao Service Control Center](#1-bem-vindo-ao-service-control-center)

    1.1. [O que é?](#11-o-que-é)

    1.2. [Como Isso Funciona?](#12-como-isso-funciona)

2. [Getting Started](#2-getting-started)

    2.1. [Como Instalar?](#21-como-instalar)

    2.2. [Como Utilizar?](#22-como-utilizar)


3. [Status do Código](#3-status-do-código)

4. [Contribuindo](#4-contribuindo)

5. [Licença](#5-licença)


# 1. Bem vindo ao Service Control Center
## 1.1. O que é?
O Service Control Center é um framework para a gestão de módulos sob demanda. Com ele será possível tornar seus apps "plugáveis", ou seja, você poderá "ligar" e "desligar" partes do seu sistema através de uma central de administração.

## 1.2. Como isso funciona?
### 1.2.1. Tecnologias
Este framework é construído utilizando a linguagem de programação [Python](https://www.python.org/).
![](http://iuryt.github.io/images/pythonlogo.png)

A distribuição, por sua vez, é dada por meio de um Python Index Package (PIP).
![](https://www.twoscoops.co.uk/wp-content/uploads/2015/08/pip-logo.png)


### 1.2.2 Tipo de Framework
O Service Control Center caracteriza-se como um framework _caixa cinza_. O que isso quer dizer? Quer dizer que ele possui elementos de frameworks _caixa branca_ (_white box_) e _caixa preta_ (_black box_).

Framework do tipo caixa branca requerem que o usuário entenda os componentes internos do framework para usá-lo efetivamente. O comportamento, nesse caso, é estendido através da criação de subclasses, utilizando-se da herança.
Isso pode ser observado na interface Module. Esta interface deve ser implementada para que o SCC reconheça suas classes como módulos.

Por outro lado, um framework do tipo caixa preta não exige que o usuário compreenda profundamente seu funcionamento interno. Nota-se que o resto do framework é classificado como caixa preto. Assim que usuário implementar a interface Module e, através do TaskManager, adicioná-las como um módulo, o framework fará o resto do trabalho automaticamente.

![Classes](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/classes.png)

### 1.2.3. Spots
#### 1.2.3.1 Hot Spots
![Hot Spots](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/hot.png)
#### 1.2.3.2 Frozen Spots
![Frozen Spots](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/frozen.png)

# 2. Getting Started
## 2.1. Como instalar?
Como o Service Control Center será distribuído através de pacotes PIP, sua instalação torna-se bastante simplificada.

Para começar, é necessário instalar o gerenciador de pacotes python, PIP:
```bash
$ sudo apt-get install python-pip
```

Após isso, instale o SCC.
```bash
$ pip install module_control
```

## 2.2. Como Utilizar?
Após instalar, implemente a interface _Module_ nas classes desejadas.

```python
class MinhaClasse(Module):
  ...
```

Deve-se utilizar o TaskManager agora para "avisar" ao SCC que seu módulo foi criado;
```bash
$ mc_set_module caminho/para/o/meu/módulo
```
 

# 3. Status do Código
<p align="center">

[![codebeat badge](https://codebeat.co/badges/403ef07c-c97d-4431-a326-fa5ffd58f980)](https://codebeat.co/projects/github-com-desenho-sw-g5-service_control-master)
[![Build Status](https://travis-ci.org/desenho-sw-g5/service_control.svg?branch=master)](https://travis-ci.org/desenho-sw-g5/service_control)
[![Coverage Status](https://coveralls.io/repos/github/desenho-sw-g5/service_control/badge.svg)](https://coveralls.io/github/desenho-sw-g5/service_control)

</p>

# 4. Contribuindo
O processo de contribuição pode ser encontrado [aqui](https://github.com/desenho-sw-g5/service_control/blob/devel/CONTRIBUTING.md). 

# 5. Licença
O Service Control Center é lançado sob a [licença MIT](https://opensource.org/licenses/MIT). Isto significa que o código fonte pode ser lido, baixado, modificado, redistribuído sem problema algum!