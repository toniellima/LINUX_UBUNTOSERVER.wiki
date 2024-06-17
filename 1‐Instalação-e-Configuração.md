Para começar a implementação, precisamos da ISO do Ubuntu Server 24.04 LTS, uma utilização nesse tutorial, disponível nesse link [Use essa ISO](https://ubuntu.com/download/server) . Essa ISO, será instalado no software de virtualização Oracle VM VirtualBox versão Versão 7.0.


## CONFIGURAÇÃO DA MÁQUINA VIRTUAL.
iremos criar nossa VM,
![começar intalação](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/f49b375b-d429-489c-bc65-640d28175154)
Em seguida, precisamos definir seu nome e o ISO Ubunto Server que baixamos, antes de apertar em "PRÓXIMO"
![INICIA UBUNTU](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/f16be7d4-f58a-4ce8-ae95-2105508ac621)
Agora precisamos definir o acesso à maquina virtual, você pode personalizar colocando outro nome de usuário e senha, ou deixando o padrão. Eu quis personalizar, depois podemos clicar em "PRÓXIMO"
![INICIA 1](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/23267298-6299-433e-b87c-910dac0c008e)
Vamos agora definir a capacidade de memória e processamento, esse sistema não precisa de muito, então podemos deixar apenas 4GB de RAM, depois podemos clicar em "PRÓXIMO"
![INICIA 2](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/f7d4bd28-6e5c-49c5-81e2-cf769483a95b)
Agora devemos escolher o tamanho do disco disponível para a máquina virtual. Aqui não precisamos de muito, então coloquei apenas 10GB de disco para o servidor, depois podemos clicar em "PRÓXIMO".
![INICIA 3](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/93c8bbfb-2bc1-4ebe-b791-8b9e05fd91c2)
Por fim, temos um resumo de como ficou nossa configuração, de uma conferida e depois clique em "FINALIZAR"
![começar intalação](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/91c70b80-51e2-449f-80b7-9eed78c0c26d)

## INSTALAÇÃO DO SERVIDOR.
Após aguardar o carregamento do processo de inicialização aparecerá uma janela para selecionar o idioma, localize a opção que deseja e clique na tecla "ENTER". Como esse tutorial está em português, selecionei ele mesmo.
![idioma](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/8c02d925-72f7-4d44-962f-8676b68cbf26)
Aqui você pode definir a interface de rede que irá utilizar, deixei do mesmo modo que o sistema apresentou
![limite](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/03ee0c93-12ca-4692-a36c-5bb17af53974)
As próximas etapas são: Configurar o proxy, Configurar Ubuntu Arquive Mirror e Configuração de armazenamento guiada onde você pode pular essas configurações não o interessam por agora. No caso desse projeto, não precisamos nos atentar a elas.
![ubunto 1](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/b066f27a-9809-4674-9dbe-b8f660b3dfcf)
Ao final será exibido um resumo de todas as configurações que selecionamos no caminho, verifique se está tudo correto. Se estiver ok, é só selecionar a conclusão.
![resumo config](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/440742c6-6aa8-4e8d-9bdb-4b14b1880a7e)
Irá aparecer um aviso, mas basta selecionar continuar e o processo de instalação vai iniciar.
![continue](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/f6c85b59-1ea1-4746-9133-7603a0b8db0e)
## CRIAR PERFIL DE ROOT DO SERVIDOR
Preencha as informações e não esqueça, você vai precisar delas para acessar no servidor
![tela usuario](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/b7731c6b-7a0c-4852-b48a-5840c1f9e191)
Após preencher as informações, selecione. Irá aparecer uma opção de atualização para o Ubuntu Pro, basta selecionar pular por agora e seguir adiante.
![usuar](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/b80245f2-73b4-488e-ab69-3c9cce498f06)
Essas instalações não são permitidas, só prossiga.
![perm](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/cb4594f4-0d7d-4530-b09c-4639898e16ce)
Aguarde a instalação. Se tudo deu certo, irá aparecer a opção reboot now nesse caso é só selecionar ela e aguardar o sistema operacional iniciar.
![finalizand](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/25825ed6-e17e-4d7a-a611-bd08e0abb646)
Ao carregar, você aparecerá solicitando que você entre com o usuário e a senha que você definiu. Pronto, o servidor já está no ponto para podermos iniciar os trabalhos.
![OK  SERV](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/88b23010-302e-453f-b317-480c03e47110)
Finalizamos a criação do nosso servidor.




