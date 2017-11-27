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

# Padrões de Projeto
## Grasp

## GoF
Dos padrões de projeto aplicados, destacamos os seguintes GoFs:
### Singleton

### Facade
### _Observer_