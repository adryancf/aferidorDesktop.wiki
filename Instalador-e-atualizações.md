Para tornar a experiência do usuário mais fluida, o aferidorDesktop permite a abertura direta do programa pela página web por meio dos protocolos personalizados do Windows, também conhecidos como [Esquemas de URI](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/aa767914(v=vs.85)). No entanto, essa integração requer ajustes no registro do sistema operacional para garantir que os protocolos personalizados sejam reconhecidos e executados conforme o esperado.

Diante dessa necessidade, é fundamental a criação de um instalador que vá além da simples instalação do executável do programa. É necessário que este instalador também faça as devidas modificações no registro do Windows, assegurando não apenas a execução dos protocolos personalizados, mas também uma integração harmoniosa entre o programa e o sistema operacional.

Neste tópico, você encontrará instruções detalhadas sobre o funcionamento dos protocolos personalizados, além de um guia passo a passo sobre como criar o arquivo executável (exe), configurar o instalador e realizar atualizações no sistema, obtendo informações necessárias para entender o processo e otimizar a distribuição e manutenção do software.

### Protocolos Personalizados
> [Por que utilizar?](https://stackoverflow.com/questions/32445017/start-an-application-from-a-url-and-get-data/32445139#32445139)

Os Protocolos Personalizados possibilitam a abertura de aplicativos ou arquivos por meio de URLs, permitindo invocar o programa através de uma página web. Eles são criados por meio do registro do Windows, permitindo a associação de uma URL específica a um aplicativo instalado no sistema:

```
HKEY_CLASSES_ROOT/
   aferidorDesktop/
       (Default)              = "URL:aferidorDesktop"
       URL Protocol           = ""
       DefaultIcon
           (Default)          = "aferidorDesktop.exe,1"
       shell
           open
               command
                    (Default) = "C:\Program Files (x86)\AferidorDesktop\aferidorDesktop.exe" "%1"

```

Com base nisso, ao digitar **`aferidordesktop://open`** no navegador, o sistema é aberto. Como a inserção desse registro no Windows é necessária, é preciso ter um instalador para realizar esse processo. Esse instalador é responsável por configurar o registro do sistema operacional de forma adequada, associando o protocolo personalizado `aferidordesktop://` com o aplicativo correspondente, garantindo que ele seja acionado corretamente quando a URL específica é acessada pelo usuário.

### Arquivo Executável (EXE)
O programa é compilado em um arquivo executável (EXE) através do [auto-py-to-exe](https://pypi.org/project/auto-py-to-exe/) seguindo esta configuração: 
 - **Script Location**: `1.Programa Desktop/GUI/main.py`
 - **Onefile**: `One Directory` (Cria o EXE + diretório com todos os arquivos)
 - **Console Window**: `Window Based (hide the console)`
 - **Icon**: `1.Programa Desktop/GUI/favicon.ico`
 - **Additional Files**: `1.Programa Desktop/GUI/modulo_ScanSystem.py`, `1.Programa Desktop/GUI/servidorWebSocket.py`, `1.Programa Desktop/GUI/tela_inicial.py`
 - **Advanced** -> **Windows specific options** -> **--version-file**: `1.Programa Desktop/GUI/file_version.txt` (Arquivo com os dados de versão)
 - **Advanced** -> **Windows specific options** -> **--uac-admin**: `Enable` (Incializar como administrador)
 - **Settings** -> **Output Directory**: `1.Programa Desktop/GUI/output/`

**Para criar uma versão portable, com apenas o EXE, em **Onefile** selecione `One File`.**

O `1.Programa Desktop/GUI/file_version.txt` é gerado pelo `1.Programa Desktop/GUI/version.yml` utilizando a biblioteca [pyinstaller-versionfile](https://pypi.org/project/pyinstaller-versionfile/). Ele tem a função de informar alguns dados como versão do arquivo, empresa, descrição, etc.

### Instalador
Com o EXE criado, basta gerar o instalador através do programa **Inno Setup** seguindo este passo a passo:

1. Certifique-se de ter o Inno Setup instalado em seu sistema.
2. Abra o arquivo `1.Programa Desktop/INSTALL/InnoSetup_instalador.iss` no Inno Setup.
3. Verifique se as pastas incluídas no instalador estão configuradas corretamente no seção [Files].
4. Após verificar tudo, clique em "Run" ou pressione F9.
5. Aguarde até que a compilação seja concluída.
7. Após a compilação, o instalador será iniciado automaticamente; feche-o.
8. Localize o novo arquivo do instalador. O diretório padrão é: `1.Programa Desktop\INSTALL\InnoSetup`.
9. Copie o novo arquivo do instalador para a pasta `2.Site/aferidorDesktop/download/`.
10. Agora, o novo instalador estará disponível para download no site do Aferidor Desktop.

> Obs. O arquivo EXE utilizado para criar o instalador está em `1.Programa Desktop/GUI/output/exePath(UTILIZADO)/aferidorDesktop/`

### Atualizações no código

Sempre que for feita uma atualização ao aferidorDesktop, os usuários podem simplesmente executar o novo instalador. Não é necessário excluir a versão anterior do programa. O instalador substitui automaticamente os arquivos antigos pelos novos, garantindo que o programa seja atualizado sem a necessidade de intervenção manual.

**Entretanto, para que isso seja possível, é necessário a criação de um novo arquivo executável (EXE) e um novo instalador, incorporando as modificações e atualizações nos arquivos. Este processo deve ser executado seguindo o passo a passo ilustrado [anteriormente](#instalador).**