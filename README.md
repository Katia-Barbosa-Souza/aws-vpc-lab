#  AWS VPC Lab - Arquitetura Segura com Sub-redes Pública/Privada, NAT Gateway e Bastion Host

Laboratório executado na formação na Escola da Nuvem - Configuração de VPC com sub-redes pública e privada, Internet Gateway, NAT Gateway e Bastion Host

---

##  O que foi construído

Uma arquitetura de rede completa na AWS, do zero, como faria uma empresa real que precisa isolar seus sistemas internos da internet, mas ainda permitir acesso controlado e saída segura.

```
Internet
   │
   ▼
[Internet Gateway]
   │
   ▼
┌──────────────────────────── Lab VPC: 10.0.0.0/16 ────────────────────────────┐
│                                                                                │
│   ┌──────────────── Sub-rede Pública: 10.0.0.0/24 ────────────────┐           │
│   │   [Bastion Host]          [NAT Gateway]                        │           │
│   └────────────────────────────────────────────────────────────────┘           │
│                                                                                │
│   ┌──────────────── Sub-rede Privada: 10.0.2.0/23 ────────────────┐           │
│   │   [Private Instance] ←──── acesso via Bastion                 │           │
│   │                      ────► saída internet via NAT              │           │
│   └────────────────────────────────────────────────────────────────┘           │
└────────────────────────────────────────────────────────────────────────────────┘
```

---

##  Objetivos

- Criar uma VPC com sub-rede pública e privada
- Configurar Internet Gateway e NAT Gateway
- Montar tabelas de rota para tráfego local e externo
- Subir um Bastion Host para acesso controlado
- Conectar a uma instância privada via Bastion e provar acesso à internet pelo NAT

---

##  Arquitetura Final

![Arquitetura do Lab](images/arquitetura-lab.png)

---

##  Execução passo a passo

---

### Tarefa 1 - Criar a VPC

A VPC é o "terreno" da empresa na AWS. Tudo que você criar vive dentro dela, isolado do mundo externo até você decidir o contrário.

- **Nome:** Lab VPC  
- **CIDR:** `10.0.0.0/16` → 65.536 IPs disponíveis  
- **DNS habilitado:** sim, instâncias recebem hostname automático

![VPC criada](images/01-vpc-criada.png)

---

### Tarefa 2 - Criar as Sub-redes

Dividindo o terreno em áreas com funções diferentes:

| Sub-rede | CIDR | Função |
|---|---|---|
| Public Subnet | `10.0.0.0/24` | Recursos expostos (Bastion, NAT) |
| Private Subnet | `10.0.2.0/23` | Sistemas internos protegidos |

> A sub-rede privada é deliberadamente maior - a maioria dos recursos de uma empresa não deve ser exposta diretamente à internet.

![Sub-rede pública](images/02-subnet-publica.png)

![Sub-rede privada](images/03-subnet-privada.png)

---

### Tarefa 3 - Criar o Internet Gateway

O Internet Gateway é a porta da empresa para a internet. Sem ele, a VPC é completamente isolada.

- **Nome:** Lab IGW  
- **Associado à:** Lab VPC  
- **Estado:** Attached ✅

![Internet Gateway](images/04-internet-gateway.png)

---

### Tarefa 4 - Configurar Tabelas de Rota

As tabelas de rota funcionam como um GPS da rede, definem "pra onde vai esse tráfego?".

**Tabela Privada** - tráfego apenas interno:
```
10.0.0.0/16  →  local
```

**Tabela Pública** - com rota para a internet:
```
10.0.0.0/16  →  local
0.0.0.0/0    →  Internet Gateway (Lab IGW)
```

![Tabela de rotas privada](images/05-route-table-privada.png)

![Tabela de rotas pública](images/06-route-table-publica.png)

---

### Tarefa 5 - Bastion Host

O Bastion Host é o "segurança da portaria". Você entra nele primeiro, e só a partir dele acessa os servidores internos.

- **Nome:** Bastion Server  
- **Sub-rede:** Public Subnet  
- **IP público:** habilitado  
- **Security Group:** Bastion Security Group - porta 22 (SSH) aberta  

![EC2 Bastion](images/08-ec2-bastion.png)

![Security Group Bastion](images/09-security-group-bastion.png)

> 🔐 Em um cenário real, o acesso SSH não ficaria aberto para `0.0.0.0/0`.  
> O ideal é restringir o Security Group ao seu próprio IP (My IP), reduzindo a superfície de ataque.

---

### Tarefa 6 - NAT Gateway

O NAT Gateway permite que a sub-rede privada **acesse** a internet sem ser **acessível** por ela.

> Analogia perfeita: o funcionário pode sair da empresa para resolver coisas, mas ninguém de fora entra diretamente.

- **Sub-rede:** Public Subnet (obrigatório, precisa de IP público)  
- **IP Elástico:** alocado  
- **Rota adicionada na tabela privada:**

```
0.0.0.0/0  →  NAT Gateway
```

![Rota NAT na tabela privada](images/11-rota-nat.png)

---

## Desafio - Testando a Sub-rede Privada

### Fluxo de acesso:
```
Você → EC2 Instance Connect → Bastion Host → SSH → Private Instance
```

### Conexão via Bastion:
```bash
ssh 10.0.3.249
# senha: lab-password
```

![SSH Bastion para instância privada](images/13-ssh-bastion-para-privada.png)

---
### Teste de conectividade via NAT:
```bash
ping -c 100 google.com
```
> Foi utilizado um número maior de pacotes para validar a estabilidade da comunicação.


**Resultado:** 100 packets transmitted, 100 received, **0% packet loss** ✅

![Ping Google com sucesso](images/14-ping-google-sucesso.png)

> A instância privada, sem IP público, isolada da internet, conseguiu se comunicar com o mundo externo através do NAT Gateway. Isso confirma que toda a arquitetura está funcionando corretamente.

---

## Mapa de Componentes

| Componente | Nome | Função |
|---|---|---|
| VPC | Lab VPC | Rede isolada `10.0.0.0/16` |
| Sub-rede pública | Public Subnet | `10.0.0.0/24` -  exposta |
| Sub-rede privada | Private Subnet | `10.0.2.0/23` - protegida |
| Gateway de internet | Lab IGW | Entrada/saída pública |
| Gateway NAT | Lab NAT Gateway | Saída segura da rede privada |
| Servidor Bastion | Bastion Server | Acesso controlado via SSH |
| Tabela pública | Public Route Table | Rota para IGW |
| Tabela privada | Private Route Table | Rota para NAT |

---

## Aprendizados-chave

**1. Sub-rede pública ≠ exposta por padrão**  
Uma sub-rede só vira pública quando tem uma tabela de rota apontando para o Internet Gateway. Só o nome não basta.

**2. NAT Gateway fica na sub-rede pública**  
Parece contraditório, mas faz sentido: ele precisa de um IP elástico público para intermediar o tráfego.

**3. Bastion Host é controle, não conveniência**  
Expor SSH direto em instâncias privadas seria um risco. O Bastion centraliza e audita o acesso.

**4. CIDR importa desde o começo**  
`10.0.2.0/23` para privada vs `10.0.0.0/24` para pública — a sub-rede privada é 2x maior porque é onde ficam os sistemas críticos da empresa.

---

## Resumo Técnico

- Arquitetura com isolamento de rede usando VPC
- Separação entre camadas pública e privada
- Controle de entrada via Internet Gateway
- Controle de saída da rede privada via NAT Gateway
- Acesso seguro utilizando Bastion Host (jump server)
- Configuração de tabelas de rota para direcionamento de tráfego

---

## Cenário de uso real

Essa arquitetura é comum em empresas que precisam:

- Proteger aplicações críticas (ex: APIs, bancos de dados)
- Evitar exposição direta à internet
- Controlar acessos administrativos via bastion
- Garantir saída segura para atualizações e integrações externas

Exemplo: fintechs, e-commerces, sistemas internos corporativos.

---

## Stack

![AWS](https://img.shields.io/badge/AWS-VPC-orange?style=flat&logo=amazon-aws)
![EC2](https://img.shields.io/badge/AWS-EC2-orange?style=flat&logo=amazon-aws)
![Linux](https://img.shields.io/badge/Amazon_Linux-2023-green?style=flat&logo=linux)

---
## 👩‍💻 Autora

**Katia Barbosa de Souza**  
*Estudante de Cloud Computing & Análise de Dados*

Explorando a AWS e o potencial dos dados para construir soluções práticas, eficientes e orientadas a resultados.

| [LinkedIn](https://www.linkedin.com/in/katiabarbosasouza/) | [Email](mailto:katiabarbosads@gmail.com) |

💡 *"A tecnologia transforma dados em decisões e oportunidades em resultados."* ☁️

*Lab executado na plataforma AWS Academy, ambiente de laboratório controlado.*