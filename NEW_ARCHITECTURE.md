# Nova Arquitetura Modular - VHALINOR TRADING SYSTEM

## 📋 Visão Geral

Esta documentação descreve a nova estrutura modular do sistema de trading VHALINOR, projetada para ser extensível, mantível e escalável. A arquitetura segue princípios de design moderno com foco em separação de responsabilidades e injeção de dependências.

## 🏗️ Estrutura de Pacotes

```
com.vhalinor.trading/
├── core/
│   ├── interfaces/          # Interfaces principais do sistema
│   │   ├── ITradingAIEngine.java
│   │   ├── IRiskManager.java
│   │   ├── ITradeExecutor.java
│   │   ├── IMarketDataProcessor.java
│   │   └── ISystemMonitor.java
│   └── model/               # Modelos de dados e enums
│       ├── TradingMode.java
│       ├── SignalType.java
│       ├── RiskLevel.java
│       ├── HealthStatus.java
│       ├── OrchestratorEvent.java
│       ├── MarketCondition.java
│       ├── TradingSignal.java
│       ├── TradeResult.java
│       ├── MarketData.java
│       ├── RiskAssessment.java
│       ├── SystemHealth.java
│       ├── Position.java
│       ├── OrderBook.java
│       ├── HistoricalData.java
│       ├── PatternAnalysis.java
│       ├── PricePrediction.java
│       ├── TrainingData.java
│       ├── HealthAlert.java
│       └── TradingMetrics.java
├── orchestrator/            # Orquestrador central
│   ├── TradingOrchestrator.java
│   ├── TradingOrchestratorConfig.java
│   ├── TradingTask.java
│   ├── TradingEventListener.java
│   └── config/              # Configurações do orquestrador
│       ├── AIConfig.java
│       ├── RiskConfig.java
│       ├── ExecutionConfig.java
│       ├── DataConfig.java
│       └── MonitoringConfig.java
├── ai/                      # Módulo de Inteligência Artificial
│   └── TradingAIEngine.java
├── risk/                    # Módulo de Gerenciamento de Risco
│   └── RiskManager.java
├── execution/               # Módulo de Execução de Trades
│   └── TradeExecutor.java
├── data/                    # Módulo de Processamento de Dados
│   └── MarketDataProcessor.java
└── monitoring/              # Módulo de Monitoramento
    └── SystemMonitor.java
```

## 🔧 Componentes Principais

### 1. TradingOrchestrator (Orquestrador Central)

**Responsabilidade:** Coordenar todos os módulos do sistema de trading.

**Funcionalidades:**
- Gerenciar ciclo de vida do sistema (start/stop)
- Coordenar execução de tarefas de trading
- Gerenciar eventos e callbacks
- Controlar modos de trading (ANALYSIS_ONLY, SIMULATION, LIVE_TRADING, AUTONOMOUS)
- Agendar tarefas periódicas (health checks, relatórios)
- Manter estado do sistema (balance, PnL, métricas)

**Fluxo de Operação:**
1. Obtém dados de mercado via `MarketDataProcessor`
2. Analisa dados e gera sinal via `TradingAIEngine`
3. Avalia risco via `RiskManager`
4. Executa trade via `TradeExecutor`
5. Processa resultado e atualiza métricas

### 2. TradingAIEngine (Motor de IA)

**Responsabilidade:** Análise de mercado e geração de sinais de trading.

**Funcionalidades:**
- Análise de padrões de mercado
- Predição de movimento de preço
- Avaliação de condições de mercado
- Geração de sinais de trading (BUY, SELL, HOLD)
- Treinamento/atualização de modelos
- Cálculo de indicadores técnicos

**Modelos Suportados:**
- LSTM Quantum Hybrid
- Neural Ensemble
- Pattern Recognition
- Price Prediction

### 3. RiskManager (Gerenciador de Risco)

**Responsabilidade:** Avaliar e controlar riscos de trading.

**Funcionalidades:**
- Avaliar risco de sinais de trading
- Calcular tamanho de posição
- Calcular stop loss e take profit
- Monitorar drawdown
- Gerenciar níveis de risco (CONSERVATIVE, MODERATE, AGGRESSIVE, EXTREME)
- Pausar trading se necessário

**Regras de Risco:**
- Risco máximo por trade (configurável)
- Drawdown máximo permitido (configurável)
- Ajuste de posição baseado em volatilidade
- Risk/Reward ratio mínimo

### 4. TradeExecutor (Executor de Trades)

**Responsabilidade:** Executar ordens de trading.

**Funcionalidades:**
- Executar trades baseados em sinais
- Gerenciar posições abertas
- Cancelar trades
- Modificar stop loss/take profit
- Fechar todas as posições
- Manter histórico de trades
- Medir latência de execução

**Modos de Execução:**
- ANALYSIS_ONLY: Apenas análise, sem execução
- SIMULATION: Execução simulada
- LIVE_TRADING: Execução em ambiente real
- AUTONOMOUS: Operação completamente autônoma

### 5. MarketDataProcessor (Processador de Dados)

**Responsabilidade:** Coletar e processar dados de mercado.

**Funcionalidades:**
- Obter dados de mercado em tempo real
- Gerenciar inscrições de símbolos
- Calcular indicadores técnicos
- Obter dados históricos
- Fornecer book de ofertas
- Calcular volume de trades

**Indicadores Técnicos:**
- RSI (Relative Strength Index)
- MACD (Moving Average Convergence Divergence)
- Bollinger Bands
- ATR (Average True Range)
- EMA (Exponential Moving Average)

### 6. SystemMonitor (Monitor de Sistema)

**Responsabilidade:** Monitorar saúde e performance do sistema.

**Funcionalidades:**
- Monitorar uso de CPU
- Monitorar uso de memória
- Monitorar latência de rede
- Calcular taxa de erros
- Gerar alertas de saúde
- Registrar métricas customizadas
- Medir uptime do sistema

**Níveis de Alerta:**
- INFO
- WARNING
- ERROR
- CRITICAL

## 📊 Modelos de Dados

### Enums Principais

**TradingMode:** Modos de operação do sistema
- `ANALYSIS_ONLY`: Apenas análise
- `SIMULATION`: Simulação
- `LIVE_TRADING`: Trading real
- `AUTONOMOUS`: Autônomo

**SignalType:** Tipos de sinais de trading
- `BUY_STRONG`: Compra forte
- `BUY_WEAK`: Compra fraca
- `SELL_STRONG`: Venda forte
- `SELL_WEAK`: Venda fraca
- `HOLD`: Manter
- `NEUTRAL`: Neutro

**RiskLevel:** Níveis de risco
- `CONSERVATIVE`: Conservador (1-2%)
- `MODERATE`: Moderado (2-5%)
- `AGGRESSIVE`: Agressivo (5-10%)
- `EXTREME`: Extremo (10-20%)

**HealthStatus:** Status de saúde do sistema
- `HEALTHY`: Saudável (>80%)
- `DEGRADED`: Degradado (50-80%)
- `CRITICAL`: Crítico (<50%)

### Classes de Dados

**TradingSignal:** Sinal de trading gerado pela IA
- ID do sinal
- Símbolo
- Tipo de sinal
- Confiança
- Preço de entrada
- Stop loss
- Take profit
- Tamanho da posição
- Indicadores técnicos
- Predições da IA

**TradeResult:** Resultado de um trade executado
- ID do trade
- Símbolo
- Tempos de entrada/saída
- Preços
- Quantidade
- PnL
- PnL percentual

**MarketData:** Dados de mercado
- Símbolo
- Preço bid/ask/last
- Volume
- Timestamp
- Indicadores técnicos

**RiskAssessment:** Avaliação de risco
- Se é aceitável
- Score de risco
- Nível de risco
- Razão
- Tamanho recomendado

**SystemHealth:** Saúde do sistema
- Uso de CPU
- Uso de memória
- Latência de rede
- Score de integridade
- Taxa de erros
- Uptime

## ⚙️ Configuração

### TradingOrchestratorConfig

Configuração principal do orquestrador:
- `maxThreads`: Número máximo de threads (default: 8)
- `analysisIntervalMs`: Intervalo de análise em ms (default: 1000)
- `initialCapital`: Capital inicial (default: 10000.0)
- `aiConfig`: Configuração da IA
- `riskConfig`: Configuração de risco
- `executionConfig`: Configuração de execução
- `dataConfig`: Configuração de dados
- `monitoringConfig`: Configuração de monitoramento

### AIConfig

Configuração do módulo de IA:
- `minConfidenceThreshold`: Threshold mínimo de confiança (default: 0.65)
- `modelType`: Tipo de modelo (default: "lstm_quantum_hybrid")
- `enablePatternRecognition`: Habilita reconhecimento de padrões (default: true)
- `enablePricePrediction`: Habilita predição de preço (default: true)
- `enableRiskAssessment`: Habilita avaliação de risco (default: true)
- `predictionHorizonSeconds`: Horizonte de predição em segundos (default: 300)

### RiskConfig

Configuração do gerenciador de risco:
- `maxRiskPerTrade`: Risco máximo por trade (default: 0.02)
- `maxDailyRisk`: Risco máximo diário (default: 0.10)
- `maxDrawdownPercent`: Drawdown máximo permitido (default: 0.20)
- `riskLevel`: Nível de risco (default: MODERATE)
- `enableStopLoss`: Habilita stop loss (default: true)
- `enableTakeProfit`: Habilita take profit (default: true)
- `enableTrailingStop`: Habilita trailing stop (default: true)

### ExecutionConfig

Configuração do executor:
- `maxSlippagePercent`: Slippage máximo em percentual (default: 5)
- `maxExecutionDelayMs`: Delay máximo de execução em ms (default: 100)
- `enablePartialFills`: Habilita preenchimentos parciais (default: true)
- `retryFailedOrders`: Retry de ordens falhas (default: true)
- `maxRetryAttempts`: Tentativas máximas de retry (default: 3)

### DataConfig

Configuração do processador de dados:
- `dataSource`: Fonte de dados (default: "simulated")
- `dataRefreshIntervalMs`: Intervalo de refresh em ms (default: 100)
- `historicalDataPeriods`: Períodos de dados históricos (default: 100)
- `enableRealtimeData`: Habilita dados em tempo real (default: true)
- `subscribedSymbols`: Lista de símbolos inscritos

### MonitoringConfig

Configuração do monitor:
- `healthCheckIntervalSeconds`: Intervalo de health check em segundos (default: 30)
- `cpuThreshold`: Threshold de CPU em percentual (default: 80.0)
- `memoryThreshold`: Threshold de memória em percentual (default: 80.0)
- `errorRateThreshold`: Threshold de taxa de erros (default: 0.05)
- `enableAlerts`: Habilita alertas (default: true)

## 🚀 Exemplo de Uso

```java
// Cria configuração
TradingOrchestratorConfig config = new TradingOrchestratorConfig();
config.setInitialCapital(10000.0);
config.setAnalysisIntervalMs(2000);

// Cria orquestrador
TradingOrchestrator orchestrator = new TradingOrchestrator(config);

// Adiciona listener de eventos
orchestrator.addEventListener((event, data) -> {
    System.out.println("Evento: " + event.getDescription());
});

// Inicia o sistema
orchestrator.start();

// Roda por determinado tempo
Thread.sleep(30000);

// Para o sistema
orchestrator.stop();

// Exibe métricas
System.out.println("Saldo: $" + orchestrator.getAccountBalance());
System.out.println("PnL: $" + orchestrator.getDailyPnL());
```

## 🔮 Próximos Passos

1. **Integração com Corretoras Reais:** Implementar conectores para corretoras específicas
2. **Backtesting:** Adicionar módulo de backtesting para estratégias
3. **Machine Learning Avançado:** Implementar modelos de ML mais sofisticados
4. **Interface Web:** Criar dashboard web para monitoramento
5. **API REST:** Expor API para integração externa
6. **Banco de Dados:** Persistir dados de trades e configurações
7. **Testes Unitários:** Adicionar cobertura de testes completa
8. **Documentação API:** Gerar documentação automática da API

## 📝 Notas

- A arquitetura usa Java 21+ com virtual threads para alta concorrência
- Segue princípios SOLID para design orientado a objetos
- Usa injeção de dependências para testabilidade
- Implementa pub/sub para comunicação entre módulos
- Suporta múltiplos modos de operação para diferentes cenários

## 🔄 Migração da Estrutura Antiga

Para migrar da estrutura antiga (ai_core) para a nova estrutura:

1. **Analisar componentes existentes:** Identificar funcionalidades em cada arquivo
2. **Mapear para novos módulos:** Distribuir funcionalidades pelos novos pacotes
3. **Refatorar código:** Adaptar código para usar novas interfaces
4. **Testar:** Validar funcionalidade após migração
5. **Remover código antigo:** Deletar arquivos obsoletos após validação

Arquivos da pasta `ai_core` a serem migrados:
- `AdvancedAutomationOrchestrator.java` → `TradingOrchestrator.java`
- `IntegratedTradingSystem.java` → Módulos específicos
- `VHALINOR_STRATEGY_TRADER.java` → Módulo de estratégias (a criar)
- `FinancialAGI.java` → `TradingAIEngine.java`
- `VhalinorBrainSystem.java` → Módulo de neurônios (a criar)
