# Análise de FTP

## Objetivo

Investigar a configuração do serviço FTP (porta 21) do Metasploitable 2 (10.0.2.4) e testar a segurança da autenticação com força bruta.

## Reconhecimento prévio

Identificado na etapa de reconhecimento: **vsftpd 2.3.4**, versão com vulnerabilidade de código conhecida (**CVE-2011-2523**), que contém um backdoor acionado quando um nome de usuário contém a sequência `:)`, abrindo um shell sem autenticação na porta 6200/tcp.

## Confirmação manual de credencial

Antes do ataque automatizado, foi testada manualmente uma credencial específica (abordagem mais rápida e direcionada que um ataque cego):

```
medusa -h 10.0.2.4 -u user -p msfadmin -M ftp -t 2 -f
```

Resultado: login aceito, confirmando a validade da credencial antes de partir para a força bruta com wordlist.

## Força bruta com wordlist

**Comando usado:**
```
medusa -h 10.0.2.4 -U users.txt -P pass.txt -M ftp -t 2 -f
```

**Wordlist:** reduzida de uma lista genérica de 175 usuários × 1022 senhas (que tornava o ataque impraticável em tempo razoável) para **50 usuários × 100 senhas**, focando em credenciais plausíveis/conhecidas do ambiente.

**Resultado:** credencial válida encontrada — **`user` / `msfadmin`** — em aproximadamente **13 minutos**.

## Análise de risco

- **vsftpd 2.3.4** possui vulnerabilidade de execução remota de comandos sem autenticação (CVE-2011-2523), independente de qualquer problema de senha.
- **Credencial fraca** (`user`/`msfadmin`) ativa, permitindo autenticação válida no serviço.
- **FTP sem criptografia:** o protocolo transmite usuário, senha e dados em texto claro, expondo credenciais a qualquer um capaz de capturar o tráfego de rede.

## Lição de metodologia

A wordlist genérica grande (175×1022 = 178.850 combinações) tornava o teste de força bruta extremamente lento, chegando a parecer travado. Reduzir o escopo para credenciais plausíveis e conhecidas do próprio ambiente (50×100 = 5.000 combinações) tornou o ataque viável e rápido, evidenciando a importância de uma wordlist bem direcionada em vez de um ataque cego e genérico.

## Dificuldades e aprendizados

- Confusão inicial entre as flags `-U`/`-P` (arquivo de lista) e `-u`/`-p` (valor único) do Medusa, causando erros de sintaxe nas primeiras tentativas.
- Sem a flag `-f`, o Medusa continua testando todas as combinações mesmo após encontrar uma válida, e troca de usuário reiniciando a contagem de senhas a cada novo usuário testado — comportamento que inicialmente pareceu um "reinício" indevido do ataque.

## Evidências

| Evidência | Caminho |
|---|---|
| Confirmação manual da credencial (login aceito) | `evidencias/ftp-credencial-manual.png` |
| Terminal com o comando final do Medusa e a linha de sucesso | `evidencias/ftp-medusa-sucesso.png` |
| Wordlists usadas (usuários e senhas) | `evidencias/ftp-wordlists.png` |
| Saída bruta completa do Medusa | `evidencias/registros/ftp-resultado.txt` |
| Wordlists | `WORDLISTS/ftp-users.txt`, `WORDLISTS/ftp-pass.txt` |
