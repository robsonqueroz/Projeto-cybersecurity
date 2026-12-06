# Projeto-Cybersecurity

Desafio de invasão utilizando Virtual Box, Metasploited 2, Kali Linux e suas ferramentas.  

## Atividade

Criação de VMS no Virtual Box.    
Simulação de ataques.   
Documentação.    

## Objetivos
Criação e uso de vms de forma controlada.   
Entendimento de como funcionam ataques de força bruta.  
Documentação do processo.  
Proposiçao de medidas de mitigação.  
Utilizar o GitHub.  

## Entrega  

1 - Vms criadas conforme orientações porém a VM do Metasploited 2, precisou de ajuste adcionais   
e foi preciso incluir o parametro (noapic) na linha de kernel no momento do boot.  
## Criação e configuração de vms 
  

  
<img width="1763" height="804" alt="vms" src="https://github.com/user-attachments/assets/fa5be972-8117-4134-9e42-783218fe28b5" />  

  ## Reconhecimento e Enumeração  

 2 - Como já possuia as informações de ip e dos serviços a serem explorados o teste foi direcionado as portas   
  de referência.  

  <img width="595" height="365" alt="varredura de portas" src="https://github.com/user-attachments/assets/e31e4e1f-3637-45e2-8d2b-8bd2ab743e46" />

## Exploração dos serviços

3 - Com os dados obtidos foram criadas listas básicas de possíveis usuários e senhas para as tentativas  
de acesso por força bruta.

<img width="663" height="600" alt="listas" src="https://github.com/user-attachments/assets/694a1a16-725e-48ef-a333-4a94f7cfd4be" />

4 - Na sequencia houve a utilização da ferramenta Medusa com as listas criadas.  
Primeiro teste de acesso ao FTP.  
Foi encontrado um resultado positivo. 

<img width="1318" height="521" alt="saida medusa" src="https://github.com/user-attachments/assets/dfdde231-32d5-4472-8d82-b8a76c16e4f5" /> 

Evidência de Acesso:

<img width="708" height="522" alt="acesso ftp" src="https://github.com/user-attachments/assets/af91c861-1863-45aa-82bb-238e85f203dd" />


5 - Próximo teste realizado com o endereço web dvwalogin.php.  
Testei com o Medusa porém todos os resultados deram mensagem de sucesso:  

<img width="1279" height="785" alt="medusa list" src="https://github.com/user-attachments/assets/2ea0c372-5e17-45cc-ac46-8be04bd28c5f" />

6 - Para encontrar o usuário e senha testei outra ferramenta explorada no curso a Hydra.  
Desta vez ficou claro qual o usuário e senha a serem utilizados no teste:

<img width="1112" height="238" alt="dvwa" src="https://github.com/user-attachments/assets/a207ebdf-bbb2-4adc-b8a9-08b95a443c4f" />

Evidência de Acesso:

<img width="1920" height="857" alt="image" src="https://github.com/user-attachments/assets/45601c6b-ea24-4a94-9b8d-69783dd3b054" />


7 - Para finalizar os teste foi realizado a verificação no serviço smb.  

<img width="1301" height="701" alt="smb" src="https://github.com/user-attachments/assets/2dff56ec-3c00-4d89-b3f0-a163e3d30929" />

Evidência de Acesso:  

<img width="855" height="390" alt="smb2" src="https://github.com/user-attachments/assets/aaa4475d-60a5-42b5-9fcf-b1084a5019e1" />


## Medidas de Mitigação

1 - Uso de criptografia e protocolos seguros:   

Migrar para SFTP (SSH File Transfer Protocol): Utiliza uma única conexão criptografada via SSH (porta 22),
facilitando a configuração de firewall e protegendo credenciais e dados.  
Desativar o acesso anônimo: Bloqueie o login de usuários anonymous ou ftp para impedir que qualquer pessoa   
acesse ou envie arquivos sem autenticação.  

2 -  Segurança da aplicação e acessos e proteção de infraestrutura e tráfego:  

Rate limiting e gestão de bots: limitar a taxa de requisições por IP ou usuário e bloquear bots maliciosos que  
tentam sobrecarregar rotas ou forçar senhas.  
Autenticação forte e privilégio mínimo: exigir senhas fortes, autenticação multifator (MFA) e dar a usuários
e sistemas apenas as permissões estritamente necessárias.  
  
3 - Configurações do protocolo e segurança de rede e firewal.    

Desative o SMBv1, ative a criptografia SMB: No SMBv3, habilite a criptografia de ponta a ponta para proteger os dados  
em trânsito contra interceptação na rede local. Segmente a rede: Isole servidores críticos e estações de trabalho  
usando VLANs. Restrinja o tráfego SMB interno

## Conclusão:  

Apesar de parecer simples ou básico: A atividade é fonte de muito aprendizado e é também uma experiência prática   
válida de participação.  






  


