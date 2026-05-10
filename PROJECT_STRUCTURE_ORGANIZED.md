# VHALINOR Trading System - Project Structure

## Directory Layout

```
src/
├── main/
│   ├── java/
│   │   └── com/vhalinor/
│   │       ├── VhalinorTraderApplication.java       # Main entry point
│   │       │
│   │       ├── ai/                                   # AI Components
│   │       │   ├── NeuralNetwork.java
│   │       │   ├── LearningEngine.java
│   │       │   └── AIAgent.java
│   │       │
│   │       ├── trading/                              # Trading System
│   │       │   ├── core/                             # Core trading logic
│   │       │   │   ├── AdvancedArbitrageTradingStrategy.java
│   │       │   │   ├── AdvancedForexDataAnalyzer.java
│   │       │   │   ├── AdvancedKernel.java
│   │       │   │   ├── AdvancedBehavioralAnalytics.java
│   │       │   │   ├── AdvancedQuantumRiskAnalyzer.java
│   │       │   │   ├── AdvancedVHALINORRiskAnalytics.java
│   │       │   │   └── AdvancedFinancialDataAnalyzer.java
│   │       │   │
│   │       │   ├── models/                           # Data models
│   │       │   │   ├── AdvancedFinancialAnalysisRecord.java
│   │       │   │   ├── AdvancedMarketData.java
│   │       │   │   └── AdvancedTradingAgent.java
│   │       │   │
│   │       │   ├── ui/                               # User Interface
│   │       │   │   ├── AdvancedAutomationCLI.java
│   │       │   │   └── AdvancedDecisionAlgorithmsApp.java
│   │       │   │
│   │       │   └── ensemble/                         # Ensemble methods
│   │       │       └── AdvancedAISystem.java
│   │       │
│   │       ├── ai_core/                              # Advanced AI Core
│   │       │   └── ArchitectureUltimateVhalinorTraderAI.java
│   │       │
│   │       └── trader/                               # Trading utilities
│   │           ├── exceptionhandling/
│   │           │   └── VhalinorExceptionFramework.java
│   │           └── exceptions/
│   │               └── VhalinorExceptionHandler.java
│   │
│   └── resources/
│       ├── application.yml                           # Application configuration
│       ├── logback.xml                               # Logging configuration
│       └── application.properties                    # Backup properties file
│
├── test/
│   ├── java/
│   │   └── com/vhalinor/
│   │       └── iag/tests/
│   │           └── TestEnhancedInteligenciaArtificialCentral.java
│   │
│   └── resources/

pom.xml                                                 # Maven configuration
```

## Package Structure

- **com.vhalinor** - Main package root
- **com.vhalinor.ai** - AI and machine learning components
- **com.vhalinor.trading.core** - Core trading logic and strategies
- **com.vhalinor.trading.models** - Data models and entities
- **com.vhalinor.trading.ui** - User interface components
- **com.vhalinor.trading.ensemble** - Ensemble learning methods
- **com.vhalinor.ai_core** - Advanced AI components
- **com.vhalinor.trader.exceptionhandling** - Exception handling framework
- **com.vhalinor.trader.exceptions** - Custom exceptions

## Build & Run

```bash
# Build the project
mvn clean package

# Run the application
java -jar target/vhalinor-iag-3.0.0.jar

# Run tests
mvn test

# Skip tests during build
mvn clean package -DskipTests
```

## Key Features

- ✓ Quantum-Enhanced Neural Networks
- ✓ Multi-Strategy Arbitrage Trading
- ✓ Real-time Market Analysis
- ✓ Advanced Risk Management
- ✓ Ensemble AI Methods
- ✓ Behavioral Analytics
- ✓ Exception Handling Framework
