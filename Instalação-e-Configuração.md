Para este projeto foi utilizado o Apache como servidor HTTP e o banco de dados MySQL, os dois gerenciados pelo [XAMPP](https://www.apachefriends.org/pt_br/index.html). Desta forma para executar esse projeto com a aplicação web funcional, basta seguir os seguintes passos:

1 - Baixe e instale o XAMPP

2 - Inicie o Apache e o MySQL no XAMPP

3 - Baixe e copie a pasta `site/aferidorDesktop/` do repositório para `xampp/htdocs/`

4 - Baixe o [aferidordesktop.sql](https://github.com/adryancf/aferidorDesktop/blob/main/site/aferidordesktop.sql)

5 - Com o MySQL iniciado, vá até (http://localhost/phpmyadmin/) no seu navegador

6 - Crie um banco de dados com o nome de **aferidordesktop**, vá até importar e selecione o [aferidordesktop.sql](https://github.com/adryancf/aferidorDesktop/blob/main/site/aferidordesktop.sql)

7 - Após isso seu ambiente já está todo configurado, as credenciais para acessar o admin são: Login:user e Senha:123

8 - As credenciais de acesso ao banco de dados são as padrões(localhost, sem senha) e estão declaradas em [conexao.class.php](https://github.com/adryancf/aferidorDesktop/blob/main/site/aferidorDesktop/common_assets/php/classes/conexao.class.php)
