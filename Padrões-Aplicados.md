# 1. Introdução

Este documento tem como objetivo apresentar os padrões GRASPs e GoFs aplicados no projeto. Na Imagem 01 é mostrado o diagrama de classes do projeto.  
![Imagem 01](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/AstahCore9.png)

# 2. Padrões GRASP  

Os padrões GRASPs aplicados foram creator, alta coesão, polimorfismo, indireção e invenção pura.  

## 2.1 Creator  

O padrão Creator diz que esse deve ser atribuído a uma dada classe B a criação de uma instância de uma classe A se B é uma composição de A. Tal situação ocorre nas classes Profile e ProfileSerializer, que são composições de User e UserSerializer, respectivamente.  

## 2.2 Alta Coesão  

Um projeto com Alta Coesão mantém seus objetos bem focados, com propósitos claros e gerenciáveis. Este padrão grasp pode ser percebido pela própria arquitetura do sistema. O framework Django utiliza-se da arquitetura MVT (Model-View-Template), deixando separad

![Django - MVT](https://www.tutorialspoint.com/django/images/django_mvc_mvt_pattern.jpg)

## 2.3 Polimorfismo  

Esse padrão é utilizado quando o comportamento dos objetos variam de acordo com seu tipo. No projeto essa situação ocorre no momento de validar o acesso do usuário, em que é necessário verificar se o mesmo está logado no sistema e se tem acesso ao módulo que está tentando acessar. Para resolver esse problema foi criado uma interface que define o método _verify_. Esse método é sobrescrito pelas classes LoginRequiredVerification e ModuleAcessVerification, causando o polimorfismo.  

## 2.4 Indireção e Invenção Pura  

A Indireção é usada para distribuir responsabilidades entre objetos de modo a evitar acoplamento entre direto entre dois ou mais objetos. Esse padrão é visto quando a classe ViewVerificationsDecorator usa a interface ViewVerification para fazer as validações de acesso do usuário.  
O uso da Invenção Pura se dá ao fato da utilização da indireção, já que para utilizar este último, obrigatoriamente, deve ser aplicado a invenção pura.

## 2.5. Controller
Este padrão 

 
# 3. Padrões GoF
## 3.1 Decorator


## 3.2 Composite