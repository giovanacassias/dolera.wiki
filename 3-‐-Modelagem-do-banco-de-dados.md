## Vídeo
[Vídeo no Youtube](https://youtu.be/Th4xnhVv8zU?si=B4p6WQgWssyAFa38)

### Modelagem do banco
As tabelas modeladas permitem a realização das seguintes atividades:

* **Cadastro de nova viagem**
* **Cadastro de nova despesa**
* **Visualização de relatórios**

<img src="https://res.cloudinary.com/ddb437lsi/image/upload/v1746313420/dolera-tabelas.jpg" width="700"/>

### Competude dos requisitos
As tabelas modeladas para o sistema visam atender os seguintes requisitos:

* **autenticação**: tabela users
* **CRUD**: tabelas trips, expenses e categories
* **relação 1XN**: tabelas users e trips
* **relação NXN**: tabelas expenses, categories e expenses_categories
* **upload**: tabela trips
* **AJAX**: tabela trips, expenses, categories, expenses_categories

<img src="https://res.cloudinary.com/ddb437lsi/image/upload/v1746306958/ajax-dolera.svg" width="700"/>

### Tipos de campos

O projeto terá os seguintes campos, conforme referenciado na imagem - _tabela e coluna(as)_:

* **campos de entrada**: text, email, password, date, file;
* **campos de seleção**: select;
* **campos de opções múltiplas**: checkbox;
* **escolha única**: radio;

<img src="https://res.cloudinary.com/ddb437lsi/image/upload/v1746312758/tipos-de-dados3.svg" width="700"/>

**Observação**: a tabela se chama **categories** e _não category_
