# 🔐 Auditoria de Autenticação com Kali Linux e Medusa

**Laboratório prático em serviços de rede (FTP e SMB) e aplicações web (DVWA)**

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Security-blue?logo=kalilinux)
![Medusa](https://img.shields.io/badge/Medusa-Password%20Auditing-red)
![DVWA](https://img.shields.io/badge/DVWA-Web%20Security-orange)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-green)
![Status](https://img.shields.io/badge/Status-Concluído-success)

> Laboratório prático de auditoria de autenticação, reconhecimento de serviços, enumeração e medidas de mitigação em ambiente virtual isolado, desenvolvido no âmbito do **Bootcamp Santander — Cibersegurança do Zero à Prática (DIO)**.

---

## Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Objetivos de Aprendizagem](#objetivos-de-aprendizagem)
- [Ambiente de Laboratório](#ambiente-de-laboratório)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Laboratórios Práticos](#laboratórios-práticos)
  - [01 — Auditoria de Autenticação FTP](#01--auditoria-de-autenticação-ftp)
  - [02 — Testes de Autenticação no DVWA](#02--testes-de-autenticação-no-dvwa)
  - [03 — Estudo de Autenticação SMB](#03--estudo-de-autenticação-smb)
- [Principais Aprendizados](#principais-aprendizados)
- [Considerações de Segurança](#considerações-de-segurança)
- [Referências e Materiais de Estudo](#referências-e-materiais-de-estudo)
- [Considerações Finais](#considerações-finais)

---

## Sobre o Projeto

Este repositório documenta a prática de auditoria de segurança em mecanismos de autenticação utilizando **Kali Linux**, **Medusa** e ambientes propositalmente vulneráveis. Todos os procedimentos foram executados em uma rede virtual controlada, exclusivamente para fins educacionais.

### Visão Geral dos Cenários

| # | Cenário | Foco do Estudo | Ferramentas Principais | Documentação |
| :-: | :--- | :--- | :--- | :--- |
| **01** | **FTP** | Reconhecimento de serviços e auditoria de credenciais | Nmap, Medusa | [Pasta 01 — FTP](01%20-%20GERAL%20-%20FTP/01%20-%20FTP/) |
| **02** | **DVWA** | Autenticação em formulários web e proteções contra automação | DVWA, Medusa | [TESTES NO DVWA.txt](02%20-%20GERAL%20DVWA/TESTES%20NO%20DVWA.txt) |
| **03** | **SMB** | Enumeração de usuários, compartilhamentos e estudo de Password Spraying | Enum4linux, Medusa, SMBClient | [ESTUDO DE AUTENTICAÇÃO SMB.txt](03%20-%20ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB/ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB.txt) |

---

## Objetivos de Aprendizagem

- Compreender o funcionamento de auditorias de autenticação e riscos associados a credenciais fracas ou reutilizadas.
- Utilizar o **Nmap** para reconhecimento de portas e serviços ativos.
- Conhecer a ferramenta **Medusa**, seus módulos e o uso de wordlists de usuários e senhas.
- Analisar vulnerabilidades em mecanismos de autenticação de serviços de rede (FTP e SMB) e aplicações web (DVWA).
- Aplicar técnicas de enumeração em ambientes SMB e diferenciar ataques de força bruta de *Password Spraying*.
- Identificar e propor medidas defensivas contra tentativas automatizadas de login.
- Documentar procedimentos técnicos, resultados e evidências de forma estruturada.

---

## Ambiente de Laboratório

| Categoria | Recurso | Finalidade |
| :--- | :--- | :--- |
| Sistema operacional | Kali Linux | Máquina de análise e execução das ferramentas |
| Alvo vulnerável | Metasploitable 2 | Servidor propositalmente vulnerável para testes |
| Aplicação web | DVWA | Ambiente web para estudo de autenticação |
| Virtualização | Oracle VirtualBox | Hospedagem e isolamento das máquinas virtuais |
| Reconhecimento | Nmap | Descoberta de portas e versões de serviços |
| Enumeração SMB | Enum4linux | Coleta de informações de usuários, grupos e compartilhamentos |
| Auditoria de autenticação | Medusa | Testes controlados de credenciais |
| Cliente SMB | SMBClient | Verificação de compartilhamentos disponíveis |

**Topologia de rede:**
- Duas máquinas virtuais (Kali Linux e Metasploitable 2) conectadas via rede **Host-Only** no VirtualBox.
- Comunicação restrita ao ambiente virtual isolado, sem exposição externa.

---

## Estrutura do Repositório

```mermaid
flowchart LR
    root["📁 Projeto-Kali-Medusa"]:::root

    root --> readme["📄 README.md"]:::doc
    root --> lab1["📂 01 - GERAL - FTP"]:::folder
    root --> lab2["📂 02 - GERAL DVWA"]:::folder
    root --> lab3["📂 03 - ESTUDO DE AUTENTICAÇÃO SMB"]:::folder

    lab1 --> lab1_ftp["📂 01 - FTP"]:::folder
    lab1 --> lab1_img["🖼️ img/ (01.PNG – 05.PNG)"]:::img
    lab1_ftp --> f1["📄 01 - NMAP.txt"]:::doc
    lab1_ftp --> f2["📄 02 - CRIAR ARQUIVOS DE USUÁRIOS E SENHAS.txt"]:::doc
    lab1_ftp --> f3["📄 03 - MEDUSA.txt"]:::doc

    lab2 --> lab2_doc["📄 TESTES NO DVWA.txt"]:::doc
    lab2 --> lab2_img["🖼️ img/ (01.PNG – 05.PNG)"]:::img

    lab3 --> lab3_doc["📄 ESTUDO DE AUTENTICAÇÃO SMB.txt"]:::doc
    lab3 --> lab3_img["🖼️ img/ (01.PNG – 02.PNG)"]:::img

    classDef root fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef folder fill:#0f4c81,stroke:#60a5fa,stroke-width:1.5px,color:#ffffff
    classDef doc fill:#065f46,stroke:#34d399,stroke-width:1.5px,color:#ffffff
    classDef img fill:#4c1d95,stroke:#a78bfa,stroke-width:1.5px,color:#ffffff
```

<details>
<summary>Visualizar estrutura em formato de árvore de texto</summary>

```text
Projeto-Kali-Medusa/
├── README.md
├── 01 - GERAL - FTP/
│   ├── 01 - FTP/
│   │   ├── 01 - NMAP.txt
│   │   ├── 02 - CRIAR ARQUIVOS DE USUÁRIOS E SENHAS.txt
│   │   └── 03 - MEDUSA.txt
│   └── img/
│       ├── 01.PNG
│       ├── 02.PNG
│       ├── 03.PNG
│       ├── 04.PNG
│       └── 05.PNG
├── 02 - GERAL DVWA/
│   ├── TESTES NO DVWA.txt
│   └── img/
│       ├── 01.PNG
│       ├── 02.PNG
│       ├── 03.PNG
│       ├── 04.PNG
│       └── 05.PNG
└── 03 - ESTUDO DE AUTENTICAÇÃO SMB/
    ├── ESTUDO DE AUTENTICAÇÃO SMB.txt
    └── img/
        ├── 01.PNG
        └── 02.PNG
```

</details>

---

## Laboratórios Práticos

### 01 — Auditoria de Autenticação FTP

**Objetivo:** Compreender o funcionamento da autenticação no protocolo FTP, realizar o reconhecimento do serviço e avaliar os riscos do uso de senhas fracas.

**Ferramentas utilizadas:** Kali Linux, Nmap e Medusa.

#### Etapas Realizadas
1. Reconhecimento das portas e identificação do serviço FTP com Nmap.
2. Coleta de informações sobre o serviço exposto.
3. Criação de wordlists de usuários e senhas para o laboratório.
4. Execução controlada de testes de autenticação com Medusa.
5. Análise dos resultados obtidos.

#### Documentação Técnica
- [01 - NMAP.txt](01%20-%20GERAL%20-%20FTP/01%20-%20FTP/01%20-%20NMAP.txt)
- [02 - CRIAR ARQUIVOS DE USUÁRIOS E SENHAS.txt](01%20-%20GERAL%20-%20FTP/01%20-%20FTP/02%20-%20CRIAR%20ARQUIVOS%20DE%20USU%C3%81RIOS%20E%20SENHAS.txt)
- [03 - MEDUSA.txt](01%20-%20GERAL%20-%20FTP/01%20-%20FTP/03%20-%20MEDUSA.txt)

#### Evidências

<details open>
<summary>Visualizar capturas de tela do Laboratório FTP (5 imagens)</summary>

<br>

**01 — Reconhecimento do serviço**

![FTP - Evidência 01](01%20-%20GERAL%20-%20FTP/img/01.PNG)

**02 — Criação de wordlists**

![FTP - Evidência 02](01%20-%20GERAL%20-%20FTP/img/02.PNG)

**03 — Preparação dos testes**

![FTP - Evidência 03](01%20-%20GERAL%20-%20FTP/img/03.PNG)

**04 — Execução da auditoria**

![FTP - Evidência 04](01%20-%20GERAL%20-%20FTP/img/04.PNG)

**05 — Análise dos resultados**

![FTP - Evidência 05](01%20-%20GERAL%20-%20FTP/img/05.PNG)

</details>

#### Medidas de Mitigação
- Adotar senhas fortes e exclusivas.
- Desabilitar o serviço FTP quando não for estritamente necessário.
- Priorizar protocolos seguros com criptografia, como **SFTP**.
- Monitorar e registrar tentativas de autenticação.
- Restringir o acesso ao serviço por meio de regras de firewall.

---

### 02 — Testes de Autenticação no DVWA

**Objetivo:** Compreender vulnerabilidades em formulários de autenticação web e avaliar mecanismos de defesa contra tentativas automatizadas de login.

**Ambiente:** `http://192.168.56.6/dvwa/login.php`  
**Ferramentas utilizadas:** Kali Linux, DVWA e Medusa.

#### Etapas Realizadas
1. Acesso à interface de login da aplicação DVWA.
2. Criação de wordlists de usuários e senhas para o cenário de teste.
3. Configuração e execução de testes controlados de autenticação com Medusa.
4. Análise do comportamento da aplicação e das respostas do formulário.
5. Levantamento de mecanismos de proteção recomendados.

#### Documentação Técnica
- [TESTES NO DVWA.txt](02%20-%20GERAL%20DVWA/TESTES%20NO%20DVWA.txt)

#### Evidências

<details open>
<summary>Visualizar capturas de tela do Laboratório DVWA (5 imagens)</summary>

<br>

**01 — Acesso à aplicação**

![DVWA - Evidência 01](02%20-%20GERAL%20DVWA/img/01.PNG)

**02 — Criação das wordlists**

![DVWA - Evidência 02](02%20-%20GERAL%20DVWA/img/02.PNG)

**03 — Configuração dos testes**

![DVWA - Evidência 03](02%20-%20GERAL%20DVWA/img/03.PNG)

**04 — Execução dos testes**

![DVWA - Evidência 04](02%20-%20GERAL%20DVWA/img/04.PNG)

**05 — Análise dos resultados**

![DVWA - Evidência 05](02%20-%20GERAL%20DVWA/img/05.PNG)

</details>

#### Medidas de Mitigação
- Implementar **CAPTCHA** para dificultar acessos automatizados.
- Aplicar limitação de taxa (*rate limiting*) e restrição de tentativas consecutivas de login.
- Habilitar **autenticação multifator (MFA)**.
- Configurar bloqueio temporário inteligente após falhas repetidas.
- Registrar e monitorar eventos de login e falhas de autenticação.

---

### 03 — Estudo de Autenticação SMB

**Objetivo:** Compreender o processo de enumeração de usuários e compartilhamentos em serviços SMB, bem como os riscos associados a ataques de *Password Spraying*.

**Ambiente:** Metasploitable 2  
**Ferramentas utilizadas:** Kali Linux, Enum4linux, Medusa e SMBClient.

#### Etapas Realizadas
1. Enumeração de informações do serviço SMB utilizando Enum4linux.
2. Identificação de usuários, grupos e compartilhamentos expostos.
3. Preparação de wordlists voltadas ao cenário de *Password Spraying*.
4. Execução de testes controlados de autenticação SMB com Medusa.
5. Verificação de compartilhamentos disponíveis com SMBClient.
6. Análise dos riscos identificados e definição de controles defensivos.

> [!NOTE]
> **Observação técnica:** *Password Spraying* consiste em testar uma mesma senha comum contra diversas contas, evitando concentrar múltiplas tentativas falhas em um único usuário — diferenciando-se da força bruta tradicional, que testa várias senhas contra uma única conta.

#### Documentação Técnica
- [ESTUDO DE AUTENTICAÇÃO SMB.txt](03%20-%20ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB/ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB.txt)

#### Evidências

<details open>
<summary>Visualizar capturas de tela do Laboratório SMB (2 imagens)</summary>

<br>

**01 — Enumeração SMB**

![SMB - Evidência 01](03%20-%20ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB/img/01.PNG)

**02 — Testes de autenticação**

![SMB - Evidência 02](03%20-%20ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB/img/02.PNG)

</details>

#### Medidas de Mitigação
- Estabelecer políticas de senhas fortes e impedir a reutilização de credenciais.
- Implementar bloqueio inteligente de contas e monitoramento de tentativas suspeitas na rede.
- Restringir permissões de compartilhamentos e aplicar o **princípio do menor privilégio**.
- Desabilitar versões obsoletas do protocolo, como **SMBv1**, quando não forem necessárias.

---

## Principais Aprendizados

- A fase de **reconhecimento e enumeração** é essencial antes de qualquer auditoria de segurança.
- Senhas fracas, previsíveis ou reutilizadas ampliam significativamente a superfície de risco em serviços de rede e aplicações web.
- Compreensão prática da diferença entre **força bruta tradicional** e **Password Spraying**, assim como os controles necessários para mitigar cada cenário.
- Relevância de combinar múltiplas camadas de defesa (políticas de senha, MFA, *rate limiting*, monitoramento e menor privilégio).
- Importância de documentar de forma clara cada etapa, evidência e recomendação técnica.

---

## Considerações de Segurança

> [!IMPORTANT]
> Todos os procedimentos descritos neste repositório têm finalidade exclusivamente **educacional** e foram executados em máquinas virtuais isoladas configuradas para laboratório. **Nunca** utilize essas técnicas em sistemas, redes ou aplicações sem autorização expressa do responsável.

O propósito deste estudo é desenvolver competências em cibersegurança, auditoria de autenticação e identificação de vulnerabilidades para contribuir na construção de ambientes mais seguros.

---

## Referências e Materiais de Estudo

### Material do Desafio
- [Slide — Criando um Ataque Brute Force de senhas com Medusa e Kali Linux](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)

### Materiais Complementares
- [GitHub Quick Start — DIO](https://github.com/digitalinnovationone/github-quickstart)
- [Formação GitHub Certification](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [Documentação GitHub](https://docs.github.com/)
- [Sintaxe básica de gravação e formatação no GitHub (Markdown)](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

## Considerações Finais

Este projeto representa uma etapa importante na jornada de aprendizado em cibersegurança. Por meio dos laboratórios de **FTP**, **DVWA** e **SMB**, foi possível consolidar conhecimentos práticos sobre reconhecimento de serviços, enumeração, auditoria de autenticação e medidas de mitigação, além de estruturar a documentação técnica e as evidências de cada etapa.
