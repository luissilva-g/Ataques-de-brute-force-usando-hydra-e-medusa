# Ataques-de-brute-force-usando-hydra-e-medusa

1. Objetivo e escopo do laboratório
O objetivo do experimento foi avaliar a exposição de serviços de autenticação a ataques de tentativa de credenciais, utilizando ferramentas de auditoria de segurança em um ambiente isolado.

O laboratório foi composto por:

- Kali Linux: Máquina atacante e execução das ferramentas de auditoria
- Metasploitable 2:	Máquina de destino, intencionalmente vulnerável
- Rede Host-Only:	Comunicação isolada entre as máquinas
- Snapshots	Pontos de restauração do ambiente

Endereçamento identificado:
- Máquina de destino: 192.168.14.128
- Máquina atacante: endereço ainda não informado.
- Comunicação: rede Host-Only, sem acesso externo, conforme descrito.
A utilização de uma rede isolada é importante porque impede que os testes sejam direcionados acidentalmente a sistemas externos. Os snapshots também permitem restaurar o estado original das máquinas após os experimentos.

2. Descoberta do endereço IP
Na máquina Metasploitable 2, foi executado:
ip a

Explicação do comando
O comando ip é uma ferramenta de administração de rede do Linux. O parâmetro a é uma abreviação de address.

Ele apresenta informações sobre as interfaces de rede disponíveis, incluindo:
- Nome das interfaces.
- Endereços IPv4 e IPv6.
- Endereços MAC.
- Estado das interfaces.
- Informações de configuração da rede.
O resultado permitiu identificar o endereço IPv4 192.168.14.128, que posteriormente foi utilizado como destino das ferramentas de reconhecimento e auditoria.

3. Reconhecimento de rede com Nmap
Foi utilizado o Nmap para realizar o reconhecimento do alvo, identificando hosts, portas abertas e serviços disponíveis.

O parâmetro mencionado foi:
-sS


Explicação técnica
O -sS executa um TCP SYN Scan, também conhecido como Half-Open Scan.

O funcionamento ocorre, de maneira simplificada, da seguinte forma:
1. O Nmap envia um pacote TCP com a flag SYN.
2. Caso a porta esteja aberta, normalmente recebe SYN/ACK.
3. Caso esteja fechada, normalmente recebe RST.
4. O Nmap interpreta as respostas para classificar o estado da porta.
Diferentemente de uma conexão TCP convencional, o scanner não completa o handshake de três vias.

Por que esse procedimento foi importante?

O reconhecimento permitiu identificar os serviços disponíveis na máquina vulnerável e selecionar os protocolos que seriam submetidos aos testes de autenticação.

Um ponto importante: o -sS identifica estados de portas TCP, mas não realiza sozinho a detecção detalhada de versões dos serviços. Para isso, o Nmap oferece outros parâmetros, como -sV.

4. Primeiro cenário: força bruta contra FTP
O primeiro experimento teve como objetivo avaliar a segurança da autenticação do serviço FTP disponibilizado pela máquina Metasploitable 2.
4.1. Criação da wordlist de usuários
Foi utilizado:
echo -e "msfadmin\user\admin" > users.txt

4.2. Geração de senhas com Crunch
Foi utilizado o comando:
crunch 8 8 aidmn -t msf@@@@@ -o pass.txt


O Crunch é uma ferramenta de geração de wordlists. Ela permite criar combinações de caracteres de acordo com critérios definidos pelo operador.

Explicação dos parâmetros:
Parâmetro	Significado
- 8	Tamanho mínimo da senha
- 8	Tamanho máximo da senha
- aidmn	Conjunto de caracteres disponível
- -t	Define um padrão para as combinações
- msf@@@@@	Prefixo fixo msf e cinco posições variáveis
- -o pass.txt	Arquivo de saída
- O símbolo @ representa uma posição variável preenchida com caracteres minúsculos do conjunto padrão do Crunch, enquanto o conjunto informado restringe as combinações utilizadas.

Resultado esperado: geração de senhas de oito caracteres iniciadas por msf.

A combinação msfadmin é contemplada porque seus cinco caracteres finais utilizam letras presentes no conjunto informado.

4.3. Auditoria de autenticação FTP com Hydra
O comando utilizado foi:
hydra -L users.txt -P pass.txt 192.168.14.128 -t 6 ftp -V


O Hydra é uma ferramenta de auditoria de autenticação que permite testar combinações de usuários e senhas em diferentes protocolos.

Explicação dos parâmetros:

- hydra:	Executa a ferramenta
- -L users.txt:	Informa uma lista de usuários
- -P pass.txt:	Informa uma lista de senhas
- 192.168.14.128:	Endereço do alvo
- -t 6:	Define seis tarefas paralelas
- ftp:	Define o protocolo de autenticação
- -V:	Exibe as tentativas realizadas

4.4. Resultado obtido

O teste identificou as seguintes credenciais:
Usuário	msfadmin
Senha	msfadmin

Esse resultado demonstra que a autenticação do serviço FTP aceitava uma combinação de credenciais fraca e previsível.

4.5. Validação das credenciais

Após a descoberta, foi realizada uma tentativa de autenticação manual:
ftp 192.168.14.128


O comando inicia um cliente FTP e tenta estabelecer uma conexão com o servidor no endereço informado.

O objetivo foi verificar se as credenciais encontradas pelo Hydra também permitiam autenticação por meio de um cliente FTP convencional.


5. Segundo cenário: força bruta contra formulário de autenticação Web

O segundo experimento teve como objetivo testar a resistência de um formulário de autenticação web contra tentativas automatizadas de descoberta de credenciais.

O alvo utilizado foi o DVWA (Damn Vulnerable Web Application), uma aplicação intencionalmente vulnerável, desenvolvida para estudos de segurança de aplicações web.

5.1. Identificação do formulário
O endereço informado foi:
http://192.168.14.128/dvwa/login.php

5.2. Criação das wordlists
Foram criados dois arquivos:
- users2.txt: lista de possíveis usuários.
- pass2.txt: lista de possíveis senhas.
Esses arquivos foram utilizados como fontes de dados para o teste automatizado.

O uso de wordlists permite testar diferentes combinações sem precisar preencher manualmente o formulário a cada tentativa.

5.3. Execução com Medusa
A ferramenta escolhida foi o Medusa, um software de auditoria de autenticação paralela que oferece suporte a diferentes módulos de protocolos.

O comando registrado foi:
medusa -h 192.168.14.128 -U users2.txt -P pass2.txt -M http\
-m PAGE: '\dvwa\login.php' \
-m FORM: 'username=^USER^&password=^PASS^&Login=Login' \
-m FAIL: 'login failed' -t 6

5.4. Explicação dos parâmetros:

- medusa	Inicializa a ferramenta
- -h	Define o host de destino
- -U	Arquivo contendo usuários
- -P	Arquivo contendo senhas
- -M	Seleciona o módulo de autenticação
- -m	Informa parâmetros específicos do módulo
- PAGE	Identifica a página do formulário
- FORM	Descreve os campos enviados
- ^USER^	Marcador substituído pelo usuário da wordlist
- ^PASS^	Marcador substituído pela senha da wordlist
- FAIL	Indicador de falha de autenticação
- -t 6	Define o número de tarefas paralelas

5.5. Resultado obtido
O teste identificou as seguintes credenciais:
Resultado da auditoria Web
Serviço
HTTP / DVWA

Campo	Resultado
- Usuário:	admin
- Senha:	password
Esse resultado demonstra a fragilidade de credenciais previsíveis em aplicações web.

Também evidencia a importância de mecanismos de proteção contra tentativas repetidas de autenticação, como:
- Limitação de tentativas de login (rate limiting).
- Bloqueio temporário de contas.
- Autenticação multifator (MFA).
- Monitoramento de falhas de autenticação.
- Alertas para padrões anormais de acesso.

6. Terceiro cenário: enumeração de usuários e Password Spraying contra SMB
O terceiro experimento teve como objetivo investigar o serviço SMB (Server Message Block), responsável pelo compartilhamento de arquivos, diretórios, impressoras e outros recursos em redes.

Nesse cenário, foram utilizadas duas ferramentas:
- Enum4linux: enumeração de informações disponíveis no serviço SMB.
- Medusa: auditoria das combinações de usuários e senhas.

6.1. Enumeração com Enum4linux
Foi executado:
enum4linux -a 192.168.14.128 | tee enum4_output.txt

O Enum4linux é uma ferramenta utilizada para coletar informações de sistemas Windows e servidores Samba por meio de protocolos relacionados ao SMB.

Explicação dos parâmetros:
- enum4linux	Executa a ferramenta
- -a	Executa um conjunto amplo de verificações de enumeração
- 192.168.14.128	Endereço do servidor analisado
- \|	Encaminha a saída de um comando para outro
- tee	Exibe a saída e também grava em arquivo
- enum4_output.txt	Arquivo que armazena os resultados

O comando permite visualizar as informações coletadas diretamente no terminal e manter um registro para análise posterior.

Entre as informações que podem ser identificadas estão:
- Usuários cadastrados.
- Grupos existentes.
- Informações de domínio e sistema.
- Compartilhamentos disponíveis.
- Políticas e configurações relacionadas ao SMB.
A enumeração é uma etapa importante porque pode revelar informações que facilitam ataques posteriores contra serviços de autenticação.

6.2. Criação das wordlists SMB
Foi criada a lista de usuários:
echo -e "user\nmsfadmin\nservice" > smb_users.txt


E a lista de senhas:
echo -e "password\n123456\nWelcome123\nmsfadmin\nmsfadmin" > "senhas_spray.txt"

6.3. Password Spraying com Medusa
O comando registrado foi:
medusa -h 192.168.14.128 -U smb_users.txt -P "senhas spray.txt" -M smbnt -t 2 -T 50


O módulo smbnt é utilizado para realizar testes de autenticação contra serviços SMB compatíveis.

Explicação dos parâmetros:
- -h	Define o host de destino
- -U	Informa a lista de usuários
- -P	Informa a lista de senhas
- -M smbnt	Seleciona o módulo SMB NT
- -t 2	Define duas tarefas paralelas por host
- -T 50	Define o limite de tarefas paralelas entre hosts
  
6.4. Diferença entre Brute Force e Password Spraying
Esse experimento é especialmente interessante porque permite demonstrar uma diferença importante entre duas técnicas.
- Brute Force tradicional: Concentra várias tentativas de senha em uma conta.

Usuário: admin

Senhas:
123456
password
admin123
Welcome123


- Password Spraying: Testa uma mesma senha, ou um pequeno conjunto de senhas, em várias contas.
Senha: Welcome123

Usuários:
admin
user
msfadmin
service



A diferença é importante para a detecção de ameaças.

Enquanto um ataque de força bruta tradicional pode gerar muitas falhas concentradas em uma conta, o Password Spraying pode distribuir as tentativas entre diversos usuários para tentar evitar mecanismos de bloqueio por conta.

6.5. Validação dos compartilhamentos SMB
Após os testes, foi utilizado:
smbclient -L //192.168.14.128 -U msfadmin


O smbclient é um cliente de linha de comando utilizado para interagir com servidores SMB/Samba.

Explicação dos parâmetros:

- smbclient	Executa o cliente SMB
- -L	Solicita a listagem dos compartilhamentos
- //192.168.14.128	Endereço do servidor
- -U msfadmin	Define o usuário para autenticação
- 
Esse comando permite verificar quais compartilhamentos estão disponíveis para o usuário informado.

A etapa é importante porque a descoberta de credenciais não representa necessariamente acesso irrestrito aos recursos. É preciso verificar quais permissões a conta possui.

