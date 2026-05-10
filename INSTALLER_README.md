# VHALINOR IAG 3.0.0 - Guia de Instalação Completo

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Requisitos do Sistema](#requisitos-do-sistema)
- [Instalação Windows](#instalação-windows)
- [Instalação Linux](#instalação-linux)
- [Instalação macOS](#instalação-macos)
- [Build a Partir do Código Fonte](#build-a-partir-do-código-fonte)
- [Solução de Problemas](#solução-de-problemas)
- [Desinstalação](#desinstalação)

---

## 🎯 Visão Geral

VHALINOR IAG 3.0.0 é um Sistema Cerebral Quântico com Inteligência Artificial Geral para mercados financeiros. Este guia fornece instruções detalhadas para instalação em todas as plataformas suportadas.

**Versão:** 3.0.0  
**Requisito Mínimo de Java:** 11+

---

## 💻 Requisitos do Sistema

### Comuns a Todas as Plataformas
- **Java:** JDK ou JRE 11 ou superior
- **Memória:** Mínimo 4GB RAM (recomendado 8GB+)
- **Espaço em Disco:** Mínimo 500MB para instalação

### Específicos por Plataforma

#### Windows
- Windows 10 ou superior
- PowerShell 5.1 ou superior
- .NET Framework 4.7.2 ou superior

#### Linux
- Ubuntu 18.04+, Debian 10+, Fedora 30+, ou equivalente
- Bash shell
- GNU Core Utilities

#### macOS
- macOS 10.15 (Catalina) ou superior
- Bash ou Zsh shell

---

## 🪟 Instalação Windows

### Método 1: Usando o Pacote ZIP (Recomendado)

1. **Baixe o pacote ZIP**
   - Arquivo: `VHALINOR-IAG-3.0.0-windows.zip`

2. **Extraia o ZIP**
   - Extraia em qualquer local do seu computador

3. **Execute o instalador**
   - Abra PowerShell como **Administrador**
   - Navegue até a pasta extraída
   - Execute:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\installer\install.ps1 -AddToPath
   ```

4. **Valide a instalação**
   ```cmd
   vhalinor --check
   ```

### Opções de Instalação Windows

```powershell
powershell -ExecutionPolicy Bypass -File .\installer\install.ps1 [OPTIONS]
```

**Opções Disponíveis:**
- `-AddToPath`: Adiciona ao PATH do usuário (recomendado)
- `-NoShortcut`: Não cria atalho no Menu Iniciar
- `-InstallDir "C:\Caminho\Customizado"`: Diretório de instalação customizado

**Exemplo com diretório customizado:**
```powershell
powershell -ExecutionPolicy Bypass -File .\installer\install.ps1 -InstallDir "C:\VHALINOR-IAG" -AddToPath
```

### Método 2: Instalação Manual

Se o PowerShell não funcionar:

1. Copie o JAR para: `%LOCALAPPDATA%\VHALINOR-IAG\app\`
2. Crie um arquivo batch em: `%LOCALAPPDATA%\VHALINOR-IAG\bin\vhalinor.bat`
3. Conteúdo do batch:
```cmd
@echo off
java -jar "%LOCALAPPDATA%\VHALINOR-IAG\app\vhalinor-iag-3.0.0-fat.jar" %*
```

---

## 🐧 Instalação Linux

### Método 1: Usando o Pacote tar.gz (Recomendado)

1. **Baixe o pacote**
   - Arquivo: `VHALINOR-IAG-3.0.0-linux.tar.gz`

2. **Extraia o pacote**
   ```bash
   tar -xzf VHALINOR-IAG-3.0.0-linux.tar.gz
   cd VHALINOR-IAG-3.0.0
   ```

3. **Execute o instalador**
   ```bash
   chmod +x ./installer/install.sh
   sudo ./installer/install.sh --add-to-path
   ```

4. **Valide a instalação**
   ```bash
   vhalinor --check
   ```

### Opções de Instalação Linux

```bash
sudo ./installer/install.sh [OPTIONS]
```

**Opções Disponíveis:**
- `--install-dir DIR`: Diretório de instalação customizado (padrão: ~/.vhalinor-iag)
- `--add-to-path`: Adiciona ao PATH do shell
- `--no-shortcut`: Não cria atalho no desktop
- `--help`: Exibe ajuda

**Exemplo com diretório customizado:**
```bash
sudo ./installer/install.sh --install-dir /opt/vhalinor-iag --add-to-path
```

### Instalação Java no Linux

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install openjdk-11-jdk
```

**Fedora/RHEL:**
```bash
sudo dnf install java-11-openjdk
```

**Arch Linux:**
```bash
sudo pacman -S jdk11-openjdk
```

---

## 🍎 Instalação macOS

### Método 1: Usando o Pacote tar.gz (Recomendado)

1. **Baixe o pacote**
   - Arquivo: `VHALINOR-IAG-3.0.0-macos.tar.gz`

2. **Extraia o pacote**
   ```bash
   tar -xzf VHALINOR-IAG-3.0.0-macos.tar.gz
   cd VHALINOR-IAG-3.0.0
   ```

3. **Execute o instalador**
   ```bash
   chmod +x ./installer/install.sh
   sudo ./installer/install.sh --add-to-path
   ```

4. **Valide a instalação**
   ```bash
   vhalinor --check
   ```

### Método 2: Usando Homebrew

Se você tem Homebrew instalado:

```bash
# Instala Java (se necessário)
brew install openjdk@11

# Baixe e extraia o pacote
tar -xzf VHALINOR-IAG-3.0.0-macos.tar.gz
cd VHALINOR-IAG-3.0.0

# Execute o instalador
chmod +x ./installer/install.sh
./installer/install.sh --add-to-path
```

### Configuração PATH no macOS

Após a instalação com `--add-to-path`, recarregue seu shell:

**Bash:**
```bash
source ~/.bash_profile
```

**Zsh (padrão no macOS):**
```bash
source ~/.zshrc
```

---

## 🔨 Build a Partir do Código Fonte

### Pré-requisitos

- Java 11+
- Maven 3.6+
- Git (opcional, para clonar o repositório)

### Build em Windows

```powershell
# Clone o repositório (se necessário)
git clone https://github.com/alexmirandasales/vhalinor-iag.git
cd vhalinor-iag

# Execute o script de build
cd installer
.\build-installer.ps1
```

### Build em Linux/macOS

```bash
# Clone o repositório (se necessário)
git clone https://github.com/alexmirandasales/vhalinor-iag.git
cd vhalinor-iag

# Execute o script de build
cd installer
chmod +x build-installer.sh
./build-installer.sh
```

### Build Manual com Maven

Se os scripts de build não funcionarem:

```bash
# No diretório raiz do projeto
mvn clean package -DskipTests

# O JAR será criado em: target/vhalinor-iag-3.0.0-fat.jar
```

### Opções de Build

**Windows PowerShell:**
```powershell
.\build-installer.ps1 -SkipBuild -IncludeSource -IncludeDocs
```

**Linux/macOS Bash:**
```bash
./build-installer.sh --skip-build --include-source --include-docs
```

**Opções:**
- `-SkipBuild` / `--skip-build`: Pula o build do Maven
- `-IncludeSource` / `--include-source`: Inclui código fonte no pacote
- `-IncludeDocs` / `--include-docs`: Inclui documentação no pacote

---

## 🔧 Solução de Problemas

### Java Não Encontrado

**Sintoma:** "Java 11+ não encontrado"

**Solução:**

**Windows:**
1. Baixe e instale Eclipse Adoptium: https://adoptium.net/
2. Ou Microsoft Build of OpenJDK: https://learn.microsoft.com/pt-br/java/openjdk/download

**Linux:**
```bash
# Ubuntu/Debian
sudo apt install openjdk-11-jdk

# Fedora/RHEL
sudo dnf install java-11-openjdk
```

**macOS:**
```bash
brew install openjdk@11
```

### Permissão Negada

**Windows:**
- Execute PowerShell como Administrador
- Execute: `Set-ExecutionPolicy RemoteSigned` (temporário)

**Linux/macOS:**
```bash
# Torne o script executável
chmod +x ./installer/install.sh

# Execute com sudo
sudo ./installer/install.sh
```

### Erro de Execução

**Sintoma:** O programa não executa após a instalação

**Solução:**
1. Verifique se Java está no PATH:
   ```bash
   java -version
   ```

2. Se não estiver, adicione manualmente:
   
   **Windows:**
   - Adicione `C:\Program Files\Java\jdk-11\bin` ao PATH do sistema
   
   **Linux/macOS:**
   ```bash
   # Adicione ao ~/.bashrc ou ~/.zshrc
   export PATH="/usr/lib/jvm/java-11-openjdk/bin:$PATH"
   ```

### Erro de Memória

**Sintoma:** "OutOfMemoryError" ou erro de memória

**Solução:**
Aumente a memória heap do Java:

```bash
java -Xmx2g -Xms512m -jar vhalinor-iag-3.0.0-fat.jar
```

Ou edite o script de execução para incluir estas opções.

### Firewall/Antivírus Bloqueando

**Windows:**
- Adicione exceção para o diretório de instalação
- Permita acesso à rede para o Java

**Linux:**
```bash
sudo ufw allow java
```

**macOS:**
- Permita nas configurações de Segurança e Privacidade
- Adicione exceção no Firewall

---

## 🗑️ Desinstalação

### Windows

```powershell
powershell -ExecutionPolicy Bypass -File "%LOCALAPPDATA%\VHALINOR-IAG\uninstall.ps1" -RemovePath
```

Ou manualmente:
1. Delete a pasta: `%LOCALAPPDATA%\VHALINOR-IAG`
2. Remova do PATH se adicionado
3. Delete o atalho do Menu Iniciar

### Linux

```bash
~/.vhalinor-iag/uninstall.sh
```

Ou manualmente:
```bash
rm -rf ~/.vhalinor-iag
# Remova do PATH em ~/.bashrc ou ~/.zshrc
rm ~/.local/share/applications/vhalinor-iag.desktop
```

### macOS

```bash
~/.vhalinor-iag/uninstall.sh
```

Ou manualmente:
```bash
rm -rf ~/.vhalinor-iag
rm -rf ~/Applications/VHALINOR-IAG.app
# Remova do PATH em ~/.zshrc ou ~/.bash_profile
```

---

## 📞 Suporte

Se encontrar problemas não documentados neste guia:

1. Verifique os logs em:
   - Windows: `%LOCALAPPDATA%\VHALINOR-IAG\logs\`
   - Linux/macOS: `~/.vhalinor-iag/logs/`

2. Execute diagnóstico:
   ```bash
   vhalinor --check --verbose
   ```

3. Reporte o problema com:
   - Versão do sistema operacional
   - Versão do Java (`java -version`)
   - Logs relevantes

---

## 📄 Licença

VHALINOR IAG 3.0.0 - Proprietary - Vhalinor Systems

---

## 🔄 Atualizações

Para atualizar para uma versão mais recente:

1. Desinstale a versão atual (veja [Desinstalação](#desinstalação))
2. Baixe a nova versão
3. Instale seguindo as instruções para sua plataforma

Configurações e dados são preservados durante a desinstalação.

---

**Versão do Documento:** 1.0  
**Última Atualização:** 2026-05-08
