# 🟣 Sulista Auto Uploader

> Script para monitorar e enviar automaticamente arquivos `.amx` para servidores SA-MP via SFTP.

![Python](https://img.shields.io/badge/Python-3.6+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Version](https://img.shields.io/badge/version-1.0-blue)
![Platform](https://img.shields.io/badge/platform-Linux-lightgrey)
![Author](https://img.shields.io/badge/Author-SULISTA041-purple)

---

## 📋 Índice

- [⚙️ Funcionalidades](#️-funcionalidades)
- [📋 Requisitos](#-requisitos)
- [🛠️ Instalação Passo a Passo](#️-instalação-passo-a-passo)
- [🚀 Como usar](#-como-usar)
- [⚙️ Configuração](#️-configuração)
- [🎨 Interface](#-interface)
- [❓ Dúvidas Frequentes](#-dúvidas-frequentes)
- [🔒 Segurança](#-segurança)
- [⚠️ Avisos](#️-avisos)
- [📝 Licença](#-licença)
- [👤 Autor](#-autor)

---

## ⚙️ Funcionalidades

- 🔍 **Monitoramento automático** - Detecta alterações no arquivo `.amx` em tempo real
- 📤 **Upload automático** - Envia via SFTP quando detecta mudança
- 💾 **Configuração persistente** - Salva localmente (host, porta, usuário, senha)
- 🎨 **Interface colorida** - Terminal com cores para melhor visualização
- 🔐 **Código ofuscado** - Proteção do código-fonte

---

## 📋 Requisitos

| Requisito | Descrição |
|-----------|-----------|
| 🐍 Python | 3.6 ou superior |
| 🔑 SSHpass | Pacote `sshpass` para automação SSH |
| 🌐 Conexão | Acesso SFTP ao servidor |
| 🐧 Sistema | Linux (Ubuntu, Debian, Fedora, Arch) |

---

## 🛠️ Instalação Passo a Passo

### 🔹 Ubuntu/Debian

```bash
# 1. Atualizar o sistema
sudo apt update

# 2. Instalar Python
sudo apt install python python-pip -y

# 3. Instalar Git
sudo apt install git -y

# 4. Instalar SSHpass
sudo apt install sshpass -y

# 5. Clonar o repositório
git clone https://github.com/SULISTA041/sulista-uploader.git

# 6. Entrar na pasta
cd sulista-uploader

# 7. Executar o script
python sulistauploader.py