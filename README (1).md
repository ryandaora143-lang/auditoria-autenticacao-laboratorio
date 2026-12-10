# Auditoria de Autenticação e Análise de Segurança em Serviços Linux

Projeto prático de pentest em ambiente controlado e isolado, simulando ataques de força bruta e password spraying contra serviços vulneráveis, com documentação completa de evidências, riscos e mitigações.

## Objetivo

Realizar uma análise técnica de segurança num ambiente virtual vulnerável: identificar serviços, investigar riscos de autenticação, executar ataques de força bruta controlados, documentar evidências e apresentar recomendações de mitigação.

## Ambiente

| Item | Detalhe |
|---|---|
| Virtualização | VirtualBox |
| Máquina de análise | Kali Linux (ataque + DVWA instalado localmente) |
| Máquina alvo | Metasploitable 2 — IP `10.0.2.4` |
| Rede | Internal Network (isolada, sem acesso à internet) |
| Ferramentas principais | Nmap, Medusa, enum4linux, smbclient |

⚠️ Todo o teste foi realizado em ambiente de laboratório próprio, isolado e autorizado. Nenhuma das técnicas aqui documentadas foi aplicada contra sistemas de terceiros.

## Metodologia

1. **Reconhecimento** com Nmap, para mapear serviços e versões expostas.
2. **Confirmação manual** de credenciais conhecidas antes de qualquer ataque automatizado.
3. **Força bruta / password spraying** com Medusa, priorizando credenciais documentadas do próprio ambiente antes de wordlists genéricas.
4. **Análise de risco** de cada achado, com CVE quando aplicável.
5. **Mitigações** propostas para cada vulnerabilidade.

## Resumo dos achados

| Etapa | Alvo | Técnica | Resultado |
|---|---|---|---|
| Reconhecimento | 10.0.2.4 | Nmap (`-sV -O -p-`) | 30 portas abertas; vsftpd 2.3.4 com CVE-2011-2523 |
| FTP | Porta 21 | Força bruta (Medusa, módulo `ftp`) | Credencial válida: `user` / `msfadmin` (~13 min) |
| SMB | Portas 139/445 | Enumeração (enum4linux) + password spraying (Medusa, módulo `smbnt`) | 34 usuários enumerados sem autenticação; acesso anônimo ao compartilhamento `tmp`; credencial válida `msfadmin` / `msfadmin` (~10 s) |
| Web (DVWA) | Formulário de login | Força bruta (Medusa, módulo `web-form`) | Credencial padrão válida: `admin` / `password` |

Detalhes completos de cada etapa, incluindo comandos usados e raciocínio, estão em `analises/`.

## Principais riscos identificados

- **Vulnerabilidade de código**: vsftpd 2.3.4 contém um backdoor conhecido (CVE-2011-2523).
- **Credenciais fracas/padrão**: três serviços diferentes aceitaram credenciais previsíveis ou documentadas publicamente.
- **Reuso de senha**: a senha `msfadmin` funcionou em contas diferentes, em dois serviços diferentes (FTP e SMB).
- **Exposição sem autenticação**: o SMB permitiu enumerar usuários do sistema e acessar um compartilhamento sem login.
- **Ausência de limitação de tentativas**: nenhum dos serviços testados bloqueou ou atrasou tentativas repetidas de login.

Recomendações detalhadas por serviço estão em `mitigacoes/recomendacoes.md`.

## Estrutura do repositório

```
auditoria-autenticacao-laboratorio/
├── README.md
├── docs/
│   ├── escopo.md
│   ├── metodologia.md
│   └── ambiente.md
├── wordlists/
│   ├── ftp-users.txt
│   ├── ftp-pass.txt
│   └── smb-pass.txt
├── analises/
│   ├── reconhecimento.md
│   ├── ftp.md
│   ├── smb.md
│   └── web.md
├── evidencias/
│   ├── registros/
│   └── imagens/
└── mitigacoes/
    └── recomendacoes.md
```

## Limitações e aprendizados

- O primeiro scan (portas 1-1024) cobriu apenas 12 das 30 portas realmente abertas, mostrando a importância de um escopo de reconhecimento completo antes de prosseguir.
- Wordlists genéricas grandes (175 usuários × 1022 senhas) tornaram o ataque de FTP impraticável em tempo razoável; reduzir para credenciais conhecidas do próprio ambiente tornou o ataque rápido e direcionado (50×100, ~13 min).
- No ataque ao DVWA, uma configuração incorreta da string de detecção de falha gerou falsos positivos (todas as tentativas marcadas como sucesso), corrigido ao comparar a mensagem exata de erro do formulário.
