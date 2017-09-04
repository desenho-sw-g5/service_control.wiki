# Política de Branches
![](https://raw.githubusercontent.com/wiki/desenho-sw-g5/service_control/imagens/branches.png)

A política de branches que será utilizada no decorrer do projeto seguirá o modelo descrito na imagem acima: para cada funcionalidade a ser implementada será criada uma branch a partir da branch _devel_, que estará em constante atualização com a branch master do repositório.

Assim que cada funcionalidade for completada, será aberto um _pull request_ da branch correspondente à funcionalidade para a branch devel, para que esta seja aprovada. A cada release, será aberto outro pull request
 a partir da branch devel do repositório para a branch master.

Para cada push feito em qualquer branch, será ativado o servidor de integração contínua, verificando a integridade do código submetido.
