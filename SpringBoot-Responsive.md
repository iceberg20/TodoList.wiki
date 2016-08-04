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

Tendo instalado a dependência do BootsFaces como mostrado anteriormente, você obterá a dependência do PrimeFaces. Desse modo, será fácil deixar uma tabela responsiva utilizando a propriedade "priority" dentro das colunas selecionadas. Esse atributo hierarquiza as tabelas de acordo com os valores definidos, tendo maior prioridade os valores mais baixos. Em resumo, quando uma página é comprimida as tabelas com menor prioridade são eliminadas.

Exemplo de código:

![](https://github.com/iceberg20/TodoList/blob/master/Documentacao/Responsive/print6.png)

Resultado final:

* Antes:

![](https://github.com/iceberg20/TodoList/blob/master/Documentacao/Responsive/print10.png)

* Depois:

![](https://github.com/iceberg20/TodoList/blob/master/Documentacao/Responsive/print3.png)




