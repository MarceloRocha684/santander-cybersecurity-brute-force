
# 🔐 Simulação de Ataques de Força Bruta com Kali Linux, Medusa e Hydra

## 📖 Sobre o projeto
Este projeto foi desenvolvido durante o Bootcamp Santander de Cibersegurança, realizado pela plataforma DIO.
A proposta consiste em simular ataques de força bruta em um ambiente controlado, compreender vulnerabilidades relacionadas à autenticação e estudar medidas de prevenção contra esses ataques.

## 🎯 Objetivos

 Compreender o funcionamento de ataques de força bruta.
 Realizar testes de segurança em ambientes vulneráveis.
 Identificar serviços e vulnerabilidades.
 Compreender ataques em serviços FTP e aplicações web..
 Apresentar medidas de prevenção e mitigação.
 Desenvolver habilidades de documentação técnica.

## 🛠️ Ferramentas utilizadas

  Kali Linux
 Metasploitable 2
 Oracle VirtualBox
 Nmap
 Medusa
 Hydra
 DVWA (Damn Vulnerable Web Application)

## 💻 Ambiente de laboratório
O ambiente foi configurado utilizando duas máquinas virtuais no VirtualBox, conectadas através de uma rede Host-only.

| Máquina virtual | Endereço IP | Função |
|---|---|---|
| Kali Linux | 192.168.56.102 | Máquina de testes |
| Metasploitable 2 | 192.168.56.101 | Máquina vulnerável |

## ⚠️ Aviso ético
Todos os testes foram realizados exclusivamente em um ambiente de laboratório autorizado, isolado e destinado ao aprendizado de cibersegurança.

## 🌐 Configuração e validação da rede

As máquinas virtuais foram configuradas no VirtualBox utilizando uma rede Host-only, permitindo a comunicação entre o Kali Linux e o Metasploitable 2 em um ambiente controlado.

### Validação da conectividade
Para verificar a comunicação entre as máquinas, foram utilizados os seguintes comandos:

- `ip a` — Identificação dos endereços IP.
- `ip link show` — Verificação das interfaces de rede.
- `ping -c 4 192.168.56.101` — Teste de comunicação com o Metasploitable 2.

### Dificuldades encontradas
Durante a configuração do laboratório, foram identificados alguns problemas:

- Erro no caminho dos arquivos da máquina virtual.
- Ausência de endereço IPv4 no Kali Linux.
- Conflito de endereços IP entre as máquinas.
- Falhas de conexão com o serviço FTP.

Após o diagnóstico e a correção das configurações de rede, foi possível estabelecer a comunicação entre as máquinas virtuais.
Essa etapa contribuiu para o desenvolvimento de conhecimentos práticos sobre endereçamento IP, interfaces de rede e resolução de problemas de conectividade.

### 🔎 Reconhecimento de rede com Nmap

<img width="800" alt="Reconhecimento Nmap" src="https://github.com/user-attachments/assets/8bf87069-472b-4e33-a611-cf17e5bb45c5" />

## 📝 Preparação das wordlists

<img width="800" alt="Wordlists FTP" src="https://github.com/user-attachments/assets/361af0a4-ab0d-4fa4-b6f9-0ec0879675b1" />

## 🔓 Teste de força bruta - FTP

<img width="800" alt="Teste Medusa FTP" src="https://github.com/user-attachments/assets/0fe360ec-4408-4acc-9912-487ea46044e7" />


<img width="800" alt="Acesso FTP" src="https://github.com/user-attachments/assets/eaef065f-2a65-4175-aa91-369d452c5050" />

## 🌐 Teste de força bruta - DVWA

<img width="800" alt="Analise requisicao DVWA" src="https://github.com/user-attachments/assets/c03a6d23-e45e-4b42-8493-27487c2b9190" />


<img width="800" alt="Erro login DVWA" src="https://github.com/user-attachments/assets/5f149dc7-99d7-4bc2-8978-a28c29a18979" />


<img width="800" alt="Automatizacao Hydra DVWA" src="https://github.com/user-attachments/assets/db4f8345-beed-4576-b830-b7c9d632c917" />


<img width="800" alt="Configuracao Low DVWA" src="https://github.com/user-attachments/assets/0c79cb98-0b62-46d5-97c3-ae4952a30332" />


<img width="800" alt="Validacao login DVWA" src="https://github.com/user-attachments/assets/c5719315-1c3e-47e7-b82b-06bd1b8cd100" />


## 🛡️ Medidas de prevenção

Utilização de senhas fortes.
 Autenticação multifator (MFA).
 Limitação de tentativas de login.
 Monitoramento de atividades suspeitas.
 Substituição do FTP por SFTP.

## 🎓 Conclusão

Este projeto proporcionou experiência prática em testes de segurança, identificação de vulnerabilidades de autenticação e compreensão de medidas de prevenção contra ataques de força bruta.

