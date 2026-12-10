# Reconhecimento de rede e serviços

> **RASCUNHO.** Organizei o seu conteúdo nas seções do plano. Antes de publicar, resolva todos os marcadores e apague esta legenda.
>
> - ⚠️ **[REVISAR]**: o texto precisa de ajuste (a dica indica o caminho, não a resposta).
> - ⏳ **[PENDENTE]**: falta conteúdo que só você pode pesquisar e escrever.
> - ✏️ **[PREENCHER]**: dado que eu não tenho (nome de arquivo, data, versão).

## 1. Objetivo

Descobrir quais serviços estão disponíveis no Metasploitable 2 (10.0.2.4) e identificar a função de cada um, em ambiente isolado e autorizado (VirtualBox, rede Internal Network).

## 2. Ambiente e metadados

| Item | Valor |
|---|---|
| Alvo | 10.0.2.4 (Metasploitable 2) |
| Máquina de análise | Kali Linux ✏️ **[PREENCHER: versão]** |
| Versão do Nmap | ✏️ **[PREENCHER]** |
| Data e hora dos scans | ✏️ **[PREENCHER]** |

## 3. Comandos executados

### Scan 1: portas well-known

```
sudo nmap -sV -p 1-1024 10.0.2.4
```

| Parâmetro | Explicação (sua) | Situação |
|---|---|---|
| `-sV` | Serve para identificar a versão do protocolo. | ⚠️ **[REVISAR]** Compare com a sua tabela: FTP é o protocolo; vsftpd 2.3.4 é o quê? |
| `-p 1-1024` | Especifica as portas a escanear. Escolhi as principais portas. | ⚠️ **[REVISAR]** Use o termo técnico para esse intervalo de portas. |
| `sudo` | Eleva o nível para executar comandos que eu não poderia normalmente. SYN scan só funciona como root; eu nem precisava ter usado `sudo`. | ⚠️ **[REVISAR]** Sem `sudo`, o scan ainda funcionaria? Com qual tipo de scan? |

### Scan 2: cobertura completa

```
✏️ [PREENCHER: comando exato que você usou]
```

Justificativa: ⏳ **[PENDENTE]** Por que rodar de novo, e qual era a sua hipótese antes de ver o resultado?

### Tipo de scan utilizado e por quê

> Sua explicação: "A diferença está nas requisições que cada um faz. O TCP acaba fazendo mais requisições e tendo que encerrar completamente todas elas, por isso é mais demorado. O SYN derruba as requisições quando descobre as portas abertas."

⚠️ **[REVISAR]**
- Descreva as mensagens do handshake com os nomes técnicos, para cada tipo de scan.
- ⏳ **[PENDENTE]** Falta a parte "por que isso importa para quem está sendo escaneado". Pense no que fica registrado no alvo em cada caso.

## 4. Resultados

Scan 1 (1-1024): **12** portas abertas. Scan completo: **30** portas abertas. O primeiro scan deixou de fora **18** serviços.

| Porta | Serviço | Versão detectada | Scan 1-1024 | Função (sua descrição) |
|---|---|---|---|---|
| 21 | ftp | vsftpd 2.3.4 | Sim | Protocolo usado para transferência de arquivos. |
| 22 | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) | Sim | Conexão remota; "evolução do telnet" com criptografia. ⚠️ **[REVISAR]** Existe um termo mais exato que "evolução". |
| 23 | telnet | Linux telnetd | Sim | Conexão remota, sem criptografia. |
| 25 | smtp | Postfix smtpd | Sim | Transferência de dados de e-mail. |
| 53 | domain | ISC BIND 9.4.2 | Sim | DNS: traduz nomes de domínio para endereço IP. |
| 80 | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) | Sim | Comunicação de servidores web (camada de aplicação do modelo OSI). |
| 111 | rpcbind | 2 (RPC #100000) | Sim | "Balcão de informações; quando um protocolo não tem porta específica, se aloca na 111." ⚠️ **[REVISAR]** Quem de fato escuta na 111, e o que ele informa a quem pergunta? Olhe as portas altas com "RPC" na versão. |
| 139 | netbios-ssn | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) | Sim | Compartilhamento de pastas e arquivos (SMB) sobre NetBIOS. |
| 445 | netbios-ssn | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) | Sim | Mesmo protocolo, direto sobre TCP/IP. ⚠️ **[REVISAR]** Samba e SMB do Windows são a mesma coisa? |
| 512 | exec | netkit-rsh rexecd | Sim | "Antigos comandos utilizados no SSH." ⚠️ **[REVISAR]** Pesquise a origem desses três serviços. |
| 513 | login | OpenBSD or Solaris rlogind | Sim | ⚠️ **[REVISAR]** Idem. |
| 514 | tcpwrapped | (sem versão) | Sim | ⏳ **[PENDENTE]** O que `tcpwrapped` significa? |
| 1099 | java-rmi | GNU Classpath grmiregistry | Não | ⏳ **[PENDENTE]** |
| 1524 | bindshell | Metasploitable root shell | Não | ⏳ **[PENDENTE]** |
| 2049 | nfs | 2-4 (RPC #100003) | Não | ⏳ **[PENDENTE]** |
| 2121 | ftp | ProFTPD 1.3.1 | Não | ⏳ **[PENDENTE]** |
| 3306 | mysql | MySQL 5.0.51a-3ubuntu5 | Não | ⏳ **[PENDENTE]** |
| 3632 | distccd | distccd v1 ((GNU) 4.2.4 (Ubuntu 4.2.4-1ubuntu4)) | Não | ⏳ **[PENDENTE]** |
| 5432 | postgresql | PostgreSQL DB 8.3.0 - 8.3.7 | Não | ⏳ **[PENDENTE]** |
| 5900 | vnc | VNC (protocol 3.3) | Não | ⏳ **[PENDENTE]** |
| 6000 | X11 | (access denied) | Não | ⏳ **[PENDENTE]** |
| 6667 | irc | UnrealIRCd | Não | ⏳ **[PENDENTE]** |
| 6697 | irc | UnrealIRCd | Não | ⏳ **[PENDENTE]** |
| 8009 | ajp13 | Apache Jserv (Protocol v1.3) | Não | ⏳ **[PENDENTE]** |
| 8180 | http | Apache Tomcat/Coyote JSP engine 1.1 | Não | ⏳ **[PENDENTE]** |
| 8787 | drb | Ruby DRb RMI (Ruby 1.8; path /usr/lib/ruby/1.8/drb) | Não | ⏳ **[PENDENTE]** |
| 41575 | java-rmi | GNU Classpath grmiregistry | Não | ⏳ **[PENDENTE]** |
| 42056 | mountd | 1-3 (RPC #100005) | Não | ⏳ **[PENDENTE]** |
| 50830 | status | 1 (RPC #100024) | Não | ⏳ **[PENDENTE]** |
| 55454 | nlockmgr | 1-4 (RPC #100021) | Não | ⏳ **[PENDENTE]** |

Tipo de dado a anotar: ⏳ **[PENDENTE]** Algumas portas altas desta tabela podem mudar se a máquina for reiniciada. Descubra por quê e registre isso como limitação.

## 5. Análise de riscos

### Suspeitas baseadas em versão

**vsftpd 2.3.4 (porta 21)**
> Sua anotação: "Uma vulnerabilidade de 2011 na porta 21."

⏳ **[PENDENTE]** Faltam: identificador CVE, o que exatamente foi alterado e a fonte (por exemplo, NVD).

**Telnet (porta 23)**
> Sua anotação: "O telnet por si só já é bem perigoso, não possui criptografia e se torna alvo de brute force com facilidade."

⚠️ **[REVISAR]** Separe dois riscos: o que é específico do Telnet e o que vale para qualquer serviço com senha. Para o primeiro, descreva o que um atacante na mesma rede conseguiria ver.

**Segunda suspeita com versão**

⏳ **[PENDENTE]** Escolha um serviço da tabela que tenha versão, e traga CVE, fim de suporte da versão e fontes.

### Serviços novos (acima da porta 1024)

⏳ **[PENDENTE]** Escolha os três que mais chamam a atenção do ponto de vista de **autenticação** e justifique com fonte.

## 6. Dificuldades e aprendizados

- O scan inicial (1-1024) encontrou 12 portas; o scan completo encontrou 30. ✏️ **[PREENCHER: o que você aprendeu com isso]**
- ✏️ **[PREENCHER: como você levou as evidências do Kali para o Windows]**

## 7. Evidências

| Evidência | Caminho |
|---|---|
| Saída bruta do scan 1 | ✏️ `evidencias/registros/` **[PREENCHER: nome do arquivo]** |
| Saída bruta do scan completo | ✏️ `evidencias/registros/` **[PREENCHER: nome do arquivo]** |
| Prints do terminal | ✏️ `evidencias/imagens/` **[PREENCHER: nomes]** |
