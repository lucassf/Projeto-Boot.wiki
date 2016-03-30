Criaram-se as classes EditAnnotation, SearchDialog e FieldFilter. Alteraram-se as classes Annotation, MainFrame e Search.

EditAnnotation: Contem um vetor com todas as anotações do usuário e possui métodos para criar, deletar e editar uma anotação. Somente o método de criação foi implementado.

SearchDialog: Uma tela que permite o usuário pesquisar uma anotação por título, data de criação e última modificação (podendo-se escolher dia, mês e/ou ano) e tags. Os botão 'Pesquisar' não possui funcionalidade.

![SearchDialog](http://i.imgur.com/U9iHmIE.png)

FieldFilter: Filtra um texto permitindo um número máximo de colunas (caracteres).

Annotation: Adicionaram-se três funções que ordenam uma coleção de objetos "Annotation" por título, data de criação ou data de última modificação. Criou-se o enum "SortCriteria" para verificar qual tipo de ordenação será utilizado. Alterou-se a coleção que guarda as tags de "Vector" para "Set" pois esta última guarda os elementos de forma ordenada e sem duplicatas.

MainFrame: Criou-se um campo para inserir o título da anotação, filtrando-o com "FieldFilter". Ao ser pressionado, o botão 'Salvar' cria uma nova anotação (com os dados inseridos nos campo) e a salva no vetor que contem todas as anotações (entretanto estes dados são perdidos após fechar o programa). Dois itens de menu foram adicionados: um permite sair do programa; outro abre a tela de pesquisa "SearchDialog".

![](http://i.imgur.com/nYQ6bBE.png)

Search: Pesquisa por uma anotação no vetor com todas as anotações com base no título, data de criação e data de última modificação. Os resultados são ordenados de acordo com o critério de ordenação "SortCriteria". Por enquanto nenhuma outra classe utiliza os métodos desta.