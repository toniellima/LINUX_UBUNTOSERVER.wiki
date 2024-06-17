Vamos fazer instalação, mais antes, vamos configurar o SSH. Abra o arquivo sshd_configcom o editor de texto nano. No arquivo descomente a linha da porta, aqui você pode deixar o padrão 22 ou escolher uma de sua preferência. Depois disso, salve o arquivo escrevendo ctrl+oou ctrl+xe depois e seguido de enter.
* ANTES DE INICIAR: Utilize o comando `sudo su` para garantir que esteja como usuário root
* Vamos configurar o SSH
* Para isso, acesse o arquivo `sshd_config` utilizando o comando `nano /etc/ssh/sshd_config`
* Retire o comentário (remova o #) da linha que dizPort 22``
* Use o comando `Ctrl + O` para salvar e `Ctrl + X` para sair.
![nano](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/4b89d731-2575-4115-8252-da82fb47dcff)
* Iremos verificar o status do SSH
* Use o comando `/etc/init.d/ssh start` para iniciar o serviço
* Após o `start`, use o comando `/etc/init.d/ssh status` para verificar o status
![status](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/98ccd41b-ecf2-4d49-be12-a77111ee969c)
## Instalações adicionais.
* Estaremos realizando mais uma instalação para nos permitir utilizar alguns comandos
* Use o comando `apt install links net-tools iptraf iptraf-nge `confirme
![iptraf](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/cd4533e8-7e39-4646-8433-6a4067c122e6)
