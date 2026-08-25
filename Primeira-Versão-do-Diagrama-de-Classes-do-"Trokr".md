## Diagrama de Classes :

<img width="624" height="216" alt="DiagramaProjetoArquiteturadeSoftware drawio" src="https://github.com/user-attachments/assets/16491164-897e-40ad-bb5a-4d6cb569269b" />

***
Diagrama votado pela maioria em aula:

* Quanto a classe **Item**, foi adicionado o atributo "tipo", de forma genérica ainda, como uma forma de classificação de cada item, especificando melhor as diferenças entre eles. Outro atributo inserido foi o de "usuario", que estabelece uma relação unidirecional entre **Item** e **Usuario**: Item consegue obter o Usuario que o criou, porém Usuario, até então, não pode ter acesso a todos os itens que criou. Também foram adicionados alguns métodos de CRUD.

* Quanto as cardinalidades: um usuário pode possuir nenhum ou muitos itens (0..*) e cada item deve pertencer a apenas um único usuário (1).