O AferidorDesktop é uma ferramenta desenvolvida para simplificar e otimizar o processo de inventário de máquinas e softwares em ambientes corporativos. Ao substituir o processo manual, que exigia visitas individuais a cada máquina, esta ferramenta permite a obtenção rápida e precisa de dados, com a premissa de que o próprio colaborador ou usuário da máquina possa realizar a coleta e enviá-la para o departamento responsável.

O sistema consiste em um programa Python instalado no computador do usuário e uma interface web que se conecta a esse programa, coordenando todas as etapas, desde a obtenção dos dados até o envio.

A seguir, há uma visão geral das funcionalidades oferecidas pelo programa, juntamente com uma descrição do processo de aferição facilitado por ele.

# Aferição dos dados da máquina

Nosso objetivo foi tornar o processo o mais simples e fluido possível, adotando passos rápidos e intuitivos para garantir acessibilidade a todos os públicos, inclusive aqueles com pouca familiaridade com a tecnologia.

![Fluxograma de Processos](https://github.com/adryancf/aferidorDesktop/blob/main/3.Manuais%20e%20Fluxogramas/FLUXOGRAMA/Processo%20de%20aferi%C3%A7%C3%A3o%20simplificado%20(aferidorDesktop).jpeg)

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

# Página Principal

Ainda neste contexto de simplificação e facilitação do uso foi projeto a página principal do site. O principal foco foi garantir uma experiência agradável, sendo simples e direta, fornecendo indicações claras ao usuário sobre o que precisa ser feito. 

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/cce2c685-f603-4eb9-a8a7-2c092d1b3fe5)

## Tutoriais e dicas de uso

Disponibilizamos um guia de uso para o usuário que tiver qualquer dúvida sobre o processo de aferição. Ele pode ser acessado clicando sobre o botão de ajuda e em "Guia de Uso".

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/96b0b6a1-8c2e-4bcf-b127-d48065139db2)

### Tuor

Foi desenvolvido também um **tour** pelas principais funcionalidades do site, o qual é disponibilizado ao usuário por meio de uma mensagem de boas-vindas ao abrir a página pela primeira vez. Além disso, essa mensagem é exibida em todas as visitas subsequentes até que o usuário opte por desativá-la, clicando no rodapé do pop-up.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/ad9bcdc0-39ee-40db-8070-1abe04d76b61)

## Controle total da aplicação

Como já discutido anteriormente, todo o controle das informações solicitadas é gerenciado pelo site do aplicativo, desde sua abertura até o encerramento. Essa abordagem visa evitar uma alternância desnecessária entre plataformas, proporcionando uma experiência mais fluida para o usuário e reduzindo a possibilidade de confusão.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/c5048273-a19f-423f-9f3f-bb1cb5e3322a)

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/bb188852-aaf2-4270-8e9c-6e3c4bd2e3d8)

## Visualização instantânea dos dados

Os dados coletados são exibidos instantaneamente na página, oferecendo aos usuários uma visão imediata e atualizada do status do inventário.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/73f04d4c-71f9-484b-a892-050dcd5bc540)

### Arquivos de Log (`Documents\AferidorDesktop\`)

Em conjunto, o programa armazena automaticamente um resumo completo da última aferição realizada na pasta AferidorDesktop dentro da pasta de Documentos do seu computador. Esse resumo abrange todos os dados enviados para o departamento, facilitando futuras consultas.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/7b3d300a-edfc-43e6-919b-f392479c2324)


Além disso, em caso de qualquer erro durante o processo, um arquivo de log é gerado e salvo junto ao resumo, detalhando o tipo de erro ocorrido para referência e correção.

## Formulário de envio completo

Permite o envio de dados coletados junto com informações relevantes sobre o colaborador associado a máquina.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/0803c918-6993-40ac-a46b-c166e3683249)


# Página de Administrador

Composto por duas abas, sendo a "Novos Registros" onde são reunidos todos os dados recebidos para oferecer uma visão abrangente do processo, com organização por setores e simplificação da atualização ou cadastro de informações sobre o hardware por meio de comparações com registros existentes. Enquanto a aba "Enviados" exibe todos os registros que foram enviados, fornecendo informações relevantes sobre essa inserção.

Além disso, esta página é protegida por senha, apresentando uma tela de login para que o usuário insira suas credenciais. Também há a opção de redefinir a senha, tanto através da página de login quanto pela barra de navegação da página do administrador.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/69f3217f-64cd-4435-a6a9-eff4dbe18f52)

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/3c51c061-569d-46cc-a061-4aad8b13aa43)

## Comparação com dados anteriores
Na interface de administrador, é possível realiza a comparação dos dados coletados com registros anteriores da mesma máquina, facilitando a identificação de alterações ou discrepâncias ao longo do tempo.

### Hardware

Observe na imagem abaixo como o sistema compara os dados e destaca claramente os campos divergentes. A proposta é atualizar o hardware com base nessas discrepâncias. Assim, ao enviar, apenas os campos distintos serão enviados para o banco de dados, efetuando a atualização da máquina.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/5c8e4f7b-3db7-4b09-b112-b516f7d05430)

O sistema também disponibiliza a capacidade de editar os dados de hardware, prevendo possíveis erros ou inconsistências, como a seleção incorreta do setor ou do funcionário, além de permitir a modificação de outras informações consideradas relevantes para o administrador.


![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/2211ce82-fb25-4e90-b419-7eae1272e543)

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/44407585-3e9f-48c1-a21f-e24cc552d20f)

### Software

Nessa tela, o sistema compara todos os softwares instalados na máquina verificada e seleciona aqueles que considera mais relevantes com base na lista de softwares pagos mantida pela empresa.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/adcf003f-a380-47a6-aad6-f88ab5606d7e)

O administrador, ao identificar algum software que julgue necessário associar à máquina, pode fazê-lo através do botão de adição (+). Após enviar essa ação, o programa será vinculado à máquina selecionada.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/27825e29-f13d-4853-a760-082e7b70d1ce)

# Envio dos dados

Conforme mencionado anteriormente, o sistema é configurado para enviar as disparidades entre os dados aferidos e os já existentes no banco de dados, durante os processos de atualização. Dentro desse contexto, antes do envio, um resumo completo do que será enviado é exibido para que o administrador possa revisar e confirmar.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/e37bc1b5-b9fd-452c-b3c1-f95886a15009)

Após a confirmação do envio, na aba "Enviados", você pode verificar o registro inserido, incluindo detalhes como o tipo de envio, o usuário responsável e a data da realização. Se quiser mais informações sobre um envio específico, basta clicar sobre ele para acessar os detalhes detalhados.

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/282245ed-ecf3-434a-aa40-517da347596a)

![image](https://github.com/adryancf/aferidorDesktop/assets/70554459/da309c5c-fa5c-4f43-9f42-6da5c07a679e)

# Formulário de avalição

Para compreender as dificuldades enfrentadas pelos usuários e aprimorar tanto o sistema quanto os processos previstos, foi desenvolvido um formulário de opinião. Este formulário é disponibilizado ao usuário ao finalizar a aferição, permitindo que ele forneça feedback voluntariamente.



**Com essas funcionalidades, o AferidorDesktop simplifica todo o processo de aferição de hardwares e softwares, aumentando tanto a periodicidade quanto a confiabilidade dos dados obtidos.**
