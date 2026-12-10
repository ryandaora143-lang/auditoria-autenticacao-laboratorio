# Análise Web (DVWA)

## Objetivo

Explorar o serviço HTTP do laboratório, representado pelo DVWA instalado localmente no Kali, e testar força bruta automatizada contra o formulário de login.

## Preparação do ambiente

- DVWA instalado no próprio Kali (servidor web, PHP e banco de dados já presentes no Kali, apenas desligados por padrão).
- Nível de segurança do DVWA ajustado para **Low**, que não aplica proteções contra força bruta (diferente do nível padrão, "Impossible", que bloqueia tentativas repetidas).

## Ataque de força bruta no formulário de login

**Ferramenta:** Medusa, módulo `web-form`.

O módulo `web-form` exige, num único parâmetro `-m`, três informações:
1. O caminho da página de login.
2. Os nomes dos campos do formulário, com marcadores especiais (`^USER^`, `^PASS^`) indicando onde entram os valores testados.
3. Uma palavra que identifica quando o login falhou, para o Medusa diferenciar tentativa bem-sucedida de malsucedida.

**Credenciais testadas:** `admin`, `gordonb`, `1337`, `pablo`, `smithy` (usuários) e uma lista de senhas comuns, incluindo a credencial padrão documentada do DVWA.

**Resultado:** credencial válida encontrada — `admin` / `password` — que corresponde à credencial padrão publicamente documentada do DVWA.

## Dificuldade encontrada

Na primeira tentativa, o Medusa marcou **todas** as combinações como sucesso. Causa identificada: a string configurada para indicar falha de login não correspondia exatamente à mensagem de erro real exibida pela página, então o Medusa nunca conseguia detectar uma tentativa como "falha", classificando tudo como sucesso (falso-positivo generalizado).

Apesar do erro de configuração da ferramenta, o achado em si (`admin`/`password`) é válido, pois corresponde à credencial padrão oficialmente documentada do DVWA — confirmação independente do resultado do Medusa.

## Análise de risco

- **Credencial padrão não alterada:** o DVWA, assim como o Metasploitable, mantém a credencial padrão de fábrica, amplamente documentada e conhecida publicamente.
- **Ausência de limitação de tentativas:** nenhuma das tentativas (nem as centenas testadas durante o diagnóstico do falso-positivo) foi bloqueada, atrasada ou sinalizada pelo sistema, confirmando a falta de proteção contra força bruta no nível Low.

## Dificuldades e aprendizados

- A sintaxe do módulo `web-form` do Medusa é mais complexa que a dos módulos `ftp` e `smbnt`, exigindo inspecionar o código-fonte da página para identificar os nomes corretos dos campos do formulário.
- Um resultado "bom demais" (100% de sucesso) é sinal de alerta de erro de configuração, não de vulnerabilidade real — vale sempre confirmar o achado por outro meio (neste caso, a documentação pública da credencial padrão).

## Evidências

| Evidência | Caminho |
|---|---|
| Tela de login do DVWA | `evidencias/web-dvwa-login.png` |
| Terminal com o comando do Medusa (módulo web-form) e resultado | `evidencias/web-medusa-resultado.png` |
| Mensagem de erro de login (usada para configurar a detecção de falha) | `evidencias/web-mensagem-erro.png` |
