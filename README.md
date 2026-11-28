# 🔐 Projeto Kali Linux + Medusa — Auditoria de Autenticação

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Security-blue?logo=kalilinux)
![Medusa](https://img.shields.io/badge/Medusa-Password%20Auditing-red)
![DVWA](https://img.shields.io/badge/DVWA-Web%20Security-orange)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-green)
![Status](https://img.shields.io/badge/Status-Concluído-success)

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte do **Bootcamp Santander — Cibersegurança do Zero à Prática**, oferecido pela plataforma **Digital Innovation One (DIO)**.

O objetivo é colocar em prática os conhecimentos adquiridos sobre auditoria de segurança, identificação de vulnerabilidades e mecanismos de autenticação, utilizando Kali Linux, Medusa e ambientes propositalmente vulneráveis.

Durante o laboratório, foram explorados três cenários:

- FTP: reconhecimento de serviços e testes de autenticação.
- DVWA: testes de autenticação em aplicações web.
- SMB: enumeração de usuários e estudo dos riscos de Password Spraying.

Todos os testes foram realizados em ambiente virtual controlado, utilizando máquinas configuradas para fins educacionais.

## 🎯 Objetivos de Aprendizagem

- Compreender o funcionamento de ataques de força bruta.
- Conhecer a ferramenta Medusa e seus módulos.
- Realizar reconhecimento de serviços utilizando Nmap.
- Criar e utilizar wordlists de usuários e senhas.
- Compreender vulnerabilidades em mecanismos de autenticação.
- Identificar riscos relacionados a senhas fracas.
- Estudar técnicas de enumeração em serviços SMB.
- Conhecer medidas de proteção contra tentativas automatizadas.
- Documentar procedimentos técnicos e evidências de laboratório.

## 🖥️ Ambiente Utilizado

| Recurso | Descrição |
|---|---|
| Sistema operacional | Kali Linux |
| Ambiente vulnerável | Metasploitable 2 |
| Aplicação web | DVWA |
| Virtualização | Oracle VirtualBox |
| Reconhecimento | Nmap |
| Enumeração SMB | Enum4linux |
| Auditoria de autenticação | Medusa |
| Cliente SMB | SMBClient |

**Configuração do laboratório:**

- Duas máquinas virtuais.
- Rede Host-Only no VirtualBox.
- Comunicação entre Kali Linux e Metasploitable 2.
- Ambiente isolado para realização dos testes.

## 📁 Estrutura do Projeto

A organização dos arquivos foi dividida em três laboratórios, contendo documentação técnica e capturas de tela.

```text
Projeto-Kali-Medusa/
│
├── 01 - GERAL - FTP/
│   │
│   ├── 01 - FTP/
│   │   ├── 01 - NMAP.txt
│   │   ├── 02 - CRIAR ARQUIVOS DE USUÁRIOS E SENHAS.txt
│   │   └── 03 - MEDUSA.txt
│   │
│   └── img/
│       ├── 01.PNG
│       ├── 02.PNG
│       ├── 03.PNG
│       ├── 04.PNG
│       └── 05.PNG
│
├── 02 - GERAL DVWA/
│   │
│   ├── TESTES NO DVWA.txt
│   │
│   └── img/
│       ├── 01.PNG
│       ├── 02.PNG
│       ├── 03.PNG
│       ├── 04.PNG
│       └── 05.PNG
│
└── 03 - ESTUDO DE AUTENTICAÇÃO SMB/
    │
    ├── ESTUDO DE AUTENTICAÇÃO SMB.txt
    │
    └── img/
        ├── 01.PNG
        └── 02.PNG
```

---

# 🧪 LABORATÓRIOS PRÁTICOS

## 01 — Auditoria de Autenticação FTP

**Objetivo:** Compreender o funcionamento da autenticação FTP, realizar reconhecimento de serviços e estudar os riscos relacionados à utilização de senhas fracas.

**Ferramentas utilizadas:**
- Nmap
- Medusa
- Kali Linux

**Atividades realizadas:**

1. Reconhecimento do serviço FTP utilizando Nmap.
2. Identificação de informações sobre o serviço.
3. Criação de wordlists de usuários e senhas.
4. Estudo de tentativas automatizadas de autenticação utilizando Medusa.
5. Análise dos resultados obtidos.

**Documentação técnica:**

- [01 - NMAP.txt](01%20-%20GERAL%20-%20FTP/01%20-%20FTP/01%20-%20NMAP.txt)
- [02 - CRIAR ARQUIVOS DE USUÁRIOS E SENHAS.txt](01%20-%20GERAL%20-%20FTP/01%20-%20FTP/02%20-%20CRIAR%20ARQUIVOS%20DE%20USU%C3%81RIOS%20E%20SENHAS.txt)
- [03 - MEDUSA.txt](01%20-%20GERAL%20-%20FTP/01%20-%20FTP/03%20-%20MEDUSA.txt)

### 📸 Evidências do Laboratório FTP

**01 — Evidência de reconhecimento**

![FTP - Evidência 01](01%20-%20GERAL%20-%20FTP/img/01.PNG)

**02 — Evidência de criação de wordlists**

![FTP - Evidência 02](01%20-%20GERAL%20-%20FTP/img/02.PNG)

**03 — Evidência de testes**

![FTP - Evidência 03](01%20-%20GERAL%20-%20FTP/img/03.PNG)

**04 — Evidência de execução**

![FTP - Evidência 04](01%20-%20GERAL%20-%20FTP/img/04.PNG)

**05 — Evidência de resultados**

![FTP - Evidência 05](01%20-%20GERAL%20-%20FTP/img/05.PNG)

### 🛡️ Medidas de Mitigação FTP

- Utilizar senhas fortes e exclusivas.
- Evitar autenticação por senhas fracas.
- Desabilitar serviços FTP quando não forem necessários.
- Preferir protocolos seguros, como SFTP.
- Monitorar tentativas de autenticação.
- Restringir o acesso aos serviços por firewall.

---

## 02 — Testes de Autenticação no DVWA

**Objetivo:** Compreender vulnerabilidades de autenticação em aplicações web e estudar mecanismos de proteção contra tentativas automatizadas de login.

**Ferramentas utilizadas:**
- Kali Linux
- DVWA
- Medusa

**Ambiente:**

```text
http://192.168.56.6/dvwa/login.php
```

**Atividades realizadas:**

1. Acesso à aplicação DVWA.
2. Criação de wordlists de usuários e senhas.
3. Estudo de tentativas automatizadas de autenticação.
4. Utilização do Medusa para testes controlados.
5. Análise do comportamento do formulário de login.
6. Identificação de possíveis mecanismos de proteção.

**Documentação técnica:**

- [TESTES NO DVWA.txt](02%20-%20GERAL%20DVWA/TESTES%20NO%20DVWA.txt)

### 📸 Evidências do Laboratório DVWA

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

### 🛡️ Medidas de Mitigação DVWA

- Implementar CAPTCHA.
- Limitar tentativas consecutivas de login.
- Utilizar autenticação multifator (MFA).
- Implementar bloqueio temporário inteligente.
- Monitorar tentativas suspeitas de autenticação.
- Registrar eventos de login e falhas de autenticação.

---

## 03 — Estudo de Autenticação SMB

**Ambiente:** Metasploitable 2.

**Objetivo:** Compreender a enumeração de usuários em redes SMB e os riscos relacionados a ataques de Password Spraying.

**Ferramentas utilizadas:**
- Enum4linux
- Medusa
- SMBClient
- Kali Linux

**Atividades realizadas:**

1. Enumeração de informações SMB utilizando Enum4linux.
2. Identificação de possíveis usuários e grupos.
3. Criação de wordlists.
4. Estudo de Password Spraying.
5. Testes controlados de autenticação utilizando Medusa.
6. Verificação de compartilhamentos disponíveis utilizando SMBClient.
7. Análise dos riscos relacionados à autenticação SMB.

**Documentação técnica:**

- [ESTUDO DE AUTENTICAÇÃO SMB.txt](03%20-%20ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB/ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB.txt)

### 📸 Evidências do Laboratório SMB

**01 — Enumeração SMB**

![SMB - Evidência 01](03%20-%20ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB/img/01.PNG)

**02 — Testes de autenticação**

![SMB - Evidência 02](03%20-%20ESTUDO%20DE%20AUTENTICA%C3%87%C3%83O%20SMB/img/02.PNG)

### 🛡️ Medidas de Mitigação SMB

- Implementar políticas de senhas fortes.
- Evitar reutilização de senhas.
- Monitorar tentativas consecutivas de autenticação.
- Implementar bloqueio inteligente de contas.
- Restringir permissões de compartilhamento.
- Desabilitar SMBv1 quando não for necessário.
- Aplicar o princípio do menor privilégio.
- Monitorar eventos suspeitos na rede.

**Observação técnica:** Password Spraying consiste em testar uma mesma senha contra várias contas, evitando concentrar muitas tentativas em um único usuário. É diferente de testar várias senhas contra uma única conta.

---

# 📚 Principais Aprendizados

Durante a execução dos laboratórios, foi possível compreender melhor:

- A importância do reconhecimento de serviços antes de uma auditoria.
- Como funcionam as tentativas automatizadas de autenticação.
- A utilização de wordlists em testes de segurança.
- Os riscos de senhas fracas e reutilizadas.
- A importância da enumeração de usuários e serviços.
- As diferenças entre ataques de força bruta e Password Spraying.
- A necessidade de implementar mecanismos de proteção.
- A importância de documentar evidências e resultados.

## 🔒 Considerações de Segurança

Todos os procedimentos documentados neste projeto possuem finalidade educacional.

Os testes foram planejados para execução em máquinas virtuais e ambientes vulneráveis controlados.

Não utilize essas técnicas contra sistemas, redes ou aplicações sem autorização expressa do responsável.

O objetivo deste projeto é desenvolver conhecimentos em cibersegurança, auditoria de autenticação e identificação de vulnerabilidades, contribuindo para a construção de ambientes mais seguros.

---

# 📖 Referências e Materiais de Estudo

**Materiais do desafio:**

- [Slide — Criando um Ataque Brute Force de senhas com Medusa e Kali Linux](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)

**Materiais complementares:**

- [GitHub Quick Start — DIO](https://github.com/digitalinnovationone/github-quickstart)
- [Formação GitHub Certification](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [Documentação GitHub](https://docs.github.com/)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

# 🎓 Créditos

**Plataforma:** Digital Innovation One (DIO)

**Programa:** Bootcamp Santander — Cibersegurança do Zero à Prática

**Instrutora:** [Isadora Ferrão](https://www.linkedin.com/in/isadora-ferrao/)

**Projeto:** Laboratório prático de auditoria de autenticação utilizando Kali Linux e Medusa.

---

## 🚀 Considerações Finais

Este projeto representa uma etapa importante da minha jornada de aprendizado em cibersegurança.

Através dos laboratórios de FTP, DVWA e SMB, pude desenvolver conhecimentos práticos sobre reconhecimento de serviços, enumeração, autenticação, auditoria de senhas e medidas de proteção.

Além da execução dos testes, busquei documentar cada etapa, organizar as evidências e registrar os principais aprendizados.

**Aprender, praticar, documentar e evoluir continuamente!** 🔐

---
⭐ Se este projeto foi útil para seus estudos, fique à vontade para acompanhar meu repositório e minha evolução na área de cibersegurança.
