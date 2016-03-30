Criou-se a classe Functions. Renomeou-se as classes MainFrame e SearchDialog para EditionDialog e MainFrame respectivamente. Alterou-se as classes MainFrame, Annotation, Main, EditAnnotation e Search.

Functions: Contem funções úteis que podem ser acessadas pelas outras classes sem necessidade de instanciar uma variável. O método 'SetToString(Set<String> set)' retorna os elementos do 'Set' separados por espaços. CheckDateIsValid(int[] calendar) verifica se uma data é válida (o array calendar é da forma {ano, mês, dia}).

EditionDialog: Deixou de ser a tela principal e tornou-se uma caixa de diálogo ('JDialog'). Não houve alterações significativas no design ou nas funcionalidades.

![](http://i.imgur.com/IHxLgN0.png)

MainFrame: Foi completamente reformulada e tornou-se a tela principal ('JFrame'). O botão de pesquisa funciona completamente, e os resultados são obtidos com o auxílio das classes Search e EditAnnotation. A data é válidada utilizando-se o método 'CheckDateIsValid(int[] calendar)' de Functions. Os resultados são ordenados por data de última modificação e são exibidos em uma tabela. As tags são exibidas utilizando-se a função 'SetToString(Set<String> set)' de Functions.  
Sobre a tabela: é possível deletar as linhas selecionadas clicando-se em 'Excluir' (a anotação correspondente também é deletada do conjunto de anotações). É possível editar o conteúdo de uma linha selecionada pressionando 'Editar' ou clicando-se duas vezes nesta linha.

![](http://i.imgur.com/RbxD5tl.png)

Annotation: Criou-se um método que verifica se duas anotações são iguais.

Main: Inicializa a tela MainFrame.

EditAnnotation: Implementou-se o método para deletar uma anotação do conjunto de anotações.

Search: Foi modificada de modo a comparar as datas de modo eficiente e funcional.