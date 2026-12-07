

# 🔐 Simulação de Ataques de Força Bruta com Kali Linux, Medusa e Hydra

## 📖 Sobre o projeto

Este projeto foi desenvolvido durante o Bootcamp Santander de Cibersegurança, realizado pela plataforma DIO.

A proposta consiste em simular ataques de força bruta em um ambiente controlado, compreender vulnerabilidades relacionadas à autenticação e estudar medidas de prevenção contra esses ataques.

## 🎯 Objetivos

 Compreender o funcionamento de ataques de força bruta.
 Realizar testes de segurança em ambientes vulneráveis.
 Identificar serviços e vulnerabilidades.
 Compreender ataques em serviços FTP, SMB e aplicações web.
 Apresentar medidas de prevenção e mitigação.
 Desenvolver habilidades de documentação técnica.

## 🛠️ Ferramentas utilizadas

 Kali Linux
 Metasploitable 2
 Oracle VirtualBox
 Nmap
 Medusa
 Enum4linux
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
