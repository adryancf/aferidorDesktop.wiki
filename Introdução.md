# AferidorDesktop
O AferidorDesktop é uma ferramenta desenvolvida para simplificar e otimizar o processo de inventário de máquinas e softwares em ambientes corporativos. Ao substituir o processo manual, que exigia visitas individuais a cada máquina, esta ferramenta permite a obtenção rápida e precisa de dados, com a premissa de que o próprio colaborador ou usuário da máquina possa realizar a coleta e enviá-la para o departamento responsável.

O sistema consiste em um programa Python instalado no computador do usuário e uma interface web que se conecta a esse programa, coordenando todas as etapas, desde a obtenção dos dados até o envio.

>Adicionar um fluxograma aqui do processo simplificado

### Resumo do Processo:

1. **Abrir a página principal:**
   - Acesse a página principal do sistema.

2. **Comece já!:**
   - Clique no botão "Comece já!" para iniciar o processo.

3. **Instalação do Programa:**
   - Se você ainda não tem o programa instalado:
     - Clique em "Download" e siga atentamente as instruções.
     - Desative temporariamente o antivírus do seu computador.
     - Execute o instalador como administrador e siga as instruções de instalação.
     - Após a instalação, recarregue a página e volte ao passo 2.

4. **Abrir o Programa:**
   - Após a instalação, abra o programa clicando em "Abrir aferidorDesktop.exe" no site.

5. **Aguardar Conexão:**
   - Aguarde até que seja exibida a confirmação de que você está conectado.

6. **Iniciar o Scan:**
   - Clique no botão "Scan" e aguarde os dados serem exibidos na página.

7. **Revisar e Enviar Dados:**
   - Confira os dados exibidos, preencha o formulário correspondente e envie para o departamento.
   
8. **Conclusão:**
   - Parabéns! A aferição foi concluída com sucesso.


Através dessa sequência simples e direta, desde o acesso à página principal até o envio dos dados ao departamento responsável, é garantido um procedimento fluído e acessível a todos os usuários, não apenas simplificando a aferição, mas também assegurando a precisão e confiabilidade dos resultados obtidos.

# Detalhando o programa

Ainda neste contexto de simplificação e facilitação do uso foi projeto a página principal do site. O principal foco foi garantir uma experiência agradável, sendo simples e direta, fornecendo indicações claras ao usuário sobre o que precisa ser feito. 

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/cce2c685-f603-4eb9-a8a7-2c092d1b3fe5)

### Tour

Foi desenvolvido também um **tour** pelas principais funcionalidades do site, o qual é disponibilizado ao usuário por meio de uma mensagem de boas-vindas ao abrir a página pela primeira vez. Além disso, essa mensagem é exibida em todas as visitas subsequentes até que o usuário opte por desativá-la, clicando no rodapé do pop-up.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/ad9bcdc0-39ee-40db-8070-1abe04d76b61)

### Controle total da aplicação

Como já discutido anteriormente, todo o controle das informações solicitadas é gerenciado pelo site do aplicativo, desde sua abertura até o encerramento. Essa abordagem visa evitar uma alternância desnecessária entre plataformas, proporcionando uma experiência mais fluida para o usuário e reduzindo a possibilidade de confusão.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/a8df840d-2e82-4b2f-832f-0fbf1c5aadf1)

### Visualização instantânea dos dados

Os dados coletados são exibidos instantaneamente na página, oferecendo aos usuários uma visão imediata e atualizada do status do inventário.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/73f04d4c-71f9-484b-a892-050dcd5bc540)

### Formulário de envio completo

Permite o envio de dados coletados junto com informações relevantes sobre o colaborador associado a máquina.

# Página de Administrador
Reúne todos os dados recebidos, fornecendo uma visão detalhada de todo o processo. Além disso, oferece a capacidade de atualizar ou cadastrar informações sobre o hardware diretamente.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/69f3217f-64cd-4435-a6a9-eff4dbe18f52)

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/3c51c061-569d-46cc-a061-4aad8b13aa43)

### Comparação com dados anteriores
Na interface de administrador, é possível realiza a comparação dos dados coletados com registros anteriores da mesma máquina, facilitando a identificação de alterações ou discrepâncias ao longo do tempo.

#### Hardware
![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/5c8e4f7b-3db7-4b09-b112-b516f7d05430)

#### Software


Nessa tela, o sistema compara todos os softwares instalados na máquina verificada e seleciona aqueles que considera mais relevantes com base na lista de softwares pagos mantida pela empresa.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/adcf003f-a380-47a6-aad6-f88ab5606d7e)

O administrador, ao identificar algum software que julgue necessário associar à máquina, pode fazê-lo através do botão de adição (+). Após enviar essa ação, o programa será vinculado à máquina selecionada.

![Adicionando software](https://github.com/adryancf/aferidorDesktop/assets/adcionandoSoftware.gif)






  * **Controle total da aplicação**: Através da interface principal, os usuários têm controle completo sobre todas as etapas do processo, desde a [abertura]() do aplicativo até a obtenção dos dados necessários.
  * **Visualização instantânea dos dados**: Os dados coletados são exibidos instantaneamente na página, oferecendo aos usuários uma visão imediata e atualizada do status do inventário.
  * **Formulário de envio completo**: Permite o envio de dados coletados junto com informações relevantes sobre o colaborador associado a máquina.
  * **Interface de administrador abrangente**: Reúne todos os dados recebidos, fornecendo uma visão detalhada de todo o processo. Além disso, oferece a capacidade de atualizar ou cadastrar informações sobre o hardware diretamente.
  * **Comparação com dados anteriores**:  
  
Com essas funcionalidades, o AferidorDesktop simplifica todo o processo de aferição de hardwares e softwares, aumentando tanto a periodicidade quanto a confiabilidade dos dados obtidos.
