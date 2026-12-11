# Lab de Ransomware - Criação de script em python que criptografa e descriptografa arquivos

Laboratório prático de segurança ofensiva, montado em VirtualBox, simulando a execução de um script ransomware em python que criptografa, descriptografa e envia uma mensagem de cobrança.

## Objetivo

Implementar, documentar e compartilhar um projeto prático utilizando Kali
Linux e script python, para simular cenários de ataque de ramsonware.

## Ambiente de testes

| VM | Função |
|---|---|---|
| Kali Linux (usuário `lxavier`) | Máquina atacante

## Cenário 1 — Executando o script e criptografando os dados

### Arquivos

![Criação dos arquivos.txt](creation_test_files.png)

### Implementação do código python (ransomware)

![Código ransomware python](ransomware_code.png)

### Output do terminal, mostrando que o código foi executado com sucesso

![Código executado com sucesso](ransomware_executed.png)

### Resultado

- Arquivos foram criptografados com sucesso.
- Chave de recuperação também criada com sucesso.
- Mensagem de cobrança em formato .txt também criada com sucesso.
- Tempo aproximado de execução: Instantâneo.

![Arquivos criptografados](encrypted_file.png)
![Chave de recuperação](crypto_key.png)
![Mensagem de cobrança](ransom_message.png)


## Cenário 2 — Descriptografando os arquivos afetados

### 

Identificação dos campos do formulário de login (`username`, `password`,
`Login`) e do token CSRF (`user_token`) via DevTools do navegador (F12 >
Network).

![Inspeção do formulário de login do DVWA](images/04-dvwa-form.png)

### Ataque

Com Medusa (módulo `web-form`):

```bash
medusa -h 192.168.56.XXX -U wordlists/users.txt -P wordlists/passwords.txt \
  -M web-form \
  -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
  -T 4
```

Ou, quando o DVWA exige renovação do token CSRF a cada tentativa, com o
script auxiliar em Python:

```bash
python3 scripts/dvwa_bruteforce.py --host 192.168.56.XXX --user admin --wordlist wordlists/passwords.txt
```

![Execução do ataque contra o formulário do DVWA](images/05-dvwa-attack.png)

### Validação

![Login no DVWA com a credencial encontrada](images/06-dvwa-login.png)

### Resultado

- Credencial encontrada: `USUARIO:SENHA` *(preencher)*
- Nível de segurança do DVWA testado: *(Low / Medium / High)*

### Mitigação recomendada

- Remoção de privilégios de administrador local, usuários comuns não devem usar tais contas para tarefas diárias.
- Restringir o acesso à área de trabalho remota (Remote Desktop Protocol): Não permitir que as portas RDP estejam expostas à Internet. Exigir uso de VPN com MFA (autenticação multi fatores).
- Segmentação de rede: Dividir a rede em subnets para evitar que o malware possa acessar áreas críticas.
- Desativar macros (Excel ou Word): Bloquear execução de macros em documentos do Word e Excel, pois esta é uma das principais portas de entrada via e-mails de phishing.
- Restringir ferramentas de script: Limitar uso do PowerShell, Prompt de Comando (CMD), entre outros.

## Conclusão

Este laboratório permitiu exercitar, de forma controlada e isolada, os
principais vetores de ataque de força bruta (FTP, formulário web e SMB),
reforçando tanto a perspectiva ofensiva (reconhecimento com Nmap e uso do
Medusa) quanto a defensiva (políticas de bloqueio, MFA, monitoramento e
hardening de serviços). O exercício contribuiu para consolidar
conhecimentos práticos em segurança de redes, complementando a atuação
em suporte técnico com uma base mais sólida em testes de intrusão.

## Licença e uso responsável

Este material é fornecido apenas para fins educacionais em ambiente de
laboratório controlado. O autor não se responsabiliza pelo uso indevido
das técnicas aqui descritas.
