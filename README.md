# 🔐 Auditoria de Segurança — Laboratório Prático

Projeto de auditoria de segurança desenvolvido em um ambiente controlado, utilizando Kali Linux e Metasploitable 2. O objetivo é identificar vulnerabilidades em serviços de rede e aplicações Web, documentar os resultados e apresentar recomendações de segurança.

## 🎯 Objetivos

- Realizar reconhecimento de serviços e portas.
- Auditar autenticação FTP utilizando Medusa.
- Identificar vulnerabilidades Web com DVWA.
- Investigar permissões e compartilhamentos SMB.
- Documentar vulnerabilidades e propor medidas corretivas.

## 🖥️ Ambiente de laboratório

| Componente | Descrição |
|---|---|
| Sistema de auditoria | Kali Linux |
| Sistema-alvo | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede | Bridge |
| IP do alvo | `192.168.3.65` |

## 🛠️ Ferramentas utilizadas

- **Nmap:** reconhecimento de portas e serviços.
- **Medusa:** auditoria de autenticação.
- **smbclient:** enumeração e testes de compartilhamentos SMB.
- **DVWA:** ambiente de treinamento para vulnerabilidades Web.
- **Kali Linux:** plataforma de testes.

## 🔎 Testes realizados

### 1. Reconhecimento de rede

Identificação de portas abertas e serviços disponíveis no Metasploitable 2.

Principais serviços identificados:

- FTP — porta 21
- SSH — porta 22
- HTTP — porta 80
- Samba — portas 139 e 445
- MySQL — porta 3306

Evidência: `evidencias/01-reconhecimento/`

### 2. Auditoria FTP

Foi utilizada a ferramenta Medusa para testar a resistência da autenticação FTP.

**Resultado:** identificação de credencial padrão válida:

- Usuário: `msfadmin`
- Senha: `msfadmin`

Evidência: `evidencias/02-ftp/`

### 3. Auditoria Web — DVWA

Foram realizados testes com o nível de segurança Low.

**SQL Injection (SQLi)**

A entrada `1' OR '1'='1` provocou o retorno de múltiplos registros, demonstrando falha no tratamento dos parâmetros da consulta SQL.

**Cross-Site Scripting (XSS Reflected)**

Foi demonstrada a execução de JavaScript por meio de uma entrada refletida pela aplicação.

Evidências: `evidencias/03-dvwa/`

### 4. Auditoria SMB — Samba

Foram identificados os compartilhamentos disponíveis por meio de acesso anônimo.

**Resultados:**

- Enumeração anônima permitida.
- Leitura do compartilhamento `tmp` permitida.
- Escrita no compartilhamento `tmp` permitida.
- Acesso anônimo ao compartilhamento `opt` negado.

Evidências: `evidencias/04-smb/`

## 📸 Evidências dos testes

### Reconhecimento de rede
![Resultado Nmap](evidencias/01-reconhecimento/nmap-servicos.png)

### Auditoria Web — DVWA

**SQL Injection**

![SQL Injection](evidencias/03-dvwa/sqli-low.png)

**XSS Reflected**

![XSS Reflected](evidencias/03-dvwa/xss-reflected.png)

**Interface DVWA**

![DVWA](evidencias/03-dvwa/dvwa.png)

## ⚠️ Vulnerabilidades identificadas

| Serviço / Aplicação | Vulnerabilidade | Resultado |
|---|---|---|
| FTP | Credencial padrão/fraca | Confirmada |
| DVWA | SQL Injection | Confirmada |
| DVWA | XSS Reflected | Confirmada |
| Samba | Leitura anônima | Confirmada |
| Samba | Escrita anônima | Confirmada |

## 🛡️ Recomendações de segurança

- Substituir credenciais padrão por senhas fortes e exclusivas.
- Desabilitar serviços desnecessários.
- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Utilizar consultas SQL parametrizadas.
- Aplicar codificação contextual de saída para prevenir XSS.
- Restringir permissões de compartilhamentos SMB.
- Desabilitar acesso anônimo quando não for necessário.
- Manter sistemas e serviços atualizados.
- Monitorar logs de autenticação e acesso.

## 📁 Estrutura do projeto

```text
auditoria-seguranca/
├── evidencias/
│   ├── 01-reconhecimento/
│   ├── 02-ftp/
│   ├── 03-dvwa/
│   └── 04-smb/
├── relatorios/
├── scripts/
├── wordlists/
├── .gitignore
└── README.md
```

## 📌 Considerações finais

O laboratório permitiu exercitar técnicas de reconhecimento, auditoria de autenticação, identificação de vulnerabilidades Web e análise de permissões em compartilhamentos de rede.

Os resultados demonstram a importância de configurações seguras, controle de acesso, atualização de serviços e desenvolvimento de aplicações com práticas de segurança.

## ⚖️ Aviso legal

Este projeto foi desenvolvido exclusivamente para fins educacionais, em ambiente de laboratório controlado, utilizando uma máquina virtual intencionalmente vulnerável.

Os testes devem ser realizados somente em sistemas próprios ou mediante autorização expressa dos responsáveis.

---

**Projeto educacional de Segurança da Informação e Auditoria de Redes.**
