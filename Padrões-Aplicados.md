# Sumário

1. [Introdução](#1-introdução)
2. [Padrões GRASP](#2-padrões-grasp)

    2.1. [Creator](#21-creator)

    2.2. [Alta Coesão](#22-alta-coesão)

    2.3. [Polimorfismo](#23-polimorfismo)

    2.4. [Baixo Acoplamento e Invenção Pura](#24-baixo-acoplamento-e-invenção-pura)

    2.5. [Controller](#25-controller)

3. [Padrões GoF](#3-padrões-gof)

    3.1. [Decorator](#31-decorator)

    3.2. [Facade](#32-facade)

    3.3. [Template Method](#33-template-method)

    3.4. [Composite](#34-composite)

    3.5. [](#35-composite)

# 1. Introdução

Este documento tem como objetivo apresentar os padrões GRASPs e GoFs aplicados no projeto. Na Imagem 01 é mostrado o diagrama de classes do projeto.
![Imagem 01](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/AstahCore9.png)

# 2. Padrões GRASP

Os padrões GRASPs aplicados foram Creator, Alta Coesão, Controller, Polimorfismo, Baixo Acoplamento e Invenção pura.

## 2.1 Creator

O padrão Creator diz que esse deve ser atribuído a uma dada classe B a criação de uma instância de uma classe A se B é uma composição de A. Tal situação ocorre nas classes Profile e ProfileSerializer, que são composições de User e UserSerializer, respectivamente.
![Creator](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/Creator.png)


## 2.2 Alta Coesão

Um projeto com Alta Coesão mantém seus objetos bem focados, com propósitos claros e gerenciáveis. Este padrão grasp pode ser percebido pela própria arquitetura do sistema. O framework Django utiliza-se da arquitetura MVT (Model-View-Template), explicitada a seguir.

* **Model:** Funcionam assim como as models do MVC. São a camada de abstração para a estruturação e manipulação das informações. Além disso, facilitam a comunicação com o banco de dados.
* **View:** A camada View é responsável pela implementação das regras de apresentação e negócio do nosso sistema.
* **Template:** Templates é a camada que retorna a visão para o usuário do programa. Essa camada é composta por, HTML,CSS, javascript e etc.

É importante ressaltar que no Django o papel da Controller é realizado pelo próprio framework.
![Django - MVT](https://www.tutorialspoint.com/django/images/django_mvc_mvt_pattern.jpg)

Além disso, pode-se ver este padrão aplicado nas classes Profile e User. Enquanto a classe User se trata da autorização User fornecida pelo Django, a classe Profile trata-se de um perfil próprio do software.

## 2.3 Polimorfismo

Esse padrão é utilizado quando o comportamento dos objetos variam de acordo com seu tipo. No projeto essa situação ocorre no momento de validar o acesso do usuário, em que é necessário verificar se o mesmo está logado no sistema e se tem acesso ao módulo que está tentando acessar. Para resolver esse problema foi criado uma interface que define o método _verify_. Esse método é sobrescrito pelas classes ViewVerificator, LoginRequiredVerification e ModuleAcessVerification, causando o polimorfismo.
![Creator](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/polimorf.png)


## 2.4 Baixo Acoplamento e Invenção Pura

O baixo acoplamento pode ser observado na utilização do padrão GoF Composite. A interface ViewVerification permite que sejam adicionadas quantas verificações novas forem necessárias, de e, ainda assim, uma verificação nova não afetará as anteriores, nem a classe ViewVerificator.

![Creator](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/polimorf.png)

É importante notar, também, que há a utilização do padrão Invenção Pura pela utilização da interface ViewVerification.

## 2.5. Controller
Este padrão é utilizado para atribuir a responsabilidade de manipular os eventos de sistema para uma classe que não seja de interface de usuário. Apesar de não possuir uma camada específica para isso, este papel é aplicado pelo próprio framework - o maquinário que envia uma requisição para a “view” apropriada, de acordo com a configuração de URL do Django.

# 3. Padrões GoF
## 3.1 Decorator
### Aplicação
Decorator ou wrapper, é um padrão de projeto de software que permite adicionar um comportamento a um objeto já existente em tempo de execução, ou seja, agrega dinamicamente responsabilidades adicionais a um objeto.

O padrão foi utilizado para decorar as chamadas de URL do django, de forma que quando o usuário
solicita por uma página, antes do django chamar pela view(action) referente a url requisitada,
o decorator irá chamar por validações que verificam se o usuário pode ter acesso a página
requisitada.

O processo normal, seria que em cada view, fossem aplicadas as verificações(também na forma de decorators), ex:

```python
@verification1
@verification2
@verification3
def some_view1(request: HttpRequest) -> HttpResponse:
    ... # do some stuff

@verification1
@verification2
@verification3
def some_view2(request: HttpRequest) -> HttpResponse:
    ... # do some stuff
```

Mas, a forma que foi implementado, o nosso decorator funciona como um guarda-chuva
de verificações a todas as urls de um dado modulo, ex:

```python
url_patterns += [
    url(r'some_module1', decorator_include(
        Decorator(validations=(validation1, validation2,...), 'module1_urls')
        )
    ),

    url(r'some_module2', decorator_include(
        Decorator(validations=(validation1, validation2,...), 'module2_urls')
        )
    ),

    ...
]
```

Assim as validações são aplicadas a todas as views das urls de cada modulo, reduzindo drasticamente a repetição de código nas views e permitindo aplicar validações diferentes em
cada módulo.

### Onde Pode Ser Encontrado

O código referente ao padrão se encontra em "core/views_verifications.py". Por ser
essencial ao projeto, o sistema de validações foi mantido junto ao núcleo da aplicação.

![Decorator](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/decorator.png)

## 3.2 Facade
### Aplicação
O framework Django utiliza-se de um arquivo chamado _urls.py_ para fazer a toda gerência das rotas do projeto. Dessa forma, este arquivo é uma fachada para o gerenciamento das rotas.

### Onde Pode Ser Encontrado
Pode-se observar este padrão nos arquivos _urls.py_. Dentro do Django, cada app possui um arquivo _urls.py_, e há, ainda, um arquivo externo que gerencia as urls de cada app.

## 3.3 Template Method
### Aplicação
Utilizando-se das Class Based Views, do próprio framework Django, implementa-se o padrão Template Method. Ressalta-se, entretanto, que o padrão não é implementado completamente em sua forma purista, pois permite que os desenvolvedores sobrescrevam o método template.

### Onde Pode Ser Encontrado
Pode ser encontrado nas views de ProfileList e ProfileDetail. O método template é chamado nos arquivos _urls.py_, em cada app.

## 3.4 Composite
### Aplicação

Na aplicação, optou-se por usar do padrão composite para as validações aplicadas
em cada módulo. Onde cada verificação fica sendo uma folha do composite, o
decorator instância um "Component", a adiciona nele as verificações que lhe foram
atribuidas nas definições de urls e executa o verify do "Component" para saber
se o usuário tem acesso a página solicitada.

Internamente, o "Component" do composite percorre as verificações e
retorna verdadeiro(se todas passaram) ou falso(se pelo menos uma validação falhar).
Caso o decorator recebe verdadeiro do composite ele segue o fluxo normal do Django,
devolvendo ao usuário a view referente a página solicitada, caso contrario, o
decorator redireciona o usuário a uma página 404. Por questões de segurança é melhor
dizer ao usuário que a pagina não foi encontrada do que simplimente dizer que ele não
tem permissão, assim evitando que o usuário tente burlar o sistema para ter o acesso
que lhe foi negado.

### Onde Pode Ser Encontrado

![Creator](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/polimorf.png)

## 3.5 Factory Method
