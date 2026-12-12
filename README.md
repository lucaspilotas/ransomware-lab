# Lab de Ransomware e Keylogger - Criação de script em python que criptografa e descriptografa arquivos, além da criação e utilização de keylogger

Laboratório prático de segurança ofensiva, montado em VirtualBox, simulando a execução de um script ransomware em python que criptografa, descriptografa e envia uma mensagem de cobrança. Demonstração também do uso de keylogger, programando a captura de teclas em arquivo .txt, e também tornando a execução do script mais furtiva.

## Objetivo

Implementar, documentar e compartilhar um projeto prático utilizando Kali
Linux e scripts python, para simular cenários de ataque de ransomware e captura de teclas (key logger).

## Ambiente de testes

| VM         | Usuário
| Kali Linux | lxavier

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

### Execucação do código de descriptografia

![Execucação do código de descriptografia](decrypt_code.png)

### Saída do terminal mostrando a execução do script

![Saída do terminal mostrando a execução do script](decrypter_executed.png)

### Resultado

- Ambos arquivos criptografados foram restaurados com êxito.
- Tempo aproximado de execução: Instantâneo.

### Mitigação recomendada

- Remoção de privilégios de administrador local, usuários comuns não devem usar tais contas para tarefas diárias.
- Restringir o acesso à área de trabalho remota (Remote Desktop Protocol): Não permitir que as portas RDP estejam expostas à Internet. Exigir uso de VPN com MFA (autenticação multi fatores).
- Segmentação de rede: Dividir a rede em subnets para evitar que o malware possa acessar áreas críticas.
- Desativar macros (Excel ou Word): Bloquear execução de macros em documentos do Word e Excel, pois esta é uma das principais portas de entrada via e-mails de phishing.
- Restringir ferramentas de script: Limitar uso do PowerShell, Prompt de Comando (CMD), entre outros.

## Cenário 3 — Implementação e funcionamento de keylogger

### Implementação do código python (keylogger)

![Código keylogger python](keylogger_code.png)


### Testes feitos após execução do script keylogger, mostrando o arquivo de texto para teste, e os logs do keylogger armazenados em log.txt

![texto_de_exemplo](example_test.png)
![logs_do_keylogger](keylogger_logs.png)

### Renomeando o script para .pyw, para que o mesmo seja executado sem a abertura de CLI, tornando-o mais furtivo

![renomeando script](script_rename_pyw.png)

### Mitigação recomendada

- Manter soluções de segurança atualizadas para detectar comportamentos suspeitos.
- Novamente, utilizar do princípio do menor privilégio, assim dificultando a instalação de malwares.
- Atenção para táticas envolvendo engenharia social, como o phishing. Evitar abrir anexos desconhecidos, abrir emails de domínios não reconhecidos.
- Numa perspectiva mais voltada para redes de computadores, configurar os firewalls para bloquear saída de tráfego não autorizado, assim impedindo que o keylogger envie os dados para o atacante.

## Conclusão

Este laboratório permitiu exercitar, de forma controlada e isolada, os
principais vetores de ataque de ransomware e keylogger, mostrando como simples scripts executados pode comprometer
a integridade de dados e também a segurança de informações digitadas. O exercício contribuiu para a consolidação de
conhecimentos práticos em ataques cibernéticos, e o que podemos fazer para evitar tais ataques.

## Licença e uso responsável

Este material é fornecido apenas para fins educacionais em ambiente de
laboratório controlado. O autor não se responsabiliza pelo uso indevido
das técnicas aqui descritas.
