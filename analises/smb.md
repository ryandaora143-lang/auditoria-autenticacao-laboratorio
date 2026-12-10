# Análise de SMB

## Objetivo

Investigar os compartilhamentos disponíveis via SMB no Metasploitable 2 (10.0.2.4), enumerar usuários do sistema e testar a segurança da autenticação com password spraying.

## Enumeração de usuários

**Ferramenta usada:** enum4linux (clássica para enumeração SMB).

Resultado: **34 usuários** listados, sem necessidade de autenticação. Exemplos: `root`, `msfadmin`, `www-data`, `mysql`, `postgres`, `ftp`, `daemon`, entre outros (lista completa nos registros).

**Análise:** a maioria são contas de serviço do sistema (criadas automaticamente por softwares como MySQL, Apache, Postfix), não feitas para login humano. A exceção clara é `msfadmin`, a única conta com características de conta de usuário real.

## Acesso anônimo a compartilhamento

Comando usado:
```
smbclient //10.0.2.4/tmp -N
```

A flag `-N` indica login sem senha (anônimo). O acesso foi concedido com sucesso, permitindo visualizar arquivos dentro do compartilhamento `tmp`, sem fornecer nenhuma credencial.

## Password spraying

**Conceito:** diferente da força bruta tradicional (um usuário fixo, muitas senhas), o password spraying fixa um usuário (ou poucos) e testa contra uma lista pequena de senhas, reduzindo o risco de bloqueio de conta.

**Usuário escolhido:** `msfadmin`, com base na análise da enumeração (única conta plausível de uso humano entre as 34 encontradas).

**Comando usado:**
```
medusa -h 10.0.2.4 -u msfadmin -P smb-pass.txt -M smbnt -t 3
```

**Wordlist de senhas:** `smb-pass.txt`, com 25 senhas (14 genéricas comuns + `msfadmin`).

**Resultado:** credencial válida encontrada — `msfadmin` / `msfadmin` — em aproximadamente **10 segundos**.

## Análise de risco

- **Enumeração sem autenticação:** qualquer atacante na rede consegue levantar a lista de usuários do sistema sem precisar de senha, o que elimina a necessidade de adivinhar nomes de usuário antes de um ataque de força bruta.
- **Acesso anônimo a compartilhamento:** o compartilhamento `tmp` permite leitura de arquivos sem autenticação, expondo potencialmente dados sensíveis.
- **Credencial fraca/padrão:** a mesma senha `msfadmin` (já vista no FTP, associada a um usuário diferente) também é válida aqui, evidenciando reuso de senha entre contas e serviços.

## Dificuldades e aprendizados

- Inicialmente, foi necessário entender a diferença entre listar compartilhamentos (`-L`) e efetivamente entrar em um compartilhamento para ver seu conteúdo.
- O password spraying no SMB foi significativamente mais rápido que a força bruta no FTP (10s vs. ~13min), por usar uma wordlist pequena e um usuário já identificado como alvo plausível, em vez de testar múltiplos usuários.

## Evidências

| Evidência | Caminho |
|---|---|
| Saída do enum4linux com a lista de usuários | `evidencias/smb-enum-usuarios.png` |
| Acesso ao compartilhamento `tmp` (prompt smb, arquivos listados) | `evidencias/smb-tmp-anonimo.png` |
| Terminal com o comando do Medusa e a linha de sucesso | `evidencias/smb-medusa-sucesso.png` |
| Wordlist usada | `WORDLISTS/smb-pass.txt` |
