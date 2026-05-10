# Arquitetura Modular - Vhalinor-IAG Trader

## 📐 Estrutura de Pacotes

```
com.vhalinor
├── core              # Núcleo do sistema
│   ├── config        # Configurações
│   ├── exceptions    # Exceções customizadas
│   └── utils         # Utilitários
├── data              # Infraestrutura de dados
│   ├── collectors    # Coleta de dados (WebSocket/REST)
│   ├── storage       # TimescaleDB/InfluxDB
│   ├── preprocessing # Pré-processamento
│   └── features      # Engenharia de features
├── ml                # Aprendizado de máquina
│   ├── dl            # Deep Learning (DL4J)
│   ├── rl            # Reinforcement Learning
│   ├── evolution     # Algoritmos genéticos
│   └── models        # Modelos treinados
├── trading           # Módulo de trading
│   ├── strategies    # Estratégias de trading
│   ├── execution     # Execução de ordens
│   ├── risk          # Gerenciamento de risco
│   └── backtest      # Backtesting
├── monitoring        # Monitoramento
│   ├── metrics       # Métricas (Micrometer)
│   ├── alerts        # Sistema de alertas
│   └── dashboard     # Dashboard
├── security          # Segurança
│   ├── auth          # Autenticação
│   ├── crypto        # Criptografia
│   └── rbac          # Controle de acesso
└── api               # APIs externas
    ├── rest          # REST API (Spring Boot)
    └── websocket     # WebSocket
```

## 🔄 Comunicação Entre Módulos

### Core → Todos
Fornece configurações, exceções e utilitários compartilhados.

### Data → ML
Fornece dados processados e features para treinamento de modelos.

### ML → Trading
Fornece previsões e sinais de trading para execução.

### Trading → Monitoring
Envia métricas de execução e performance para monitoramento.

### Security → Todos
Prove autenticação e autorização para todos os módulos.

### API → Todos
Expõe funcionalidades via REST/WebSocket para sistemas externos.

## 📦 Dependências por Módulo

### Core
- SLF4J + Logback
- Apache Commons
- Jackson (JSON)
- Configuration (YAML/Properties)

### Data
- Java-WebSocket / Netty
- Apache HttpClient
- TimescaleDB JDBC / InfluxDB Java Client
- Apache Commons Math
- ta4j

### ML
- Deeplearning4j (DL4J)
- ND4J
- rl4j
- Jenetics (algoritmos genéticos)

### Trading
- ta4j
- Java-WebSocket / Netty
- Apache HttpClient
- FIX Protocol (QuickFIX/J)

### Monitoring
- Micrometer
- Prometheus
- Spring Boot Actuator
- Grafana (via API)

### Security
- Spring Security
- BCrypt / Argon2
- JCEKS / AWS KMS
- Google Authenticator (TOTP)

### API
- Spring Boot
- Spring Web
- Spring WebSocket
- Jackson

## 🚀 Padrões de Projeto

### 1. Dependency Injection
Usar Spring IoC para injeção de dependências entre módulos.

### 2. Repository Pattern
Data access layer usando padrão Repository.

### 3. Service Layer
Lógica de negócio em serviços separados.

### 4. Strategy Pattern
Estratégias de trading intercambiáveis.

### 5. Observer Pattern
Eventos de monitoramento e alertas.

### 6. Factory Pattern
Criação de modelos e estratégias.

### 7. Singleton Pattern
Componentes únicos (configuração, logging).

## 🔌 Interfaces Principais

### Data Layer
```java
public interface DataCollector {
    void start();
    void stop();
    Stream<MarketData> getDataStream();
}

public interface DataStorage {
    void store(MarketData data);
    List<MarketData> query(TimeRange range);
}
```

### ML Layer
```java
public interface Model {
    void train(Dataset dataset);
    Prediction predict(Features features);
    void save(String path);
    void load(String path);
}

public interface RLAgent {
    Action selectAction(State state);
    void update(State state, Action action, Reward reward);
}
```

### Trading Layer
```java
public interface TradingStrategy {
    Signal generateSignal(MarketData data);
    PositionSize calculatePositionSize(Signal signal, Portfolio portfolio);
}

public interface OrderExecutor {
    OrderId execute(Order order);
    OrderStatus getStatus(OrderId orderId);
    void cancel(OrderId orderId);
}
```

### Monitoring Layer
```java
public interface MetricsCollector {
    void record(String metric, double value);
    MetricsSnapshot getSnapshot();
}

public interface AlertSystem {
    void sendAlert(Alert alert);
    void registerHandler(AlertHandler handler);
}
```

## 🎯 Responsabilidades por Módulo

### Core
- Gerenciar configurações globais
- Definir exceções customizadas
- Fornecer utilitários compartilhados
- Gerenciar lifecycle da aplicação

### Data
- Coletar dados de mercado em tempo real
- Armazenar dados em banco time-series
- Pré-processar dados (outliers, normalização)
- Gerar features financeiras

### ML
- Treinar modelos de deep learning
- Implementar algoritmos genéticos
- Executar reinforcement learning
- Gerenciar versões de modelos

### Trading
- Implementar estratégias de trading
- Executar ordens em corretoras
- Gerenciar risco (stop-loss, take-profit)
- Realizar backtesting

### Monitoring
- Coletar métricas em tempo real
- Gerar alertas automáticos
- Exibir dashboard interativo
- Registrar logs estruturados

### Security
- Autenticar usuários
- Autorizar acessos (RBAC)
- Criptografar dados sensíveis
- Gerenciar chaves de API

### API
- Expor endpoints REST
- Gerenciar conexões WebSocket
- Documentar API (OpenAPI)
- Validar requisições

## 📊 Fluxo de Dados

```
[WebSocket/REST APIs]
        ↓
[Data Collectors]
        ↓
[Preprocessing]
        ↓
[Feature Engineering]
        ↓
[ML Models]
        ↓
[Trading Strategies]
        ↓
[Order Execution]
        ↓
[Monitoring & Alerts]
```

## 🔧 Configuração

### application.yml
```yaml
vhalinor:
  data:
    collectors:
      binance:
        enabled: true
        api-key: ${BINANCE_API_KEY}
        api-secret: ${BINANCE_API_SECRET}
    storage:
      type: timescaledb
      url: ${DB_URL}
  ml:
    models:
      path: ./models
      gpu: true
  trading:
    execution:
      mode: simulation # or live
      max-position-size: 0.1
  monitoring:
    metrics:
      enabled: true
      prometheus:
        port: 9090
```

## 🧪 Testes

### Testes Unitários
- Testar cada módulo isoladamente
- Usar mocks para dependências externas
- Cobertura > 80%

### Testes de Integração
- Testar comunicação entre módulos
- Usar Testcontainers para bancos
- Testar APIs externas com WireMock

### Testes de Performance
- Benchmark de latência
- Testes de carga
- Profile de memória

## 📝 Convenções

### Nomenclatura
- Classes: PascalCase
- Métodos: camelCase
- Constantes: UPPER_SNAKE_CASE
- Pacotes: lowercase

### Logging
- Usar SLF4J
- Níveis: ERROR, WARN, INFO, DEBUG, TRACE
- Logs estruturados em JSON

### Documentação
- Javadoc para classes públicas
- README em cada módulo
- Diagramas de arquitetura

---

**Versão:** 1.0.0  
**Data:** 2026-05-10
