Relatório de Auditoria — Serviço FTP

1. Objetivo

Avaliar a segurança da autenticação do serviço FTP disponibilizado no Metasploitable 2, utilizando a ferramenta Medusa.

2. Ambiente

Sistema de auditoria: Kali Linux

Sistema alvo: Metasploitable 2

Endereço IP: 192.168.3.65

Serviço: FTP

Porta: 21

Software: vsftpd 2.3.4

Ferramenta: Medusa 2.3

3. Procedimento

Inicialmente, foi realizada uma conexão manual ao servidor FTP, confirmando o funcionamento do serviço e a aceitação das credenciais de laboratório.

Em seguida, foi criada uma wordlist contendo cinco senhas de teste. O Medusa foi utilizado para verificar a autenticação da conta msfadmin.

4. Resultado

O Medusa identificou uma credencial válida na quarta tentativa:

Usuário: msfadmin

Senha: msfadmin

Resultado: autenticação bem-sucedida.

5. Análise

O teste demonstrou que a utilização de credenciais fracas e previsíveis representa um risco para a segurança do serviço FTP.

Além disso, o FTP tradicional não oferece criptografia para proteger adequadamente as credenciais durante a transmissão.

6. Recomendações

Utilizar senhas fortes e exclusivas.

Evitar contas com credenciais padrão.

Restringir tentativas consecutivas de autenticação.

Desabilitar o FTP tradicional quando não for necessário.

Preferir SFTP ou FTPS.

Monitorar registros de autenticação.

7. Conclusão

A auditoria demonstrou a possibilidade de identificar credenciais válidas por meio de tentativas automatizadas de autenticação, evidenciando a importância de políticas adequadas de senhas e controles de acesso.
