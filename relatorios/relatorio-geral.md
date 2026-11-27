# Relatório Técnico de Auditoria de Segurança

**Projeto:** Auditoria de Segurança — Laboratório Prático  
**Responsável:** Ronilson Lima Souza  
**Data dos testes:** 27 de novembro de 2026  
**Sistema de auditoria:** Kali Linux  
**Sistema-alvo:** Metasploitable 2  
**Virtualização:** Oracle VirtualBox  
**Endereço IP do alvo:** `192.168.3.65`

---

## 1. Introdução

Este relatório apresenta os resultados de uma auditoria prática de segurança realizada em um ambiente de laboratório controlado, utilizando Kali Linux como plataforma de testes e Metasploitable 2 como sistema-alvo.

O trabalho teve como finalidade identificar configurações inseguras, avaliar serviços de rede, verificar mecanismos de autenticação e investigar vulnerabilidades em aplicações Web.

Os testes foram realizados com ferramentas utilizadas em atividades de análise e auditoria de segurança da informação.

## 2. Objetivos

- Identificar portas abertas e serviços disponíveis.
- Avaliar a segurança da autenticação FTP.
- Investigar vulnerabilidades de aplicações Web.
- Verificar permissões de compartilhamentos SMB.
- Registrar evidências dos testes.
- Propor medidas de correção para os problemas identificados.

## 3. Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema de auditoria | Kali Linux |
| Sistema-alvo | Metasploitable 2 |
| Virtualizador | VirtualBox |
| IP do alvo | 192.168.3.65 |
| FTP | Porta 21 |
| HTTP | Porta 80 |
| SMB | Portas 139 e 445 |
| Aplicação Web | DVWA |

## 4. Metodologia e resultados

### 4.1 Reconhecimento de rede

**Ferramenta:** Nmap

Comando utilizado:

```bash
nmap -sV 192.168.3.65
```

O reconhecimento identificou diversos serviços disponíveis no sistema-alvo, incluindo FTP, SSH, HTTP, Samba, MySQL, PostgreSQL e outros.

Entre os serviços identificados, destacam-se:

- FTP — porta 21.
- HTTP — porta 80.
- Samba — portas 139 e 445.
- MySQL — porta 3306.
- PostgreSQL — porta 5432.

**Resultado:** identificação de múltiplos serviços expostos no sistema de laboratório.

Evidência: `evidencias/01-reconhecimento/nmap-servicos.txt`.

### 4.2 Auditoria de autenticação FTP

**Ferramenta:** Medusa.

Foi realizada uma verificação controlada da autenticação FTP utilizando uma pequena lista de senhas de laboratório.

Credencial identificada:

- Usuário: `msfadmin`
- Senha: `msfadmin`

A credencial foi encontrada durante a quarta tentativa realizada pela ferramenta.

**Resultado:** utilização de credencial padrão, permitindo autenticação no serviço FTP.

**Risco:** possibilidade de acesso não autorizado caso o serviço esteja acessível a usuários não confiáveis.

Evidência: `evidencias/02-ftp/medusa-ftp.txt`.

### 4.3 Auditoria Web — SQL Injection

**Aplicação:** DVWA.  
**Nível de segurança:** Low.

Entrada utilizada:

```sql
1' OR '1'='1
```

O resultado apresentou vários registros, demonstrando que a entrada fornecida alterou a lógica da consulta SQL.

**Resultado:** vulnerabilidade SQL Injection confirmada no ambiente de treinamento.

**Risco:** em uma aplicação real, falhas semelhantes podem permitir consultas não autorizadas e exposição ou alteração de dados, dependendo das permissões e da implementação.

Evidência: `evidencias/03-dvwa/sqli-low.png`.

### 4.4 Auditoria Web — XSS Reflected

**Aplicação:** DVWA.  
**Nível de segurança:** Low.

Entrada utilizada:

```html
<script>alert('Teste XSS')</script>
```

O navegador apresentou uma janela de alerta após a submissão do formulário.

**Resultado:** execução de JavaScript confirmada no contexto da aplicação de treinamento.

**Risco:** em aplicações reais, vulnerabilidades semelhantes podem permitir execução de scripts no navegador de usuários que acessam conteúdo manipulado.

Evidência: `evidencias/03-dvwa/xss-reflected.png`.

### 4.5 Auditoria SMB — Samba

**Ferramentas:** Nmap e smbclient.

Foi identificada a disponibilidade dos serviços SMB nas portas 139 e 445.

A enumeração anônima apresentou os seguintes compartilhamentos:

- `print$`
- `tmp`
- `opt`
- `IPC$`
- `ADMIN$`

**Teste de leitura:**

O compartilhamento `tmp` permitiu listar arquivos sem autenticação.

**Teste de acesso ao compartilhamento opt:**

O servidor retornou:

```text
NT_STATUS_ACCESS_DENIED
```

**Teste de escrita:**

Foi possível enviar o arquivo de teste `auditoria-teste.txt` ao compartilhamento `tmp` sem autenticação.

O comando de exclusão do arquivo de teste foi executado posteriormente sem apresentar erro.

**Resultado:** leitura e escrita anônimas confirmadas no compartilhamento `tmp`.

Evidência: `evidencias/04-smb/resultado-smb.txt`.

## 5. Classificação preliminar de riscos

A classificação abaixo é qualitativa e considera o comportamento observado, o impacto potencial e a necessidade de autenticação. Não representa uma pontuação CVSS.

| Vulnerabilidade | Severidade preliminar | Justificativa |
|---|---|---|
| Credencial padrão no FTP | Alta | Autenticação válida com credencial padrão |
| SQL Injection | Alta | Manipulação da consulta e retorno de múltiplos registros |
| XSS Reflected | Média | Execução de JavaScript demonstrada |
| Leitura anônima SMB | Média | Exposição de conteúdo do compartilhamento |
| Escrita anônima SMB | Alta | Possibilidade de criação de arquivos sem autenticação |

A severidade definitiva em um ambiente real dependeria da exposição do serviço, dos dados envolvidos, dos privilégios disponíveis e das possibilidades de exploração.

## 6. Recomendações de remediação

### 6.1 FTP

- Remover credenciais padrão.
- Utilizar senhas fortes e exclusivas.
- Restringir o acesso ao serviço por endereço de rede.
- Desabilitar FTP quando não for necessário.
- Preferir SFTP ou FTPS.
- Monitorar tentativas de autenticação.

### 6.2 SQL Injection

- Utilizar consultas parametrizadas.
- Evitar concatenar entradas do usuário diretamente em consultas SQL.
- Validar os dados recebidos.
- Utilizar contas de banco de dados com privilégios mínimos.
- Tratar erros sem expor informações internas.

### 6.3 XSS Reflected

- Aplicar codificação contextual de saída.
- Evitar inserir conteúdo não confiável diretamente no HTML.
- Validar e tratar entradas recebidas.
- Configurar Content Security Policy (CSP) como camada adicional de proteção.
- Utilizar mecanismos seguros de renderização.

### 6.4 SMB

- Desabilitar acesso anônimo quando não for necessário.
- Restringir permissões de leitura e escrita.
- Exigir autenticação nos compartilhamentos.
- Limitar o acesso por usuários e grupos.
- Evitar compartilhamentos temporários expostos.
- Atualizar o Samba para uma versão suportada.

## 7. Limitações

Os testes foram realizados em uma máquina intencionalmente vulnerável, utilizando configurações de treinamento.

A aplicação DVWA estava configurada no nível Low. Portanto, os resultados não representam necessariamente o comportamento de aplicações Web em produção.

Não foram realizados testes de correção e reteste das vulnerabilidades. As medidas apresentadas são recomendações técnicas.

## 8. Conclusão

A auditoria permitiu identificar problemas relacionados à autenticação, tratamento de entradas Web e controle de acesso a compartilhamentos de rede.

A atividade proporcionou experiência prática com ferramentas de reconhecimento, auditoria de autenticação e análise de vulnerabilidades.

Os resultados reforçam a importância da configuração segura de serviços, do controle de acesso, do desenvolvimento seguro de aplicações e da manutenção dos sistemas.

---

## 9. Aviso legal

Este trabalho foi realizado exclusivamente para fins educacionais, em ambiente de laboratório controlado, utilizando sistemas próprios e intencionalmente vulneráveis.

Nenhum teste deve ser realizado em sistemas de terceiros sem autorização expressa dos responsáveis.
