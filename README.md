# 🌐 Projeto de Redes de Computadores

Projeto de infraestrutura de redes desenvolvido no **Cisco Packet Tracer**, com foco em:

- Sub-redes
- Roteamento
- DHCP
- DNS
- HTTP
- ACL
- Segurança de rede
- Comunicação entre LANs

O projeto simula uma estrutura corporativa com múltiplas redes locais interligadas por roteadores.

---

## 📌 Sobre o Projeto

O objetivo do projeto foi aplicar conceitos fundamentais de redes de computadores através da criação de uma topologia completa contendo:

- 3 roteadores
- múltiplas LANs
- servidores
- controle de acesso
- rede sem fio
- configuração de serviços de rede

---

## 🎯 Objetivos do Projeto

- Configurar redes locais (LANs)
- Implementar sub-redes
- Configurar roteadores
- Utilizar DHCP para distribuição automática de IPs
- Configurar servidores HTTP e DNS
- Aplicar ACLs para segurança
- Simular comunicação entre redes

---

## 🛠️ Tecnologias Utilizadas

- Cisco Packet Tracer
- Redes TCP/IP
- DHCP
- DNS
- HTTP
- ACL (Access Control List)
- Subnetting
- Roteamento

---

## 📂 Estrutura do Projeto

```txt
projeto/
│
├── Projeto de redes.pkt
├── Projeto de Redes.pdf
│
└── README.md
```

---

## 🌐 Topologia da Rede

O projeto foi estruturado utilizando:

- Router 0
- Router 1
- Router 2
- PCs
- Laptops
- Servidores
- Access Point

As redes foram divididas em diferentes LANs para simular ambientes corporativos distintos.

---

## 🧩 Estrutura das Redes

### 🖧 LAN 1
Rede:

```txt
120.20.30.0/25
```

Dispositivos:
- PC0
- PC1

Gateway:
```txt
120.20.30.1
```

---

### 🖧 LAN 2
Redes:

```txt
192.168.0.0/18
192.168.64.0/18
```

Dispositivos:
- PC4
- PC5
- PC6
- PC7

Gateways:
```txt
192.168.0.1
192.168.64.1
```

---

### 🖧 LAN 3 (DHCP)
Rede:

```txt
10.0.0.0/18
```

Dispositivos:
- PCs
- Laptops
- Servidor

Atribuição de IP:
```txt
DHCP
```

Gateway:
```txt
10.0.0.1
```

---

## 🛜 Rede Wireless

O projeto também possui:

- Access Point
- Segurança WPA2-PSK

Senha configurada:

```txt
12345678
```

---

## 🌍 Serviços Configurados

### 🌐 Servidor HTTP

Servidor configurado para hospedagem da página:

```txt
index.html
```

IP do servidor:

```txt
120.20.30.133
```

---

### 📡 Servidor DNS

Servidor DNS configurado para resolução do domínio da página HTTP.

IP:

```txt
120.20.30.132
```

---

## 🔒 Segurança de Rede

Foram aplicadas ACLs para limitar comunicação entre redes específicas.

### ACL no Router2

Bloqueio:
- acesso da LAN3 para LAN2

Exemplo:

```txt
deny ip 10.0.0.0 0.0.63.255 192.168.0.0 0.0.255.255
```

---

### ACL no Router1

Bloqueio:
- acesso da LAN2 para LAN3

---

## 🧠 Conceitos Trabalhados

Durante o desenvolvimento foram aplicados conceitos como:

- Endereçamento IP
- Máscara de sub-rede
- Gateway
- DHCP
- DNS
- HTTP
- ACL
- Roteamento
- Comunicação entre redes
- Segurança de rede
- Redes sem fio
- Cisco Packet Tracer

---

## 📚 Aprendizados

Esse projeto permitiu praticar:

- Configuração de roteadores
- Planejamento de sub-redes
- Comunicação entre LANs
- Configuração de serviços de rede
- Controle de acesso
- Segmentação de rede
- Troubleshooting básico

---

## ▶️ Como Executar

### 1. Abra o arquivo no Cisco Packet Tracer

```txt
Projeto de redes.pkt
```

### 2. Inicie a simulação

Teste:
- ping entre dispositivos
- acesso HTTP
- resolução DNS
- funcionamento do DHCP
- regras de ACL

---

## 🚀 Melhorias Futuras

- Implementação de VLANs
- OSPF
- NAT
- Firewall avançado
- Monitoramento de tráfego
- VPN
- IPv6
- Alta disponibilidade
- Servidor FTP

---

## 👨‍💻 Integrantes

- Sabrina Mayume Silva Uezu
- Kamila Dantas Luongo
- Luciano Ventura Monegatto

---

## 📌 Documentação

O projeto possui documentação detalhada contendo:

- tabelas de IP
- máscaras
- gateways
- intervalos de sub-redes
- configurações de ACL
- configuração dos serviços

Disponível no arquivo:

```txt
Projeto de Redes.pdf
```