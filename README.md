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

4 - Na sequencia houve a utilização da ferramenta Medusa com a listas criadas.  
Para iniciar os testes começamos pelo acesso FTP.  
Foi encontrado um resultado positivo: user msfadim e senha msfadim    

<img width="1318" height="521" alt="saida medusa" src="https://github.com/user-attachments/assets/dfdde231-32d5-4472-8d82-b8a76c16e4f5" />




  


