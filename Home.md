Versão 1.0: Esta versão do programa permite ao usuário criar, deletar e salvar anotações, e associar um nome
e meta-tags a cada uma. Também possibilita a pesquisa de anotações de acordo com nome, meta-tag, data de criação
ou data de última modificação.  
A entrada será padrão sendo que o usuário irá inicialmente escolher a operação a ser executada, de acordo
com o seguinte código:  

s - sair  
c - criar  
d - deletar  

As classes implementadas nesta versão são:  

class annotation{  
String title  
String text  
Date creation, lastmodification  
Vecotr<String> Metatag  
  
Funções para pegar e alterar os atributos das variáveis (getters e setters)  
 }  
  
class EditAnnotation{  
Vector<annotation> allannotations  
UserInput()  
Create()  
Edit()  
Delete()  
Save()  
}  

class Search{  
Vector<annotation> results  
SearchName()  
SearchMeta()  
SearchCreationDate()  
SearchLastUpdateDate()  
}  

Na parte da criação das anotações, o usuário inicialmente irá entrar com o nome do arquivo. Em seguida será o conteúdo da anotação. Após terminar de editar, o usuário pode escolher entre descartar as alterações feitas (uma linha com o caractere 'd') ou salvar (uma linha com o caractere 's'). Caso resolva salvar terá a oportunidade de adicionar tags ao programa.