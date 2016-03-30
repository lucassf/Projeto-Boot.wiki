Criou-se as classes Main, MainFrame, Search, Annotation,  TextAreaFilter.

Main: Classe principal responsável por inicializar a primeira tela, neste caso, "MainFrame".

MainFrame: Tela principal que contém campos para que o usuário coloque conteúdo e tags para sua anotação. Os botões não possuem funcionalidades, mas o conteúdo do campo de texto é filtrado com "TextAreaFilter".

![MainFrame](http://imgur.com/nYQ6bBE.png)

Search: Classe responsável por pesquisar anotações. Não possui nenhum método, campo ou variável.

Annotation: Objeto que representa uma anotação e contem: título, texto, data de criação, data de última atualização e tags. Possui métodos (getters e setters) que permitem o acesso externo as variáveis.

TextAreaFilter: Filtra um texto limitando o número de colunas e linhas.