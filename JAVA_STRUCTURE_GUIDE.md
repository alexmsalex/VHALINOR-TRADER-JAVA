# VHALINOR Trading System - Quick Start Guide

## System Architecture

A estrutura completa do projeto VHALINOR foi reorganizada com base em Maven e convenções Java:

### 📦 Pacotes Principais

#### 1. **com.vhalinor** - Root Package
   - `VhalinorTraderApplication.java` - Ponto de entrada da aplicação

#### 2. **com.vhalinor.trading** - Sistema de Trading
   - **core/** - Lógica principal de trading
     - Estratégias de arbitragem
     - Análise de dados forex
     - Kernel de processamento
     - Análise comportamental
     - Análise de riscos quânticos
   
   - **models/** - Modelos de dados
     - TradeEvent.java - Representação de transações
     - MarketDataPoint.java - Dados de mercado
     - AdvancedTradingAgent.java - Agente de trading
   
   - **ui/** - Interface com usuário
     - CLI de automação
     - Dashboard de decisão
   
   - **ensemble/** - Métodos de ensemble
     - Sistema de IA unificado

#### 3. **com.vhalinor.ai** - Componentes de IA
   - `AIComponent.java` - Interface base
   - `NeuralNetwork.java` - Classe abstrata de redes neurais

#### 4. **com.vhalinor.ai_core** - Core IA Avançado
   - Processamento quântico
   - Aprendizado profundo
   - Modelos avançados

#### 5. **com.vhalinor.trader** - Utilitários de Trading
   - **exceptionhandling/** - Framework de exceções
   - **exceptions/** - Exceções customizadas

### 6. **Testes** - com.vhalinor.iag.tests
   - Testes unitários
   - Testes de integração

## 🚀 Como Usar

### 1. Build do Projeto

```bash
cd VHALINOR-TRADER-JAVA
mvn clean install
```

### 2. Executar a Aplicação

```bash
mvn exec:java -Dexec.mainClass="com.vhalinor.VhalinorTraderApplication"
```

### 3. Executar os Testes

```bash
mvn test
```

### 4. Criar um JAR Executável

```bash
mvn package
java -jar target/vhalinor-iag-3.0.0.jar
```

## 📋 Configuração

As configurações estão em `src/main/resources/`:

- **application.yml** - Configuração da aplicação
- **logback.xml** - Configuração de logging
- **application.properties** - Arquivo de backup (uso legado)

### Variáveis de Ambiente

```bash
export VHALINOR_JWT_SECRET=seu-secret-key
export VHALINOR_DATABASE_PATH=./neural_state/
```

## 🔧 Próximos Passos

1. **Implementar os componentes principais**
   - [ ] Inicializar NeuralNetwork
   - [ ] Implementar estratégias de trading
   - [ ] Configurar conexão com dados de mercado

2. **Adicionar dependências necessárias**
   - [ ] TensorFlow/DL4J para redes neurais
   - [ ] Spring Boot (opcional, para REST API)
   - [ ] WebSocket para dados em tempo real

3. **Criar testes**
   - [ ] Testes unitários para componentes
   - [ ] Testes de integração
   - [ ] Testes de performance

## 📊 Estrutura de Dados

### MarketDataPoint
```java
- pair: String (ex: "EURUSD")
- open, high, low, close: double
- volume: long
- timestamp: LocalDateTime
- timeframe: String
```

### TradeEvent
```java
- tradeId: String
- pair: String
- type: BUY, SELL, SHORT, COVER
- entryPrice, exitPrice: double
- quantity: double
- profit: double
- strategy: String
```

## 🔐 Segurança

- Configurações sensíveis via variáveis de ambiente
- Suporte a criptografia com Jasypt
- Framework de tratamento de exceções
- Logging estruturado

## 📝 Convenções do Projeto

1. **Nomes de Classes** - PascalCase
2. **Nomes de Métodos** - camelCase
3. **Constantes** - UPPER_SNAKE_CASE
4. **Pacotes** - lowercase
5. **Comentários** - JavaDoc para métodos públicos

## ⚠️ Notas Importantes

- Java 11+ é obrigatório
- Maven 3.6+ para build
- Todos os arquivos Java já foram movidos para `src/main/java/`
- Mantenha o padrão de pacotes estabelecido

## 📞 Suporte

Para mais informações, consulte:
- `PROJECT_STRUCTURE.md` - Estrutura do projeto
- `pom.xml` - Dependências Maven
- Documentação de cada módulo
