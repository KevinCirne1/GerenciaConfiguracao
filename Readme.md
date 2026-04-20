Configuração de Serviços: SSH e Firewall (UFW) no Ubuntu 24.04

Este projeto apresenta a documentação técnica para configuração de acesso remoto seguro e políticas de firewall em servidores Linux, utilizando Docker como ambiente de simulação para a disciplina de Gerência de Configuração de Serviços para Internet. 

A documentação segue práticas baseadas nas documentações oficiais da DigitalOcean e Cyberciti.

1. Preparo do Ambiente

Utilizaremos o Ubuntu 24.04. Para que o firewall (UFW) funcione corretamente dentro do Docker, o container deve ser iniciado em modo privilegiado.
  Criar e acessar o container:
  docker run -it --privileged -p 2222:22 --name server-gerencia ubuntu:24.04 /bin/bash

  Atualizar repositórios e instalar pacotes base:
	apt update && apt upgrade -y
	apt install openssh-server ufw nano -y
	service ssh start
  
-----------------------------------------------------------------------------------------------------------------------------------------------
2. Configuração do SSH (OpenSSH)
Acessos via chaves criptográficas são o padrão ouro de segurança.

	1. No seu Host (sua máquina física):
	Gere um par de chaves ed25519 (mais modernas e seguras que RSA) e copie o conteúdo da chave pública exibida.

	ssh-keygen -t ed25519
	cat ~/.ssh/id_ed25519.pub

	2. No Servidor (Container):
	Crie o diretório SSH e insira a chave pública autorizada.

	mkdir -p ~/.ssh
	chmod 700 ~/.ssh
	echo "SUA_CHAVE_PUBLICA_AQUI" >> ~/.ssh/authorized_keys
	chmod 600 ~/.ssh/authorized_keys

	3. Reforço de Segurança (Desabilitar Login por Senha):
	Acesse o arquivo de configuração do SSH:

	nano /etc/ssh/sshd_config

	Garanta que as seguintes diretivas estejam assim:

	PasswordAuthentication no
	PubkeyAuthentication yes

	Reinicie o serviço para aplicar:
	service ssh restart
-----------------------------------------------------------------------------------------------------------------------------------------------

3. Gerenciamento de Firewall (UFW)

	1. Verificação de IPv6:
	Certifique-se de que o UFW está configurado para suportar IPv6.

	nano /etc/default/ufw

	Verifique se a linha IPV6=yes está presente e correta.


	2. Definir políticas padrão:

	ufw default deny incoming
	ufw default allow outgoing


	3. Permitir SSH com Proteção (Rate Limiting):
	Em vez de usar apenas o allow, será usado o limit com o perfil de aplicativo do OpenSSH. Isso nega conexões de um endereço IP que tentou	iniciar 6 ou mais conexões nos últimos 30 segundos.

	# Para listar os perfis de aplicativos disponíveis:
	ufw app list

	# Para liberar com limite de conexões:
	ufw limit OpenSSH

	4. Ativar e Verificar:
	Confirme com 'y' quando o UFW avisar sobre possíveis interrupções de conexões SSH.

	ufw enable
	ufw status verbose

-----------------------------------------------------------------------------------------------------------------------------------------------

4. Testando a Conexão:

	Para validar se a configuração foi um sucesso, abra um novo terminal na sua máquina host (física) e tente acessar o container.

	Como foi mapeado a porta 22 do container para a porta 2222 do host na criação do Docker, o comando será:

	ssh -i ~/.ssh/id_ed25519 -p 2222 root@localhost

	Se foi criado um usuário específico no Linux, troque root pelo nome do usuário.

	Se a configuração foi feita corretamente, você acessará o terminal do container sem que nenhuma senha seja solicitada.
-----------------------------------------------------------------------------------------------------------------------------------------------

5. Tabela de Comandos Úteis de Manutenção:

	Comando	                Descrição
	ufw status numbered:	Lista as regras com índices (útil para apagar uma regra específica).
	ufw delete [número]:	Remove uma regra específica da tabela do firewall.
	service ssh restart:	Reinicia o SSH, necessário após qualquer edição no sshd_config.
	ufw reload:		        Recarrega as configurações do UFW sem derrubar o serviço.
