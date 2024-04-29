Para este projeto foi utilizado o Apache como servidor HTTP e o banco de dados MySQL, os dois gerenciados pelo [XAMPP](https://www.apachefriends.org/pt_br/index.html). Desta forma, para executar o projeto AferidorDesktop e ter a aplicação web funcional, siga estes passos simples:

1. **Instalação do XAMPP:**
   - Baixe e instale o XAMPP a partir do [site oficial](https://www.apachefriends.org/pt_br/index.html).

2. **Inicie o Apache e o MySQL no XAMPP:**
   - Após a instalação, inicie os serviços do Apache e MySQL no painel de controle do XAMPP.

3. **Configuração dos Arquivos:**
   - Baixe o código-fonte do projeto e copie a pasta [`site/aferidorDesktop/`](https://github.com/adryancf/aferidorDesktop/tree/main/site/aferidorDesktop) para `xampp/htdocs/` na sua máquina.

4. **Importe o Banco de Dados:**
   - Baixe o arquivo SQL [aferidordesktop.sql](https://github.com/adryancf/aferidorDesktop/blob/main/site/aferidordesktop.sql).
   - Com o MySQL em execução, acesse (http://localhost/phpmyadmin/) em seu navegador.
   - Crie um novo banco de dados chamado **aferidordesktop** e vá para a seção de importação. Selecione o arquivo SQL baixado anteriormente e importe-o.

5. **Credenciais de Acesso:**
   - Após a importação, seu ambiente estará configurado.
   - Para acessar a página de administração, use as seguintes credenciais: 
     - **Login:** user 
     - **Senha:** 123

6. **Credenciais de Acesso ao Banco de Dados:**
   - As credenciais que o aferidorDesktop usa para o acesso ao banco de dados são as padrões e estão declaradas em [conexao.class.php](https://github.com/adryancf/aferidorDesktop/blob/main/site/aferidorDesktop/common_assets/php/classes/conexao.class.php) :
     - **Servidor:** localhost
     - **Usuário:** root (sem senha)

Com esses passos, você terá o ambiente configurado e poderá explorar o AferidorDesktop sem problemas.
