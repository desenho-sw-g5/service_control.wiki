## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
18/08/2017 | 0.1| Criação do documento | Lucas Martins |
12/09/2017 | 0.2| Refatorando Documento | Matheus Richard |

------------------------------------

1. [Introdução](#1-introdu%C3%A7%C3%A3o)
2. [Posicionamento](#2-posicionamento)
3. [Descrição dos Envolvidos e dos Usuários](#3-descri%C3%A7%C3%A3o-dos-envolvidos-e-dos-usu%C3%A1rios)
4. [Visão Geral do Produto](#4-vis%C3%A3o-geral-do-produto)
5. [Recursos do Produto](#5-recursos-do-produto)
6. [Restrições](#6-restri%C3%A7%C3%B5es)
7. [Intervalos de Qualidade](#7-intervalos-de-qualidade)

------------------------------------

### 1. Introdução
#### 1.1. Finalidade

Este documento tem como objetivo apresentar o <nome_da_aplicação>, descrever a oportunidade de negócio onde o _software_ se propõe a atuar, a solução proposta, os _stakeholders_ e como eles se relacionam. Deste modo, a elaboração deste, intenta promover uma visão homogênea do projeto aos envolvidos, sejam eles desenvolvedores, clientes ou usuários finais, clarificando a abordagem ao problema em questão, suas inovações, funcionalidades, aplicabilidades entre outros aspectos.

#### 1.2. Escopo

Nos últimos anos, com o advento da inclusão digital, a utilização de _softwares_ no varejo para automatizar a logística ou facilitar a realização de tarefas têm se tornado prática comum. Atualmente, no mercado brasileiro, a maioria destes sistemas é feito por encomenda, ou como "_softwares_ de prateleira" com funcionalidades idênticas para todos os clientes. Neste contexto, o <nome_da_aplicação> procura proporcionar uma plataforma, disponível como um serviço de software (SaaS), totalmente personalizável e adequável às necessidades do empreendedor. Isto é possível graças a um sistema de plug-ins que permite que o mesmo software seja disponibilizado para diferentes usuários com funcionalidades distintas, o que fará com que o cliente pague apenas pelas funcionalidades convenientes no seu contexto.

#### 1.3. Visão Geral

Primeiramente, será apresentada a oportunidade de negócio visada pelo projeto, em seguida, serão descritos os _stakeholders_ e seus relacionamentos com o _software_. Na seção seguinte, as características do produto serão descritas, seguida pelas restrições e intervalos de qualidade do sistema.
Esta estrutura tem o objetivo de proporcionar a melhor visualização das informações pelo leitor, de modo que a visão do projeto esteja clara e explícita aos envolvidos.

#### 1.4. Acrônimos e Abreviações

* **SaaS**: Software-as-a-Service (Software como serviço) 

### 2. Posicionamento
#### 2.1. Oportunidade de Negócios

Atualmente, no mercado, _softwares_ de gestão de vendas, estoque, pagamento e _delivery_, são adquiridos pelos empreendedores como "pacotes" fechados de funcionalidades ou, quando necessitam de um sistema mais adequado a seu contexto, por encomenda. Neste contexto, o <nome_da_aplicação> pretende fornecer uma plataforma SaaS personalizável, onde o cliente pode selecionar e adquirir somente as funcionalidades necessárias para seu contexto.

#### 2.2. Descrição do problema

|  |  |  
--------- | ------ | 
| O problema seria | a grande demanda de atividades automatizáveis no varejo, e a falta de produtos de _software_ facilmente adequáveis à realidade de cada cliente |
| que afeta | os empreendedores, seus funcionários e clientes |
| cujo o impacto é | o gasto excessivo com soluções de _software_ caras, com funcionalidades desnecessárias e suporte oneroso |
| e uma boa solução seria | um serviço de _software_ que se adeque a necessidade do cliente, e forneça o suporte necessário para a otimização e automatização de suas atividades. |

#### 2.3. Sentença de Posição do Produto

|  |  |  
--------- | ------ |
| Para | empreendedores e seus funcionários |
| Que | desejam automatizar e otimizar suas atividades |
| O <nome_da_aplicação> | é uma aplicação Web com funcionalidades adaptáveis |
| Que | fornece suporte às atividades do cliente de forma otimizada |
| Diferente de | outros softwares de gestão de vendas, estoque, pagamento e _delivery_ |
| Nosso Produto  | fornece apenas as funcionalidades necessárias ao cliente, além de fornecer suporte ao usuário, por ser um SaaS. |

### 3. Descrição dos Envolvidos e dos Usuários
#### 3.1. Resumo dos Envolvidos
Nome | Descrição | Responsabilidade
--------- | ------ | -------
   Equipe de Desenvolvimento  | Estudantes da Universidade de Brasília, discentes da disciplina de Desenho Software. | Desenvolver, testar e implantar o Software descrito neste documento.  
 Cliente  | Responsável pela demanda do projeto. | Descrever os problemas e validar o projeto. 
 
#### 3.2. Resumo dos Usuários
Nome | Descrição
--- | ---
Empreendedor | Indivíduo responsável pela seleção das funcionalidades do sistema.
Funcionários | Indivíduo que tem suas atividades suportadas pelo sistema, seja ele um garçom, caixa, gestor de estoque, etc.

#### 3.3. Perfis dos Envolvidos
##### 3.3.1. Equipe de Desenvolvimento
| | |
--------- | ------ |
| Representantes | Fabio Teixeira, Hugo de Freitas, Lucas Martins, Lucas Oliveira, Marlon Mendes, Matheus Richard, Thalisson Barreto.|
| Descrição | Desenvolvedores da aplicação. |
| Tipo | Discentes da disciplina de Desenho de Software da Universidade de Brasília. |
|Responsabilidades| Desenvolver, testar e implantar o software descrito neste documento. | 
|Critérios de sucesso | Entregar as funcionalidades solicitadas com o cumprimento dos prazos. |
|Envolvimento | Alto |
|Problemas/Comentários | Inexperiência com a arquitetura de plug-ins |

#### 3.4. Perfis dos Usuários

##### 3.4.1. Empreendedor


|  |  |  
--------- | ------ | 
 Representantes | Indivíduo que contrata o serviço, responsável pela seleção das funcionalidades do sistema.
 Tipo | Gestor de um negócio que deseja automatizar e/ou fornecer suporte à atividades por meio do _software_.
 Responsabilidades| Selecionar somente as funcionalidades necessárias para seu contexto.
 Critérios de sucesso | Fornecer o melhor serviço para a organização em questão.
 Envolvimento | Baixo
 Problemas/Comentários | -

##### 3.4.2. Funcionário

|  |  |  
--------- | ------ | 
 Representantes | Funcionários do empreendimento.
 Tipo |  Funcionários que utilizam o sistema para automatizar ou facilitar suas tarefas.
 Responsabilidades| Fornecer serviços aos clientes do empreendimento da melhor forma possível.
 Critérios de sucesso | Ter seu trabalho otimizado por meio da utilização da aplicação. 
 Envolvimento | Alto
 Problemas/Comentários | -

### 4. Visão Geral do Produto
#### 4.1. Perspectiva do produto

O sistema terá a função de automatizar e fornecer suporte à atividades de empresas na área do comércio, permitindo uma adequação ao contexto de cada empreendimento por meio de um serviço de software web personalizável. 

#### 4.2. Resumo dos recursos
| **Benefício para o Cliente** | **Recursos de suporte** |
| --- | --- |
| Software como serviço | Software fornecido por assinatura |
| Assinatura de serviços personalizados | Software modularizado |
| Controle de Estoque | Controle de quatidade de produtos, entrada e saída em estoque |
| Gestão de pessoas | Gestão de funcionários e permissões de acesso aos módulos |
| Ponto de Venda (PDV) | Sistema de vendas e emissão de notas fiscais |
| Publicidade em Redes Sociais | Serviço de publicidade e divulgação autimatizados em redes sociais |
| Delivery | Serviços de solicitação e entrega de produtos em domicílio |


### 5. Recursos do Produto

* Software como serviço;
* Capacidade de obter software à demanda, através de módulos;
* Gerenciar (adicionar/remover) módulos através de uma aplicação _core_;
* Capacidade de pagamento do serviço contratado;
* Gerenciamento de permissões de acesso aos usuários
* Gerenciamento de estoque e vendas
* Publicidade e vendas personalizadas
* Gestão de funcionários

### 6. Restrições
	
Para utilização do produto descrito neste documento, o usuário utilizará um navegador, e deve pagar pela assinatura do sistema. Tais fatores geram algumas limitações, tais como:

* O usuário deve dispor de acesso a internet;
* O usuário deve dispor de um navegador;
* O usuário deve pagar por um dos planos disponíveis, para assim obter acesso ao sistema;
* O sistema deve ser implementado em forma de API;

### 7. Intervalos de Qualidade
#### 7.1. Restrições de Implementação
A qualidade do código deve ser priorizada, possibilitando uma fácil manutenibilidade e reutilização de código. Além disso, a segurança deve ser um aspecto importante na implementação do sistema.

#### 7.2. Requisitos do Sistema
O sistema poderá ser acessado por qualquer computador que possua um browser(Mozilla Firefox ou Google Chrome) e acesso a internet, compatível com os sistemas operacionais Linux, Windows ou Mac. E também por meio de um dispositivo móvel através de seu navegador.

#### 7.3. Requisitos de _Design_
O sistema deverá apresentar um visual intuitivo que facilite o acesso em tempo real e seja auto explicativo para o usuário. Além disso, a interface deve fornecer uma boa navegabilidade ao usuário.

#### 7.4. Requisitos de Portabilidade
O sistema será uma aplicação web, podendo ser executado tanto em computadores utilizando navegadores tais como Mozilla Firefox e Google Chrome, quanto em dispositivos móveis através do browser.

#### 7.5. Requisitos de Confiabilidade
O sistema deve garantir a consistência das transações e proteger os dados dos usuários.

#### 7.6. Requisitos de Privacidade
O sistema deve garantir que os projetos serão acessados somente pelos usuários que o gerente permitir.

***
