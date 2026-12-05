
# Ravens - Laboratórios de Redes & Segurança

<p align="center">
  <img src="https://github.com/user-attachments/assets/0d39a308-fe59-42da-91a2-78bba0a0936a" 
       alt="Ravens-Logo" 
       width="250">
</p>

---

## Grupo de Pesquisa RAVENS

O **RAVENS - Research Group on Advanced Vulnerabilities, Networks and Security** é um grupo de pesquisa dedicado ao estudo avançado de **Cibersegurança**, **redes de computadores**, **vulnerabilidades**, **defesa cibernética** e **análise de ameaças**.

O grupo atua na interseção entre **pesquisa acadêmica**, **formação de recursos humanos** e **aplicações práticas**, desenvolvendo estudos, projetos e experimentos nas seguintes áreas:

- Segurança em redes de computadores;
- Detecção e mitigação de ataques cibernéticos;
- Análise de malware e ameaças avançadas;
- Cyber Threat Intelligence e Threat Hunting;
- Criptografia aplicada e protocolos seguros;
- Fraudes digitais e segurança bancária.

### Objetivos do RAVENS

- Produzir pesquisa científica aplicada em Cibersegurança;
- Formar alunos de graduação e pós-graduação em temas avançados;
- Desenvolver soluções experimentais e provas de conceito;
- Integrar ensino, pesquisa e extensão;
- Contribuir para o fortalecimento da segurança cibernética nacional.

### 🔗 Repositórios e Recursos

- Repositórios de pesquisa e experimentos:  https://github.com/peotta/ravens

> Os laboratórios e projetos desenvolvidos no âmbito das disciplinas e da pesquisa científica estão alinhados às atividades do grupo **RAVENS**.


---

## Sumário
- [Visão Geral](#visão-geral)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Pré‑requisitos](#pré-requisitos)
- [Como usar](#como-usar)
- [Laboratórios](#laboratórios)
  - [Lab 1 - Criptografia Simétrica](labs/lab01.md)
  - [Lab 2 - Criptografia Assimétrica, Assinaturas e Hash](labs/lab02.md)
  - [Lab 3 - Criptografia Pós-Quântica com OpenSSL 3.5](labs/lab03.md)
  - [Lab 4 - DNS](labs/lab04.md)
  - [Lab 5 - SMTP do Google com STARTTLS](labs/lab05.md)
  - [Lab 6 - PNETLab](labs/lab06.md)
  - [Lab 7 - Kali Linux no VirtualBox](labs/lab07.md)
  - [Lab 8 - Metasploitable 2 e exploração controlada](labs/lab08.md)
- [Boas práticas & segurança](#boas-práticas--segurança)
- [Referências recomendadas](#referências-recomendadas)
- [Como contribuir](#como-contribuir)
- [Licença](#licença)

---

## Visão Geral
Este repositório reúne **roteiros de laboratório** usados em disciplinas de graduação e pós‑graduação. Os exercícios priorizam ferramentas disponíveis em qualquer Linux/macOS (ou WSL), como `openssl`, `dig`/`nslookup` e bibliotecas padrão de envio de e‑mail.

> *Contexto histórico:* DNS surge nos anos 1980 para resolver nomes na ARPANET; os algoritmos assimétricos (Diffie–Hellman/RSA) datam dos anos 1970; os esquemas simétricos modernos (como AES) consolidam‑se no fim dos anos 1990. Compreender esse percurso ajuda a conectar tecnologia e História da Computação.

---

## Estrutura do Repositório
```
ravens/
├── labs/
│   ├── lab01.md   Criptografia simétrica
│   ├── lab02.md   Criptografia assimétrica, assinaturas e hash
│   ├── lab03.md   Criptografia pós-quântica (OpenSSL 3.5)
│   ├── lab04.md   DNS
│   ├── lab05.md   SMTP com STARTTLS
│   ├── lab06.md   PNETLab
│   ├── lab07.md   Kali Linux no VirtualBox
│   └── lab08.md   Metasploitable 2 e exploração controlada
├── Kali/          Roteiro de níveis de práticas com o Kali (readme.md)
└── docs/labs/     Site gerado automaticamente a partir de labs/
```

Os roteiros também podem ser lidos no **visualizador web** (índice lateral, passos marcáveis, cópia de comandos e tema claro/escuro): <https://peotta.github.io/ravens/labs/>. O site é recompilado automaticamente a cada alteração em `labs/`, pelo fluxo `.github/workflows/labs.yml`, com o código do [lab-viewer](https://github.com/peotta/lab-viewer).

---

## Pré‑requisitos
- **Sistema:** Linux, macOS ou Windows 10/11 com **WSL**.
- **Ferramentas:** `openssl`, `bind9-dnsutils`, `python3` (opcional)
- **Conta Google** com autenticação em 2 etapas e **senha de app** para o laboratório de SMTP.

Instalação rápida (Debian/Ubuntu):
```bash
sudo apt update && sudo apt install -y openssl dnsutils python3
```

---

## Como usar
1. Clone o repositório:
   ```bash
   git clone https://github.com/peotta/ravens.git
   cd ravens
   ```
2. Escolha o roteiro desejado e siga as instruções.
3. Registre evidências (saídas de comandos, prints, chaves, certificados etc.).

---

## Laboratórios

### Lab 1 - Criptografia Simétrica com OpenSSL
Arquivo: [`labs/lab01.md`](labs/lab01.md)

**Objetivo:** compreender os modos de operação do AES, a cifra autenticada e a integridade com HMAC.

**Conteúdos:** AES (ECB, CBC, CFB, OFB e CTR), ChaCha20, vetor de inicialização, AEAD, HMAC e desempenho.

---

### Lab 2 - Criptografia Assimétrica, Assinaturas Digitais e Funções Hash
Arquivo: [`labs/lab02.md`](labs/lab02.md)

**Objetivo:** aplicar RSA, curvas elípticas e hash em cifragem, assinatura e acordo de chaves.

**Conteúdos:** RSA-OAEP, RSA-PSS, Ed25519, X25519, HKDF, cifragem híbrida e armazenamento de senhas.

---

### Lab 3 - Criptografia Pós-Quântica com OpenSSL 3.5
Arquivo: [`labs/lab03.md`](labs/lab03.md)

**Objetivo:** usar os algoritmos pós-quânticos padronizados pelo NIST diretamente no OpenSSL 3.5, sem fork nem provedor externo.

**Conteúdos:** ML-KEM, ML-DSA e SLH-DSA, PKI de laboratório, TLS 1.3 híbrido (X25519MLKEM768) e comparação de custo em bytes com RSA e ECC.

---

### Lab 4 - DNS
Arquivo: [`labs/lab04.md`](labs/lab04.md)

**Objetivo:** compreender resolução de nomes e registros DNS, além de práticas seguras.

**Conteúdos:** consultas com `nslookup` e `dig`, TTL, recursão e iteração, DNSSEC e DNS sobre TCP.

---

### Lab 5 - Enviando e-mail via SMTP do Google
Arquivo: [`labs/lab05.md`](labs/lab05.md)

**Objetivo:** compreender o fluxo SMTP autenticado (STARTTLS) e boas práticas no uso do Gmail.

**Conteúdos:** senha de app, handshake TLS, cabeçalhos SMTP, envio manual e verificação de autenticação.

---

### Lab 6 - PNETLab
Arquivo: [`labs/lab06.md`](labs/lab06.md)

**Objetivo:** instalar o PNetLab e criar o primeiro laboratório de redes.

**Conteúdos:** instalação em VM ou servidor, estrutura interna e uso básico da plataforma.

---

### Lab 7 - Instalação do Kali Linux no VirtualBox
Arquivo: [`labs/lab07.md`](labs/lab07.md)

**Objetivo:** preparar a máquina virtual Kali Linux usada nos laboratórios de segurança.

**Conteúdos:** VirtualBox e Extension Pack, importação da imagem oficial, atualização de pacotes, conjuntos de ferramentas e *snapshots*.

---

### Lab 8 - Metasploitable 2 e Exploração Controlada
Arquivo: [`labs/lab08.md`](labs/lab08.md)

**Objetivo:** instalar um alvo intencionalmente vulnerável em rede isolada e explorá-lo de forma controlada.

**Conteúdos:** disco `.vmdk` no VirtualBox, rede Host-Only, varredura com Nmap e exploração do `vsftpd 2.3.4` com Metasploit.

---

## Boas práticas & segurança
- Nunca publique senhas ou chaves privadas.
- Use RSA ≥ 3072 bits ou curvas elípticas modernas.
- Documente versões de ferramentas e parâmetros.
- Evite expor serviços internos via DNS público.

---

## Referências recomendadas
- Diffie & Hellman (1976); Rivest, Shamir & Adleman (1978).
- Stevens - *TCP/IP Illustrated*; Stallings; Kurose & Ross.
- NIST SP 800‑38D, SP 800‑56A/B.
- RFCs: 1034/1035 (DNS), 8446 (TLS 1.3), 5321/5322 (SMTP), 6376 (DKIM), 7489 (DMARC).

---

## Como contribuir
1. Abra uma *issue* com sua sugestão.
2. Faça um *fork* e envie um *pull request* com as modificações.
3. Mantenha o conteúdo em português e reprodutível.

Sugestões: laboratórios de TLS/mTLS, Zero Trust, Wireshark/tcpdump e forense.

---

## Licença
Conteúdo sob **CC BY‑NC 4.0**, salvo indicação contrária.

---

## Uso de Inteligência Artificial

Em conformidade com a Política de Uso Responsável da IA da FT/UnB, declara-se que este material foi elaborado com apoio de ferramentas de inteligência artificial generativa (Claude, ChatGPT e Gemini), sob revisão e responsabilidade do professor.
