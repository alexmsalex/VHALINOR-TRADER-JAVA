# 🔧 TEMPLATES REUTILIZÁVEIS - PYTHON→JAVA CONVERSION

> **Propósito**: Snippets prontos para copiar/colar durante a conversão
> **Versão**: 1.0
> **Data**: Maio 2026

---

## 📝 TEMPLATE 1: CLASSE JAVA BASE COM LOGGING

```java
package com.vhalinor.modulename;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import java.util.concurrent.*;
import java.util.*;

/**
 * [Descrição da Classe]
 * 
 * @author Vhalinor Team
 * @version 1.0.0
 * @since 2026-05-04
 */
public class ClassName {
    private static final Logger logger = LoggerFactory.getLogger(ClassName.class);
    
    private final ExecutorService executorService;
    private volatile boolean running = true;
    
    /**
     * Construtor padrão
     */
    public ClassName() {
        this.executorService = Executors.newFixedThreadPool(
            Runtime.getRuntime().availableProcessors()
        );
        logger.info("✅ {} inicializado", this.getClass().getSimpleName());
    }
    
    /**
     * Construtor com pool size customizado
     */
    public ClassName(int poolSize) {
        this.executorService = Executors.newFixedThreadPool(poolSize);
        logger.info("✅ {} inicializado com {} threads", 
            this.getClass().getSimpleName(), poolSize);
    }
    
    /**
     * Shutdown gracioso
     */
    public void shutdown() {
        running = false;
        executorService.shutdown();
        try {
            if (!executorService.awaitTermination(5, TimeUnit.SECONDS)) {
                executorService.shutdownNow();
                logger.warn("⚠️ ExecutorService encerrado forçadamente");
            }
        } catch (InterruptedException e) {
            executorService.shutdownNow();
            Thread.currentThread().interrupt();
            logger.error("Erro durante shutdown", e);
        }
        logger.info("✅ {} encerrado", this.getClass().getSimpleName());
    }
    
    public boolean isRunning() {
        return running;
    }
    
    @Override
    public void finalize() {
        if (running) {
            shutdown();
        }
    }
}
```

---

## 📝 TEMPLATE 2: ENUM COM MÉTODOS UTILITÁRIOS

```java
/**
 * Enum com operações adicionais
 */
public enum EnumName {
    VALUE1("value1", 1),
    VALUE2("value2", 2),
    VALUE3("value3", 3);
    
    private final String displayName;
    private final int priority;
    
    EnumName(String displayName, int priority) {
        this.displayName = displayName;
        this.priority = priority;
    }
    
    public String getDisplayName() {
        return displayName;
    }
    
    public int getPriority() {
        return priority;
    }
    
    /**
     * Converte string para enum
     */
    public static EnumName fromString(String value) {
        if (value == null || value.isEmpty()) {
            return VALUE1;
        }
        
        for (EnumName e : EnumName.values()) {
            if (e.displayName.equalsIgnoreCase(value) || e.name().equalsIgnoreCase(value)) {
                return e;
            }
        }
        
        throw new IllegalArgumentException("Valor inválido: " + value);
    }
    
    /**
     * Obtém enum por prioridade
     */
    public static EnumName byPriority(int priority) {
        for (EnumName e : values()) {
            if (e.priority == priority) {
                return e;
            }
        }
        return VALUE1;
    }
    
    /**
     * Lista valores como string
     */
    public static String listValues() {
        return String.join(", ", 
            Arrays.stream(values())
                .map(Enum::name)
                .toArray(String[]::new)
        );
    }
}
```

---

## 📝 TEMPLATE 3: RECORD COM BUILDER

```java
/**
 * Record com Builder Pattern
 */
public record DataClass(
    String id,
    String name,
    double value,
    Optional<String> description,
    LocalDateTime createdAt
) {
    public DataClass {
        if (id == null || id.isEmpty()) {
            throw new IllegalArgumentException("id não pode ser nulo");
        }
        if (createdAt == null) {
            createdAt = LocalDateTime.now();
        }
    }
    
    /**
     * Builder Pattern para criação
     */
    public static class Builder {
        private String id;
        private String name = "";
        private double value = 0.0;
        private Optional<String> description = Optional.empty();
        private LocalDateTime createdAt = LocalDateTime.now();
        
        public Builder id(String id) {
            this.id = id;
            return this;
        }
        
        public Builder name(String name) {
            this.name = name;
            return this;
        }
        
        public Builder value(double value) {
            this.value = value;
            return this;
        }
        
        public Builder description(String description) {
            this.description = Optional.ofNullable(description);
            return this;
        }
        
        public Builder createdAt(LocalDateTime createdAt) {
            this.createdAt = createdAt;
            return this;
        }
        
        public DataClass build() {
            return new DataClass(id, name, value, description, createdAt);
        }
    }
    
    // Uso:
    // DataClass obj = new DataClass.Builder()
    //     .id("1")
    //     .name("Test")
    //     .value(100.0)
    //     .description("A test object")
    //     .build();
}
```

---

## 📝 TEMPLATE 4: ASYNC PROCESSING COM COMPLETABLEFUTURE

```java
/**
 * Processamento assíncrono com CompletableFuture
 */
public CompletableFuture<ResultType> asyncOperation(InputType input) {
    return CompletableFuture.supplyAsync(() -> {
        try {
            logger.info("Iniciando operação assíncrona com: {}", input);
            
            // Simular processamento
            Thread.sleep(100);
            
            ResultType result = performHeavyOperation(input);
            
            logger.info("✅ Operação assíncrona concluída");
            return result;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            logger.error("Operação interrompida", e);
            throw new RuntimeException("Operação interrompida", e);
        } catch (Exception e) {
            logger.error("Erro durante operação assíncrona", e);
            throw new CompletionException(e);
        }
    }, executorService)
    .exceptionally(ex -> {
        logger.error("Exceção não tratada", ex);
        return null;
    });
}

/**
 * Combinar múltiplas operações assíncronas
 */
public CompletableFuture<List<ResultType>> asyncOperationBatch(List<InputType> inputs) {
    List<CompletableFuture<ResultType>> futures = inputs.stream()
        .map(this::asyncOperation)
        .collect(Collectors.toList());
    
    return CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .thenApply(v -> futures.stream()
            .map(CompletableFuture::join)
            .collect(Collectors.toList())
        );
}

/**
 * Uso com tratamento de erro:
 */
public void useAsyncOperation() {
    asyncOperation(inputData)
        .thenAccept(result -> logger.info("Resultado: {}", result))
        .thenApply(r -> r)
        .thenApply(r -> {
            // Processamento adicional
            return processResult(r);
        })
        .exceptionally(ex -> {
            logger.error("Erro capturado", ex);
            return null;
        })
        .join();  // Aguarda resultado (bloqueia)
    
    // Ou com timeout:
    try {
        ResultType result = asyncOperation(inputData)
            .get(5, TimeUnit.SECONDS);
    } catch (TimeoutException e) {
        logger.error("Timeout na operação", e);
    } catch (ExecutionException e) {
        logger.error("Erro na execução", e);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        logger.error("Execução interrompida", e);
    }
}
```

---

## 📝 TEMPLATE 5: ND4J - OPERAÇÕES NUMÉRICAS

```java
import org.nd4j.linalg.api.ndarray.INDArray;
import org.nd4j.linalg.factory.Nd4j;
import org.nd4j.linalg.ops.transforms.Transforms;

/**
 * Operações NumPy → ND4J
 */
public class NumericOperations {
    
    /**
     * Criar arrays
     */
    public static void creatingArrays() {
        // Python: np.array([1, 2, 3, 4, 5])
        INDArray arr1D = Nd4j.create(new float[]{1, 2, 3, 4, 5});
        
        // Python: np.array([[1, 2, 3], [4, 5, 6]])
        INDArray arr2D = Nd4j.create(new float[][]{{1, 2, 3}, {4, 5, 6}});
        
        // Python: np.zeros((3, 3))
        INDArray zeros = Nd4j.zeros(3, 3);
        
        // Python: np.ones((2, 4))
        INDArray ones = Nd4j.ones(2, 4);
        
        // Python: np.random.rand(5, 5)
        INDArray random = Nd4j.rand(5, 5);
        
        // Python: np.arange(0, 10, 2)
        INDArray range = Nd4j.arange(0, 10, 2);
        
        // Python: np.linspace(0, 1, 5)
        INDArray linspace = Nd4j.linspace(0, 1, 5);
    }
    
    /**
     * Operações básicas
     */
    public static void basicOperations() {
        INDArray arr = Nd4j.create(new float[]{1, 2, 3, 4, 5});
        
        // Python: np.sum(arr)
        double sum = arr.sumNumber().doubleValue();
        
        // Python: np.mean(arr)
        double mean = arr.meanNumber().doubleValue();
        
        // Python: np.max(arr)
        double max = arr.maxNumber().doubleValue();
        
        // Python: np.min(arr)
        double min = arr.minNumber().doubleValue();
        
        // Python: np.std(arr)
        INDArray centered = arr.sub(mean);
        INDArray squared = Transforms.pow(centered, 2);
        double std = Math.sqrt(squared.meanNumber().doubleValue());
        
        // Python: arr * 2
        INDArray scaled = arr.mul(2);
        
        // Python: arr + 5
        INDArray shifted = arr.add(5);
    }
    
    /**
     * Operações de matriz
     */
    public static void matrixOperations() {
        INDArray mat1 = Nd4j.create(new float[][]{{1, 2}, {3, 4}});
        INDArray mat2 = Nd4j.create(new float[][]{{5, 6}, {7, 8}});
        
        // Python: np.dot(mat1, mat2)
        INDArray dotProduct = mat1.mmul(mat2);
        
        // Python: mat1.T
        INDArray transpose = mat1.transpose();
        
        // Python: np.linalg.inv(mat1)
        INDArray inverse = Nd4j.getExecutioner().inverse(mat1);
        
        // Python: np.linalg.det(mat1)
        double determinant = Nd4j.getExecutioner().determinant(mat1);
    }
    
    /**
     * Slicing e indexing
     */
    public static void slicingAndIndexing() {
        INDArray arr = Nd4j.create(new float[]{1, 2, 3, 4, 5});
        INDArray matrix = Nd4j.create(new float[][]{{1, 2, 3}, {4, 5, 6}});
        
        // Python: arr[1:4]
        INDArray slice = arr.get(new NDArrayIndex[]{NDArrayIndex.interval(1, 4)});
        
        // Python: matrix[0, :]
        INDArray row = matrix.getRow(0);
        
        // Python: matrix[:, 1]
        INDArray column = matrix.getColumn(1);
        
        // Python: matrix[0, 1]
        double element = matrix.getDouble(0, 1);
    }
    
    /**
     * Broadcasting
     */
    public static void broadcasting() {
        INDArray arr = Nd4j.create(new float[]{1, 2, 3, 4, 5});
        INDArray matrix = Nd4j.create(new float[][]{{1, 2, 3}, {4, 5, 6}});
        
        // Python: arr * 2 (scalar broadcast)
        INDArray result1 = arr.mul(2);
        
        // Python: matrix + arr[:3] (row broadcast)
        INDArray broadcast = matrix.add(arr.get(new NDArrayIndex[]{NDArrayIndex.interval(0, 3)}));
    }
    
    /**
     * Transformações
     */
    public static void transformations() {
        INDArray arr = Nd4j.create(new float[]{-2, -1, 0, 1, 2});
        
        // Python: np.sin(arr)
        INDArray sine = Transforms.sin(arr);
        
        // Python: np.cos(arr)
        INDArray cosine = Transforms.cos(arr);
        
        // Python: np.exp(arr)
        INDArray exponential = Transforms.exp(arr);
        
        // Python: np.log(arr + 3)
        INDArray logarithm = Transforms.log(arr.add(3));
        
        // Python: np.sqrt(arr + 3)
        INDArray squareRoot = Transforms.sqrt(arr.add(3));
        
        // Python: np.abs(arr)
        INDArray absolute = Transforms.abs(arr);
        
        // Python: np.sign(arr)
        INDArray sign = Transforms.sign(arr);
    }
}

// Imports necessários:
import org.nd4j.linalg.indexing.NDArrayIndex;
```

---

## 📝 TEMPLATE 6: TABLESAW - DATAFRAMES

```java
import tech.tablesaw.api.*;
import tech.tablesaw.io.csv.CsvReadOptions;
import java.io.File;

/**
 * Operações Pandas → Tablesaw
 */
public class DataFrameOperations {
    
    /**
     * Criar DataFrames
     */
    public static void creatingDataFrames() {
        // Criar manualmente
        StringColumn nameCol = StringColumn.create("name", "Alice", "Bob", "Charlie");
        IntColumn ageCol = IntColumn.create("age", 25, 30, 35);
        DoubleColumn salaryCol = DoubleColumn.create("salary", 50000, 60000, 75000);
        
        Table df = Table.create()
            .addColumns(nameCol, ageCol, salaryCol);
        
        // Ler CSV
        Table csvTable = Table.read()
            .csv(CsvReadOptions.builder(new File("data.csv")).build());
        
        // Ver dados
        System.out.println(df.print());
    }
    
    /**
     * Seleção e filtragem
     */
    public static void selectingAndFiltering() {
        Table df = Table.create()
            .addColumns(
                StringColumn.create("name", "Alice", "Bob", "Charlie"),
                IntColumn.create("age", 25, 30, 35)
            );
        
        // Python: df[['name']]
        Table selected = df.select("name");
        
        // Python: df[df['age'] > 25]
        Table filtered = df.where(df.numberColumn("age").isGreaterThan(25));
        
        // Python: df[(df['age'] > 25) & (df['age'] < 35)]
        Table filtered2 = df.where(
            df.numberColumn("age").isGreaterThan(25)
                .and(df.numberColumn("age").isLessThan(35))
        );
    }
    
    /**
     * Agregação
     */
    public static void aggregation() {
        Table df = Table.create()
            .addColumns(
                StringColumn.create("category", "A", "A", "B", "B"),
                DoubleColumn.create("value", 10, 20, 30, 40)
            );
        
        // Python: df.groupby('category')['value'].mean()
        Table grouped = df.summarize("value", mean).by("category");
        
        // Python: df['value'].sum()
        double sum = df.numberColumn("value").sum();
        
        // Python: df['value'].mean()
        double mean_val = df.numberColumn("value").mean();
        
        // Python: df['value'].max()
        double max_val = df.numberColumn("value").max();
    }
    
    /**
     * Operações de coluna
     */
    public static void columnOperations() {
        Table df = Table.create()
            .addColumns(
                StringColumn.create("name", "Alice", "Bob"),
                DoubleColumn.create("salary", 50000, 60000)
            );
        
        // Python: df['salary'] * 1.1
        DoubleColumn increased = df.doubleColumn("salary")
            .multiply(1.1)
            .setName("salary_increased");
        
        // Python: df['name'].str.upper()
        StringColumn uppercase = df.stringColumn("name")
            .map(String::toUpperCase)
            .setName("name_upper");
        
        // Adicionar nova coluna
        df.addColumns(increased, uppercase);
    }
    
    /**
     * Sort e limite
     */
    public static void sortingAndLimiting() {
        Table df = Table.create()
            .addColumns(
                StringColumn.create("name", "Alice", "Bob", "Charlie"),
                IntColumn.create("age", 25, 30, 35)
            );
        
        // Python: df.sort_values('age')
        Table sorted = df.sortAscendingOn("age");
        
        // Python: df.sort_values('age', ascending=False)
        Table sortedDesc = df.sortDescendingOn("age");
        
        // Python: df.head(2)
        Table head = df.first(2);
        
        // Python: df.tail(2)
        Table tail = df.last(2);
    }
    
    /**
     * Merge/Join
     */
    public static void joining() {
        Table df1 = Table.create()
            .addColumns(
                IntColumn.create("id", 1, 2),
                StringColumn.create("name", "Alice", "Bob")
            );
        
        Table df2 = Table.create()
            .addColumns(
                IntColumn.create("id", 1, 2),
                DoubleColumn.create("salary", 50000, 60000)
            );
        
        // Python: pd.merge(df1, df2, on='id')
        Table joined = df1.joinOn("id").inner(df2);
    }
    
    /**
     * Salvar
     */
    public static void saving() {
        Table df = Table.create()
            .addColumns(StringColumn.create("name", "Alice", "Bob"));
        
        // Salvar como CSV
        df.write().csv("output.csv");
        
        // Salvar como JSON
        df.write().json("output.json");
    }
}
```

---

## 📝 TEMPLATE 7: EXCEPTION HANDLING

```java
/**
 * Tratamento de exceções (Python try/except → Java try/catch)
 */
public class ExceptionHandling {
    
    /**
     * Try/catch básico
     */
    public void basicTryCatch() {
        try {
            String result = riskyOperation();
            logger.info("Resultado: {}", result);
        } catch (SpecificException e) {
            logger.error("Erro esperado: {}", e.getMessage(), e);
        } catch (Exception e) {
            logger.error("Erro inesperado", e);
        }
    }
    
    /**
     * Try-with-resources (Python: with statement)
     */
    public void tryWithResources() {
        try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"));
             BufferedWriter writer = new BufferedWriter(new FileWriter("output.txt"))) {
            
            String line;
            while ((line = reader.readLine()) != null) {
                writer.write(line);
                writer.newLine();
            }
        } catch (IOException e) {
            logger.error("Erro I/O", e);
        }
        // Recursos são automaticamente fechados
    }
    
    /**
     * Try/catch/finally (Python: try/except/finally)
     */
    public void tryFinally() {
        Connection conn = null;
        try {
            conn = DriverManager.getConnection("jdbc:mysql://localhost/db");
            Statement stmt = conn.createStatement();
            stmt.execute("SELECT * FROM users");
        } catch (SQLException e) {
            logger.error("Erro SQL", e);
        } finally {
            if (conn != null) {
                try {
                    conn.close();
                } catch (SQLException e) {
                    logger.error("Erro ao fechar conexão", e);
                }
            }
        }
    }
    
    /**
     * Custom exception
     */
    public static class CustomException extends Exception {
        public CustomException(String message) {
            super(message);
        }
        
        public CustomException(String message, Throwable cause) {
            super(message, cause);
        }
    }
    
    /**
     * Propagação de exceção (Python: raise)
     */
    public void propagateException() throws CustomException {
        if (someCondition()) {
            throw new CustomException("Condição de erro atingida");
        }
    }
    
    private boolean someCondition() {
        return true;
    }
    
    private String riskyOperation() throws Exception {
        throw new RuntimeException("Erro!");
    }
}
```

---

## 📝 TEMPLATE 8: STREAM API (Functional Programming)

```java
import java.util.*;
import java.util.stream.Collectors;

/**
 * Python list comprehensions / lambdas → Java Streams
 */
public class StreamOperations {
    
    /**
     * Filter (Python: [x for x in list if condition])
     */
    public List<Integer> filter() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        
        // Python: [x for x in numbers if x > 5]
        return numbers.stream()
            .filter(x -> x > 5)
            .collect(Collectors.toList());
    }
    
    /**
     * Map (Python: [func(x) for x in list])
     */
    public List<Integer> map() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
        // Python: [x * 2 for x in numbers]
        return numbers.stream()
            .map(x -> x * 2)
            .collect(Collectors.toList());
    }
    
    /**
     * Reduce (Python: functools.reduce)
     */
    public int reduce() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
        // Python: sum(numbers)
        return numbers.stream()
            .reduce(0, Integer::sum);
    }
    
    /**
     * Combinações
     */
    public Map<String, Integer> complexOperations() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        
        // Python: {k: v for k, v in enumerate([x**2 for x in numbers if x % 2 == 0])}
        return numbers.stream()
            .filter(x -> x % 2 == 0)           // Filtra pares
            .map(x -> x * x)                   // Eleva ao quadrado
            .collect(Collectors.toMap(        // Cria mapa
                v -> "num_" + v,
                v -> v
            ));
    }
    
    /**
     * Group by (Python: groupby)
     */
    public Map<String, List<Integer>> groupBy() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        
        // Python: {k: list(g) for k, g in itertools.groupby(...)}
        return numbers.stream()
            .collect(Collectors.groupingBy(
                x -> x % 2 == 0 ? "even" : "odd"
            ));
    }
    
    /**
     * Sort (Python: sorted)
     */
    public List<String> sortStream() {
        List<String> words = Arrays.asList("apple", "banana", "cherry", "date");
        
        // Python: sorted(words, key=len)
        return words.stream()
            .sorted(Comparator.comparingInt(String::length))
            .collect(Collectors.toList());
    }
    
    /**
     * Any/All (Python: any, all)
     */
    public void anyAll() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
        // Python: any(x > 3 for x in numbers)
        boolean hasGreaterThan3 = numbers.stream()
            .anyMatch(x -> x > 3);
        
        // Python: all(x > 0 for x in numbers)
        boolean allPositive = numbers.stream()
            .allMatch(x -> x > 0);
        
        logger.info("Has > 3: {}, All positive: {}", hasGreaterThan3, allPositive);
    }
}
```

---

## 📝 TEMPLATE 9: LOGGING COM SLF4J

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * Logging (Python logging → SLF4J)
 */
public class LoggingExample {
    private static final Logger logger = LoggerFactory.getLogger(LoggingExample.class);
    
    public void loggingLevels() {
        // DEBUG - Informações detalhadas para diagnóstico
        logger.debug("Debug message: {}", "detailed info");
        
        // INFO - Informações gerais
        logger.info("Sistema iniciado com sucesso");
        
        // WARN - Avisos
        logger.warn("Configuração não encontrada, usando padrão");
        
        // ERROR - Erros recuperáveis
        logger.error("Erro ao conectar ao banco de dados", new Exception("Connection failed"));
        
        // Condicional (evitar criação desnecessária de strings)
        if (logger.isDebugEnabled()) {
            logger.debug("Debug with expensive computation: {}", expensiveOperation());
        }
    }
    
    public void loggingWithContext() {
        String userId = "user123";
        String action = "login";
        
        logger.info("User {} performed action: {}", userId, action);
        logger.error("Error for user {}: {}", userId, "Authentication failed");
    }
    
    public void loggingWithException() {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            logger.error("Operação matemática falhou", e);  // Stack trace incluído
        }
    }
    
    private String expensiveOperation() {
        return "expensive result";
    }
}

/**
 * logback.xml - Configuração (em src/main/resources/)
 */
/*
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- Console Appender -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss} [%-5level] %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <!-- File Appender -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/app.log</file>
        <encoder>
            <pattern>%d{ISO8601} [%-5level] %logger{36} - %msg%n</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/app-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
    </appender>
    
    <!-- Root Logger -->
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>
    
    <!-- Module-specific -->
    <logger name="com.vhalinor.core" level="DEBUG">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </logger>
</configuration>
*/
```

---

## 📝 TEMPLATE 10: TESTES COM JUNIT 5

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.DisplayName;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/**
 * Testes JUnit 5
 */
@DisplayName("Testes de CoreSystem")
public class CoreSystemTest {
    
    private CoreSystem system;
    
    @BeforeEach
    public void setUp() {
        system = new CoreSystem();
    }
    
    @AfterEach
    public void tearDown() {
        system.shutdown();
    }
    
    @Test
    @DisplayName("Sistema deve inicializar corretamente")
    public void testSystemInitialization() {
        // Arrange (não necessário aqui)
        
        // Act
        boolean isRunning = system.isRunning();
        
        // Assert
        assertTrue(isRunning, "Sistema deve estar rodando após inicialização");
    }
    
    @Test
    @DisplayName("Deve calcular média corretamente")
    public void testCalculateAverage() {
        double[] values = {1.0, 2.0, 3.0, 4.0, 5.0};
        double expected = 3.0;
        
        double actual = system.calculateAverage(values);
        
        assertEquals(expected, actual, 0.01, "Média deve ser 3.0");
    }
    
    @Test
    @DisplayName("Deve lançar exceção para valores nulos")
    public void testNullValues() {
        assertThrows(NullPointerException.class, () -> {
            system.processData(null);
        }, "Deve lançar NPE para null");
    }
    
    @Test
    @DisplayName("Deve processar lista vazia")
    public void testEmptyList() {
        List<Integer> empty = Collections.emptyList();
        
        assertDoesNotThrow(() -> {
            system.processData(empty);
        });
    }
    
    @Test
    @DisplayName("Testes parametrizados")
    @org.junit.jupiter.params.ParameterizedTest
    @org.junit.jupiter.params.provider.ValueSource(ints = {1, 3, 5, -3, -5})
    public void testOddNumbers(int number) {
        assertTrue(system.isOdd(number), number + " deveria ser ímpar");
    }
}
```

---

## 🔄 CHECKLIST DE CONVERSÃO RÁPIDA

Copiar e colar para cada arquivo:

```
[ ] Arquivo criado: ClassName.java
[ ] Package declarado: com.vhalinor.modulename
[ ] Imports organizados
[ ] Todos os enums convertidos
[ ] Dataclasses → Records
[ ] Métodos async → CompletableFuture
[ ] Logging com SLF4J
[ ] Exception handling completo
[ ] JavaDoc adicionado
[ ] Teste JUnit criado
[ ] Compilação sem erros (mvn compile)
[ ] Teste passa (mvn test)
[ ] pom.xml atualizado com dependências
[ ] Commit: "Convert [arquivo_python] to Java"
```

---

## 📚 CONVERSÃO RÁPIDA - RESUMO

| Padrão Python | Java | Template |
|---|---|---|
| `def func():` | `public static Type func()` | Template 1 |
| `class Cls(Enum):` | `public enum Cls` | Template 2 |
| `@dataclass` | `public record Cls(...)` | Template 3 |
| `async def func():` | `public CompletableFuture<T>` | Template 4 |
| `np.array()` | `Nd4j.create()` | Template 5 |
| `pd.DataFrame()` | `Table.create()` | Template 6 |
| `try/except/finally` | `try/catch/finally` | Template 7 |
| `[x for x in list]` | `.stream().map()` | Template 8 |
| `logging.info()` | `logger.info()` | Template 9 |
| `unittest` | `JUnit 5 @Test` | Template 10 |

