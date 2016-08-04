# Como deixar seu site responsivo usando PrimeFaces e BootsFaces

## Navbars com BootsFaces

Primeiramente você deverá instalar a dependência do BootsFaces no seu arquivo pom.xml.

![](https://github.com/iceberg20/TodoList/blob/master/Documentacao/Responsive/print8.png)

Após o primeiro passo e antes de usar qualquer tag deveremos adicionar na lista de compositions a seguinte linha " xmlns:b="http://bootsfaces.net/ui" ". Depois desta inserção adicionamos as tags: 
* b:navBar
* b:navBarLinks
* b:navLink

Como demonstrado no exemplo a seguir:
 

![](https://github.com/iceberg20/TodoList/blob/master/Documentacao/Responsive/print7.png)

Resultado final:

* Antes:
![](https://github.com/iceberg20/TodoList/blob/master/Documentacao/Responsive/print1.png)

* Depois:

![](https://github.com/iceberg20/TodoList/blob/master/Documentacao/Responsive/print3.png)

## DataTable - Responsive com PrimeFaces