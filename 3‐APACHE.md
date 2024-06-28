## Instalação.
Vamos instalar nosso servidor web
Para isso, usaremos o comandoapt `install apache2 apache2-doc php`
Quando questionado, clique em `s` e confirme com a tecla `enter` para obrigação de instalação
![ap](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/47374e05-7008-466a-bdeb-38c36207f247)
## Configuração

# Checar arquivos
Iremos verificar os arquivos após a instalação
Para isso, usaremos o comando `cd /etc/apache2/` e depois `ls -l`
![ap 2](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/59b5adcb-4e87-45d1-9bf2-bc8ea7d1ed3f)
## Editar apache.conf
# * Iremos editar o arquivo `apache2.conf`
* Para isso, usaremos o comando `nano apache2.conf`
![alterar](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/5945952c-54a9-4f60-b679-9560515da623)
![altera 1](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/ad59552b-b710-492a-9c47-5e949c54dea1)
## Checar status
Iremos verificar o status do nosso servidor web
Primeiro vamos dar um reinício. Comando:`/etc/init.d/apache2 restart`
Depois, usaremos o comando`/etc/init.d/apache2 status`

![prim 5](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/d889b6ec-ea6d-4be5-9c13-126c8384966c)

* Iremos modificar o arquivo de configuração
* Para isso, utilizaremos o comandonano sites-enabled/000-default.conf
![prim 6](https://github.com/toniellima/LINUX_UBUNTOSERVER/assets/117127841/cc6c4098-6a9d-48b9-9ce7-65499f8c3448)
