O objetivo aqui é listar os arquivos mais significativos para facilitar a compreensão do código e auxiliar em futuras manutenções. 

### Main (`Modulo/GUI/main.py`)
O arquivo principal do programa desempenha várias funções essenciais. Ele importa a interface gráfica, cria a janela principal da aplicação e define funções para iniciar e encerrar o servidor WebSocket. Além disso, também controla a execução do aplicativo, coordenando o fluxo de funcionamento e interação com o usuário.

#### Interface Gráfica
Toda a estrutura e aparência da interface foram desenvolvidas utilizando o QT Designer, que gera um arquivo .ui (`Modulo/ui/Principal.ui`). Para integrar este arquivo ao projeto, é necessário convertê-lo para Python (`Modulo/GUI/tela_inicial.py`) usando o comando abaixo. Certifique-se de que o PySide2 esteja instalado e que o arquivo Principal.ui esteja na raiz do projeto:

```
pyside2-uic Principal.ui -o tela_inicial.py
```

Sendo assim, para alterar algo na interface gráfica é necessário:
 - Abrir o Principal.ui no QT Designer
 - Salvar ou exportar para um novo arquivo as modificações
 - Converter este .ui para um arquivo .py
 - Verificar o nome da classe que está no arquivo convertido e que contêm todos os dados da GUI
 - Incluir este arquivo no main.py: `from nova_tela_convertida import classe_do_arquivo_convertido`
 - Incluir todos os elementos que a sua interface utilizará (`from PySide2.QtWidgets import QApplication, QWidget, QMessageBox, QProgressDialog`)


#### Thread (WebSocket)
É essencial iniciar o servidor WebSocket em uma thread separada para garantir sua execução simultânea com a interface gráfica e outras funcionalidades do aplicativo. Isso se deve ao fato de que o servidor precisa estar constantemente aguardando e respondendo a conexões de clientes, enquanto a GUI precisa ser responsiva e interativa para o usuário.

Para alcançar esse objetivo, é utilizado a biblioteca [asyncio](https://docs.python.org/pt-br/3/library/asyncio.html) para lidar com operações assíncronas, como as operações de rede. Essa biblioteca, quando executada em uma thread separada, requer um loop de eventos responsável por gerenciar a execução de tarefas. Deste modo, a função `iniciar_servidor` é passada como parâmetro durante a criação da thread.

```
def iniciar_servidor(self):
  # Inicializar o loop de eventos
  self.loop_websocket = asyncio.new_event_loop()
  asyncio.set_event_loop(self.loop_websocket)

  try:
    self.loop_websocket.run_until_complete(self.servidor.iniciar_servidor())
  finally:
    self.loop_websocket.close()
```

```
self.servidor = ServidorWebSocket("localhost", 8181, self)
self.thread_servidor = threading.Thread(target=self.iniciar_servidor)
self.thread_servidor.start()
```
#### Singleton
Para garantir que apenas uma instância do programa vai ser executada, é adotado o padrão de projeto Singleton empregando a biblioteca [tendo](https://pythonhosted.org/tendo/), facilitando e simplificando a implementação dessa funcionalidade.

```
# Garantir que apenas uma instância do programa seja executada
 try:
   me = singleton.SingleInstance()
 except singleton.SingleInstanceException:
   print(f"Não pode ser aberto duas instâncias do aferidorDesktop.")
   exibir_mensagem_erro()
   sys.exit(1)
```

### Servidor WebSocket (`Modulo/GUI/servidorWebSocket.py`)
Este arquivo contém a definição do servidor WebSocket e suas principais funções. Ele é responsável por gerenciar todas as mensagens recebidas e, com base no conteúdo da mensagem, tomar uma ação correspondente. 

O servidor WebSocket desempenha um papel crítico no controle da abertura, início do escaneamento e encerramento do aplicativo. Isso ocorre porque todo o controle é conduzido pelo website conectado a ele, por meio de mensagens recebidas, como "scan_system", que inicia o escaneamento, e "close_app", que é enviada quando o usuário recarrega a página estando conectado ao servidor. 

```
      while True:
        #A execução fica parada nesta linha até receber uma mensagem do cliente
        msg = await websocket.recv()
        print(f"Recebido do cliente {endereco_cliente}: {msg}")

        if msg == "scan_system":

          #Atualiza a interface
          self.main.textCentral.setText("Analisando a máquina...")
          self.main.barra_progresso.setValue(0)
          self.main.barra_progresso.setVisible(True)

          #Analise
          result = modulo_ScanSystem.scan_system(self.main.barra_progresso, self, self.main.loop_websocket)
          print(result)

          #Envia a mensagem de resultado para o usuario
          self.main.barra_progresso.setVisible(False)
          self.main.textCentral.setText(result)
        
        elif msg == "close_app":
          self.main.encerrar_app_cliente()
```

Esse design tem como objetivo evitar a alternância entre plataformas, simplificando todo o processo de interação e garantindo uma experiência contínua para o usuário.

### Módulo para obtenção dos dados (`Modulo/GUI/modulo_ScanSystem.py`)
Aqui é definido a função que extrai os dados importantes de hardware e software da máquina que está executando a aplicação. Ele faz isso através da execução de comandos no CMD e Powershell utilizando o [WMIC](#hardware---wmic), processo este explicado e exemplificado detalhadamente no tópico [Stacks e integrações](#stacks-e-integrações).

A função recebe como parâmetro a referência da barra de progresso exibida pela interface e a atualiza conforme o progresso do processo. Após a conclusão, os dados são organizados em formato JSON e enviados separadamente para o website. Além disso, os dados são salvos em um arquivo de log, localizado em C:\Users\*\Documents\AferidorDesktop.

No caso de ocorrer algum erro durante o processo, os detalhes do erro são registrados em um arquivo de log separado (`C:\Users\*\Documents\AferidorDesktop\ERROR_AferidorDesktop.txt`). Esta abordagem visa fornecer uma maneira eficaz de acompanhar o progresso, organizar e compartilhar os dados coletados, além de registrar quaisquer problemas que possam surgir para fins de diagnóstico e resolução.