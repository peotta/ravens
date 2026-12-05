# Laboratório 7: Instalação do Kali Linux no VirtualBox

- **Instituição:** Universidade de Brasília (UnB)
- **Departamento:** Departamento de Engenharia Elétrica (ENE)
- **Grupo de pesquisa:** RAVENS (*Research Group on Advanced Vulnerabilities, Networks and Security*)
- **Professor responsável:** Prof. Dr. Laerte Peotta de Melo
- **Tema:** Preparação da máquina virtual Kali Linux usada nos laboratórios de segurança

> **Pré-requisito:** computador com virtualização habilitada na BIOS/UEFI, ao menos 8 GB de RAM e 40 GB livres em disco. Este roteiro antecede o Laboratório 8 (Metasploitable 2).

---

## 1. Objetivos

1. Instalar o VirtualBox e o *Extension Pack* no sistema anfitrião.
2. Importar a imagem pré-construída do Kali Linux para o VirtualBox.
3. Acessar o sistema, atualizar os pacotes e instalar conjuntos de ferramentas adicionais.
4. Criar um *snapshot* do estado inicial para restaurar o ambiente entre as práticas.

## 2. Fundamentação

O **Kali Linux** é uma distribuição baseada em Debian mantida para testes de intrusão e auditoria de segurança, com centenas de ferramentas pré-instaladas. O **VirtualBox** é um hipervisor de tipo 2: executa máquinas virtuais (VMs) como aplicações sobre o sistema anfitrião, o que isola o ambiente de ataque da máquina real e permite restaurá-lo por meio de *snapshots*.

A imagem oficial para VirtualBox já vem com o disco virtual (`.vdi`) e a configuração da máquina (`.vbox`), sem necessidade de instalador.

## 3. Ambiente e Pré-requisitos

| Item | Detalhe |
|:-----|:--------|
| Hipervisor | VirtualBox (Windows, Linux ou macOS) com *Extension Pack* da mesma versão |
| Imagem | Kali Linux para VirtualBox (64 bits), em [kali.org/get-kali](https://www.kali.org/get-kali/#kali-virtual-machines) |
| Recursos sugeridos | 2 vCPUs, 4 GB de RAM |

> **Segurança:** use a imagem somente do site oficial e confira a soma de verificação (SHA-256) publicada na página de download antes de importá-la.

## 4. Roteiro Prático

### 4.1 Instalar o VirtualBox e o Extension Pack

1. Acesse [virtualbox.org](https://www.virtualbox.org) e baixe a versão do seu sistema operacional.
2. Instale seguindo o assistente padrão.
3. Em [virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads), baixe o **Extension Pack** e instale-o; ele melhora a integração com o sistema anfitrião.

### 4.2 Baixar e descompactar a imagem do Kali

1. Acesse [kali.org/get-kali](https://www.kali.org/get-kali/#kali-virtual-machines).
2. Selecione **Virtual Machines**, versão **VirtualBox** (64 bits).
3. Confira o SHA-256 e descompacte o arquivo.

### 4.3 Importar a máquina virtual

1. Abra o **VirtualBox** e clique em **Open** (ou **Adicionar**).
2. Navegue até a pasta descompactada e selecione o arquivo da máquina (`.vbox`).

<img width="946" height="533" alt="Janela do VirtualBox para abrir o arquivo da máquina virtual do Kali" src="https://github.com/user-attachments/assets/14292110-53da-4b98-8749-911f3098a513" />

A máquina é criada automaticamente, sem outras configurações. A tela abaixo mostra o resultado.

<img width="962" height="751" alt="VirtualBox com a máquina Kali Linux criada" src="https://github.com/user-attachments/assets/9cad700b-98f1-421c-996d-7d1074ec007b" />

### 4.4 Fazer login

Inicie a máquina e entre com as credenciais padrão:

```text
Username: kali
Password: kali
```

> **Segurança:** a senha padrão é pública. Troque-a com `passwd` antes de conectar a VM a qualquer rede além da de laboratório.

### 4.5 Atualizar os pacotes

```bash
# Atualiza a lista de pacotes e instala as atualizações (-y confirma automaticamente)
sudo apt update && sudo apt upgrade -y
```

### 4.6 Instalar conjuntos de ferramentas adicionais

```bash
# Ferramentas de linha de comando (sem interface gráfica)
sudo apt install -y kali-linux-headless
# Conjunto amplo de ferramentas (ocupa vários GB)
sudo apt install -y kali-linux-large
```

### 4.7 Criar o snapshot inicial

No VirtualBox, selecione a VM e abra **Snapshots > Take** (Tirar). Nomeie, por exemplo, `kali-inicial`. Restaure-o sempre que quiser voltar ao estado limpo.

## 5. Verificação

#### 5.1 Sistema atualizado e acessível

```bash
cat /etc/os-release
```

A saída deve identificar o Kali Linux e a versão instalada.

#### 5.2 Conectividade

```bash
ip -br address
ping -c 3 kali.org
```

A interface deve ter endereço IP e o `ping` deve receber respostas.

## 6. Segurança e Boas Práticas

- Mantenha a VM em rede **NAT** ou **Host-Only**; não exponha serviços do Kali na rede local.
- Use as ferramentas somente em ambientes próprios ou com autorização por escrito.
- Documente as versões de ferramentas e os parâmetros usados em cada prática.

## 7. Questões e Entregáveis

1. Qual a diferença entre um hipervisor de tipo 1 e de tipo 2? Em qual categoria está o VirtualBox?
2. Por que a senha padrão `kali` deve ser trocada?
3. Qual a vantagem de criar um *snapshot* antes de cada prática?
4. Qual a diferença entre os conjuntos `kali-linux-headless` e `kali-linux-large`?

Entrega: relatório em **PDF**, com capturas de tela de cada etapa e respostas às questões, individual, pela tarefa no Microsoft Teams, até as 23:59 do dia anterior à próxima aula.

---

[← Anterior](lab06.md) | [Índice Geral (README)](../README.md) | [Próximo →](lab08.md)
