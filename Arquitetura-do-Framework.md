# Diagrama de Classes
A imagem abaixo representa o diagrama de classes do Service Control Central. O papel de cada classe está descrito a seguir.
![Classes](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/classes.png)

* **ModuleControl:** Essa é a classe responsável pela gerência dos módulos em geral. Ela vai administrar a adição e remoção dos módulos e a as chamadas de métodos destes. 
* **ModuleStore:** Esta classe é responsável pelo armazenamento dos módulos registrados nos sistema.
* **Module (interface):** Esta é a interface que deve ser implementada para que os módulos sejam reconhecidos pelo sistema.
* **TasksManager:** Esta classe é responsável por atender as chamadas de adicionar/remover módulos através da linha de comando.
* **SomeModule:** Está não é uma classe real do sistema. Ela apenas representa o que o usuário deve fazer com suas classes para que sejam reconhecidas como módulos. 

# Diagrama de Sequência


# Estilo Arquitetural

## Stand-Alone

O _framework_ fornece um serviço de forma específica, encapsulada e autossuficiente. Esta característica é explicitada pelo fato de a ferramenta ser disponibilizada como um pacote do PIP, não dependendo da aplicação que o utiliza.

## N-Camadas

O Modules Control recebe e processa as requisições do Task Manager e manipula dados no Modules Store, caracterizando o padrão arquitetural MVC.

# Padrões de Projeto

## Grasp

### Controller: 

A classe Module Control processa requisições da classe Task Manager e manipula dados na classe Module Store.

### Pure Fabrication:

A classe Task Manager foi implementada com o objetivo de aumentar a coesão, centralizando as atividades de interface com o usuário.

### High Cohesion: 

O _framework_ foi implementado visando a reutilização e a alta coesão, por meio de classes focadas em atividades específicas. 

### Low Coupling:

O _framework_ foi implementado visando o baixo acoplamento entre as classes, evitando a dependência entre elas e dessa forma aumentando a reutilização.

### Polimorphysm:

Também visando a reutilização, o porlimorfismo foi utilizado no projeto, principalmente com a interface Modules, que permite a implementação de módulos de diversas formas.

## GoF

Dos padrões de projeto aplicados, destacamos os seguintes GoFs:

### Singleton

Utilizado na classe ModuleControl, pois este controlador deve ser um objeto único.

### Facade

A classe TaskManager é uma faixada que centraliza todas as atividades de interface com o usuário.

### _Observer_

A classe ModuleControl funciona como uma espécie de Observer, pois observa se os módulos possuem ou não determinados métodos. Esta classe não é um observer purista pois esta verificação não ocorre de forma automática.