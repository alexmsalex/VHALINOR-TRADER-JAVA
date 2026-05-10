# VHALINOR IAG 3.0.0 - Interface Principal

## Visão Geral

A interface principal do VHALINOR IAG 3.0.0 foi criada como um ponto de entrada unificado para todo o sistema, integrando todos os módulos convertidos do Python para Java.

## Estrutura da Interface

### Classe Principal: `VhalinorIAG.java`

**Localização:** `src/main/java/com/vhalinor/VhalinorIAG.java`

Esta classe serve como:
- **Ponto de entrada principal** do aplicativo
- **Interface de linha de comando** interativa
- **Integrador de todos os módulos** do sistema

## Módulos Integrados

### 1. Blockchain Module (`com.vhalinor.blockchain.UltimateBlockchain`)
- **Funcionalidades:**
  - Suporte a múltiplos tipos de blockchain (EVM, Substrate, Cosmos, Solana, Bitcoin)
  - Smart contracts com deploy e chamadas de métodos
  - NFTs com mint e recuperação
  - Transações com status tracking
  - Flash loans e cross-chain bridges
  - Estratégias de gas (Legacy, EIP1559, Dynamic, Oracle)
  - Protocolos DeFi (Uniswap, Aave, Compound, etc.)

### 2. Predictor Module (`com.vhalinor.ml.predictor.EnhancedPredictor`)
- **Funcionalidades:**
  - Múltiplos tipos de predição (preço, tendência, volatilidade, sentimento, risco)
  - Modelos: LSTM, GRU, Transformer, Ensemble, Random Forest, Gradient Boosting
  - Múltiplos timeframes (1m, 5m, 15m, 1h, 4h, 1d, 1w)
  - Predições ensemble ponderadas
  - Walk-forward optimization
  - Métricas de treinamento detalhadas
  - Feature importance

### 3. Neural Network Module (`com.vhalinor.ml.neural.EnhancedNeuralNetwork`)
- **Funcionalidades:**
  - Arquiteturas de redes neurais configuráveis
  - Tipos de camadas: Dense, LSTM, GRU, Transformer, Attention, Convolution, Dropout, BatchNorm, Residual
  - Funções de ativação: ReLU, Tanh, Sigmoid, GELU, Swish, Mish, SELU, ELU
  - Otimizadores: Adam, SGD, RMSprop, Adagrad, AdamW, Lion
  - Forward pass e backward pass
  - Inicialização de pesos (Xavier/Glorot)
  - Treinamento com gradient descent
  - Avaliação de modelo

### 4. Deep Learning Trader Module (`com.vhalinor.ml.trading.DeepLearningTrader`)
- **Funcionalidades:**
  - Dataset otimizado para séries temporais OHLCV
  - Normalização automática de dados
  - LSTM com mecanismo de atenção
  - Transformer para forecasting
  - Ensemble de modelos com pesos configuráveis
  - Geração de sinais de trading (STRONG_BUY, BUY, HOLD, SELL, STRONG_SELL)
  - Estatísticas de treinamento e predição

### 5. Cognitive Response Module (`com.vhalinor.cognitive.EnhancedCognitiveResponse`)
- **Funcionalidades:**
  - Sistema de resposta cognitiva com chain-of-thought
  - Múltiplos tipos de resposta (analítico, criativo, intuitivo, preditivo, etc.)
  - Processos de pensamento (sequencial, paralelo, hierárquico, divergente, etc.)
  - Sistema de memória multi-tipo (curto prazo, longo prazo, episódico, semântico, procedural, vetorial)
  - Gerenciamento de contexto cognitivo
  - Recuperação de memória com scoring
  - Exportação de memórias
  - Limpeza automática de memórias antigas

## Como Usar

### Modo Interativo

Execute o JAR e entre no modo interativo:

```bash
java -jar vhalinor-iag-3.0.0-fat.jar
```

Comandos disponíveis:
- `1` ou `blockchain` - Inicia módulo Blockchain
- `2` ou `predictor` - Inicia módulo Predictor
- `3` ou `neural` - Inicia módulo Neural Network
- `4` ou `trader` ou `dl` - Inicia módulo Deep Learning Trader
- `5` ou `cognitive` - Inicia módulo Cognitive Response
- `6` ou `all` ou `system` - Inicia todos os módulos
- `7` ou `status` - Exibe status do sistema
- `0` ou `exit` ou `quit` - Sai do sistema
- `help` - Exibe ajuda

### Linha de Comando

Execute comandos diretamente via argumentos:

```bash
java -jar vhalinor-iag-3.0.0-fat.jar --command check
java -jar vhalinor-iag-3.0.0-fat.jar --command blockchain
java -jar vhalinor-iag-3.0.0-fat.jar --command predictor
java -jar vhalinor-iag-3.0.0-fat.jar --command neural
java -jar vhalinor-iag-3.0.0-fat.jar --command trader
java -jar vhalinor-iag-3.0.0-fat.jar --command cognitive
java -jar vhalinor-iag-3.0.0-fat.jar --command all
java -jar vhalinor-iag-3.0.0-fat.jar --command help
```

## Build e Execução

### Build com Maven

```bash
mvn clean package
```

O JAR executável será criado em: `target/vhalinor-iag-3.0.0-fat.jar`

### Execução

```bash
java -jar target/vhalinor-iag-3.0.0-fat.jar
```

## Configuração

### Maven (pom.xml)

A classe principal está configurada no `pom.xml`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <configuration>
        <archive>
            <manifest>
                <mainClass>com.vhalinor.VhalinorIAG</mainClass>
            </manifest>
        </archive>
    </configuration>
</plugin>

<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <configuration>
        <transformers>
            <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                <mainClass>com.vhalinor.VhalinorIAG</mainClass>
            </transformer>
        </transformers>
    </configuration>
</plugin>
```

## Exemplos de Uso

### Exemplo 1: Iniciar Sistema Completo

```bash
java -jar vhalinor-iag-3.0.0-fat.jar --command all
```

Saída esperada:
```
[INFO] Inicializando sistema completo VHALINOR IAG...
[INFO] Inicializando módulo Blockchain...
[INFO] Blockchain conectado com sucesso!
[INFO] Inicializando módulo Predictor...
[INFO] Predictor inicializado com sucesso!
[INFO] Inicializando módulo Neural Network...
[INFO] Neural Network inicializada com sucesso!
[INFO] Inicializando módulo Deep Learning Trader...
[INFO] Deep Learning Trader inicializado com sucesso!
[INFO] Inicializando módulo Cognitive Response...
[INFO] Cognitive Response inicializado com sucesso!
[INFO] Sistema completo inicializado com sucesso!
```

### Exemplo 2: Verificar Status

```bash
java -jar vhalinor-iag-3.0.0-fat.jar --command status
```

### Exemplo 3: Modo Interativo

```bash
java -jar vhalinor-iag-3.0.0-fat.jar
```

```
╔════════════════════════════════════════════════════════════════╗
║                                                              ║
║                   VHALINOR IAG 3.0.0                         ║
║                                                              ║
║          Sistema Cerebral Quântico - Inteligência Artificial Geral          ║
║                                                              ║
╚════════════════════════════════════════════════════════════════╝

Módulos Disponíveis:
  [1] Blockchain - Web3, Smart Contracts, DeFi, NFTs
  [2] Predictor - Predição de mercado com ensemble de modelos
  [3] Neural Network - Redes neurais avançadas configuráveis
  [4] Deep Learning Trader - DL especializado para trading
  [5] Cognitive Response - Sistema cognitivo com memória
  [6] Sistema Completo - Integração de todos os módulos
  [7] Status do Sistema
  [0] Sair

VHALINOR> 6
```

## Arquitetura

```
VhalinorIAG (Interface Principal)
├── Blockchain Module (Web3, DeFi, NFTs)
├── Predictor Module (ML Prediction)
├── Neural Network Module (Deep Learning)
├── Deep Learning Trader Module (Trading AI)
└── Cognitive Response Module (Cognitive AI)
```

## Próximos Passos

- [ ] Adicionar interface web (Spring Boot/REST API)
- [ ] Criar dashboard de monitoramento
- [ ] Implementar persistência de dados
- [ ] Adicionar testes unitários
- [ ] Otimizar performance dos módulos

## Suporte

Para problemas ou dúvidas, consulte:
- Documentação principal: `README.md`
- Guia de instalação: `INSTALLER_README.md`
- Estrutura do projeto: `PROJECT_STRUCTURE.md`

---

**Versão:** 3.0.0  
**Data:** 2026-05-08  
**Autor:** VHALINOR Team
