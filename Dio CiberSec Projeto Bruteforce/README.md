Olá me chamo Vinícius, sou estudante do curso de cibersegurança da DIO, fornecido pelo Santander.

Este projeto e arquivo serve exclusivamente para demonstrar e detalhar as habilidades e os conteúdos aprendidos que foram fornecidos durante os módulos do curso.

Principais objetivos:

* Criação e configuração de ambientes controlados e compreensão dos ataques de força bruta.
* Aprender a utilizar as ferramentas fornecidas e identificar vulnerabilidades em serviços e métodos.
* Estudar e entender medidas de prevenção e mitigação.

As ferramentas utilizadas foram:

VirtualBox - Software para criar e utilizar máquinas virtuais.
Kali Linux - Sistema operacional Linux com ferramentas voltadas para os objetivos do curso.
Metasploitable 2 - Ambiente propositalmente vulnerável, executado em uma rede isolada.
Medusa - Ferramenta de força bruta.
Hydra - Ferramenta de força bruta.
Nmap - Ferramenta de rede e auditoria de segurança.
FTP - Protocolo de transferência de arquivos
DVWA - Aplicação web propositalmente vulnerável.
ENUM4 - ferramenta de código aberto para enumerar informações de sistemas Windows e Samba.
SMB - Serviço de compartilhamento da Microsoft

Configuração do ambiente:

- Máquina 1: Kali Linux
- Máquina 2: Metasploitable 2
- Rede: Host-only

O objetivo dos ataques é entender como uma política ruim de senhas, uma péssima segurança em tentativas de autenticação, restringir acesso a serviços de privilégio do desenvolvedor, ausência de recursos modernos, falta de monitoramente podem abrir portas para tentar acessar um serviço importante e sensível de um determinado ou host/cliente

Primeiro Ataque (Ataque de força bruta ao serviço FTP (vsftpd 2.3.4).) *

- Aqui entendemos como um ataque de força bruta pode ser usado para entrar em um serviço ftp sem criptografia e sem métodos seguros de proteção.

A primeira coisa a ser feita na auditoria é o processo de enumeração, em que se identificam os serviços e métodos usados pela rede.
No Metasploitable 2, precisamos identificar o IP do host, usando o comando "ip a", recebendo a resposta de que precisamos, que é inet 192.168.56.102/24, o IP do host.
Agora, tendo o endereço do host, podemos começar o processo de enumeração.

O processo foi feito pelo terminal do Kali Linux, usando a ferramenta Nmap.
No terminal, colocamos "nmap -sV(Versão do serviço) -p(portas utilizadas) 21,22,80,445,139(Portas TCP associadas a diferentes serviços de rede.) 192.168.56.102(IP do Host)". Se tudo estiver correto, esse comando irá retornar a varredura com o que foi pedido.

21/tcp open ftp vsftpd 2.3.4 (nosso alvo)

Agora, identificado um potencial ponto de vulnerabilidade (na porta 21, que está aberta utilizando o serviço FTP na versão vsftpd 2.3.4), vamos confirmar se o serviço pode receber uma conexão.

No terminal do Kali, tentamos nos conectar ao serviço FTP, o que acaba retornando:

Connected to 192.168.56.102
220 (Vsftpd 2.3.4)

O principal problema é que não temos o usuário nem a senha do serviço, então precisamos descobrir ambos através de um ataque de força bruta, que será feito na ferramenta Medusa.

Antes de começar o ataque, vamos criar duas listas para serem usadas pela ferramenta, users.txt e pass.txt.

Dentro do terminal, utilizamos o comando echo para criar as duas listas de usuários e senhas fictícias do laboratório.

Dando Enter, criamos duas listas com esses textos e agora podemos usá-las como referência para o ataque com o Medusa.

Utilizamos a ferramenta Medusa para realizar o teste de autenticação no ambiente controlado.

Se o usuário e a senha estiverem dentro das listas, a ferramenta poderá retornar a informação de SUCCESS com o usuário e a senha do serviço FTP. Após isso, os resultados devem ser validados no próprio laboratório.

Os meios de prevenção dessa vulnerabilidade:

- Políticas de senhas fortes.
- Limitação de tentativas de autenticação.
- Bloqueio temporário após sucessivas tentativas malsucedidas.
- Monitoramento de tentativas de acesso.
- Restrição de acesso ao serviço.
- Substituição do FTP convencional por alternativas seguras, como SFTP, para proteger os dados em trânsito.

Segundo Ataque (Ataque Brute Force ao Formulário DVWA — Aplicação Web) *

Objetivo - Compreensão de como o ataque pode ser feito a falta de mitigações e prevenções do formulário DVWA, entendendo como ele se comporta, e como envia dados para o servidor.

Observação — Durante a execução da metodologia apresentada no curso, foram identificados falsos positivos nos resultados retornados pelo Medusa. Os resultados indicavam autenticações bem-sucedidas, embora a aplicação rejeitasse as credenciais durante a validação manual. Diante dessa inconsistência, optou-se pela utilização de uma ferramenta alternativa, o Hydra.

Inicialmente, precisamos analisar o comportamento do formulário de autenticação, acessando a página do DVWA (192.168.56.102/dvwa/login.php).

Nosso objetivo é entender como o formulário funciona por trás da página web e verificar se existem falhas nos mecanismos de proteção contra sucessivas tentativas de autenticação.

A utilização do método POST e a possibilidade de visualizar os parâmetros do formulário não constituem vulnerabilidades por si só. A vulnerabilidade está na ausência ou insuficiência de mecanismos de proteção contra ataques de força bruta.

Com o botão direito do mouse, selecionamos a opção de inspecionar e entramos na janela de inspeção da página.

Após isso, vamos entrar na aba de rede (Network) da janela, que, no início, estará vazia.

Como nosso objetivo é entender como esse formulário envia seus dados, teremos que criar uma requisição com uma tentativa de login, escrevendo qualquer coisa nos campos Username e Password da página e, logo após, clicando no botão de Login.

Feito isso, irão aparecer as requisições na janela de rede da ferramenta de inspeção. Novamente, nosso objetivo aqui é entender como a página envia os dados para o servidor.

A requisição POST é feita para isso, já que o método POST envia dados da página/cliente para o servidor.

Clicando na requisição com o método POST, vamos à parte de Request da requisição, em que estará a carga útil (payload) da nossa requisição enviada ao servidor.

A página também retorna uma mensagem de "Login Failed" quando o login não é bem-sucedido.

Antes de iniciar o teste, vamos precisar criar as listas que serão usadas como referência pelo Hydra.

No terminal, utilizamos o comando echo para criar as duas wordlists necessárias para o Hydra.

Após analisar o comportamento da autenticação e criar as wordlists, podemos realizar o teste de força bruta com o Hydra no ambiente controlado, documentando os resultados e verificando a existência de mecanismos de proteção contra sucessivas tentativas de autenticação.

no Terminal, hydra -L users.txt -P pass.txt 192.168.56.102 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&login=login:Login failed" -v
-L serve para referenciar a wordlist users.txt e o -P a pass.txt, 192.168.56.102 é o host e http-post-form é para selecionar o ataque ao formulário, usando a requisição POST, o caminho na página, os parâmetros username e password usando ^USER^ e ^PASS^ que o hydra identifica para substituir, O parâmetro de Login e a mensagem que retorna caso ele não seja bem sucedido e -v para mostrar todas as operações sendo feitas!

Com isso o HYDRA irá começar o ataque testando as palavras nas wordlists e se alguma delas estiver certas(Ambos do users e pass.txt), ele irá retornar a mensagem com o login e a senha

Já com o login e senha em mãos você retorna a página da DVWA e faz o Login usando as credenciais obtidas, e você estará dentro :)

- Políticas de senhas fortes.
- Limitação de tentativas de autenticação.
- Bloqueio temporário após sucessivas tentativas malsucedidas.
- Monitoramento de tentativas de acesso.
- Restrição de acesso ao serviço.
- Implementação de autenticação multifator (MFA).
- Limitação da frequência de requisições de autenticação (Rate Limiting).
- Monitoramento de atividades suspeitas.
- Implementação de CAPTCHA adaptativo.
- Utilização de mensagens genéricas de falha de autenticação.
- Atualização periódica da aplicação e de suas dependências.

Terceiro ataque (Ataque em cadeia, Enumeração SMB, e Password Spraying)

Aqui há uma simulação antes, como se eu tivesse conseguido acesso a uma rede interna usando um tipo de ataque de engenharia social conhecido como Phishing, e descobrimos um servidor SMB ativo.

Também utilizaremos um método ligeiramente diferente, vamos testar multiplos usuários usando várias senhas simples possiveis, conhecido como SPRAY, um tipo de método de ataque que usa senhas simples para múltiplos usuarios.

Objetivo - Compreender o ataque de enumeração spray contra o serviço Server Message Block(SMB)

Primeiro de tudo, precisamos identificar a existência de usuarios reais no sistema, a enumeração de usuarios, usando uma ferramenta chamada ENUM4, que é uma ferramenta de enumeração de informações de sistemas windows e samba

no terminal iremos usar o comando {enum4linux -a 192.168.56.102 | tee enum4_output.txt}, -a serve para indicar a ferramenta de utilizar todas tecnimas de enumeração possiveis, e o tee enum4_output.txt serve para gravar a saída do comando em um arquivo.

depois iremos abrir o arquivo que foi criado pelo comando no enum4, {less enum4_output.txt}, identificando as informações que o enum4 nos deu, como a lista de usuarios do servidor

Após isso iremos criar uma lista de usuarios, com os users que foram encontrados na lista de enum4, e também criar uma lista de senhas comuns possiveis 

usando o comando echo -e "usuarios\nusers" > smb_users.txt e echo -e "senhas\npass" > senhas_spray.txt

Agora com a lista de usuarios e senhas criadas, vamos utilizar o medusa para executar o ataque

{medusa -h 192.168.56.102 -U smb_users.txt e -P senhas_spray.txt -M smbnt -t 2 e -T 50} - -M smbnt é o metodo SMB/SAMBA e os -t e -T — Controlam o paralelismo das tarefas executadas pelo Medusa.

com isso o Medusa irá nos retornar as informações do ataque, e se for bem sucedido irá nos retornar com users e senhas 

Já com os users e senha em mãos vamos nos conectar ao user com o smbclient, {smbclient -L //192.168.56.102 -U msfadmin} -U sendo o usuario que queremos nos conectar

Colocamos a senha obtida pelo enum4 também e se tudo estiver certo, estaremos dentro de um usuário do servidor SMB ativo :)

Medidas de prevenção e mítigação:

- Implementação de políticas de senhas fortes.
- Proibição de senhas comuns, previsíveis ou previamente comprometidas.
- Limitação de tentativas de autenticação.
- Bloqueio temporário de contas após sucessivas tentativas malsucedidas.
- Monitoramento de falhas de autenticação envolvendo múltiplos usuários.
- Restrição da enumeração não autorizada de usuários.
- Desativação de acessos anônimos ao SMB.
- Desativação de contas inativas ou desnecessárias.
- Implementação do princípio do menor privilégio.
- Segmentação da rede.
- Restrição do acesso ao SMB por meio de firewalls.
- Desativação de versões obsoletas do protocolo, como SMBv1.
- Implementação de assinatura e criptografia SMB, quando aplicáveis.
- Atualização periódica dos sistemas e serviços.
- Treinamento de funcionários contra phishing e engenharia social.

Com este projeto, aprendi três cenários distintos de testes de segurança de autenticação apresentados durante o curso da DIO. Desenvolvi conhecimentos sobre enumeração, payloads, comandos Linux, funcionamento de protocolos de rede, identificação de vulnerabilidades e medidas de prevenção e mitigação.