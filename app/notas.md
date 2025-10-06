# Observabilidade: Coletando Métricas com Micrometer, Prometheus e Grafana

## 📚 Índice

- [1. Configuração Inicial](#1-configuração-inicial)
- [2. Spring Boot Actuator](#2-spring-boot-actuator)
- [3. Micrometer e Prometheus](#3-micrometer-e-prometheus)
- [4. Métricas Personalizadas](#4-métricas-personalizadas)
- [5. Docker e Container](#5-docker-e-container)
- [6. Tipos de Dados do Prometheus](#6-tipos-de-dados-do-prometheus)
- [7. Tipos de Dados de Consulta](#7-tipos-de-dados-de-consulta)
- [8. PromQL: Seletores, Modificadores e Funções](#8-promql-seletores-modificadores-e-funções)
- [9. Grafana](#9-grafana)

---

## 1. Configuração Inicial

### Iniciando a aplicação em modo Dev
```bash
java -jar target/forum.jar --spring.profiles.active=test
```

### Iniciando a aplicação em modo Prod
```bash
java -jar -Xms128M -Xmx128M -XX:PermSize=64m -XX:MaxPermSize=128m -Dspring.profiles.active=prod target/forum.jar
```

## 2. Spring Boot Actuator

### Endpoint de Métricas

> **URL**: http://localhost:8080/actuator/metrics/

### Exemplo: jvm.gc.pause
```json
{
   "name":"jvm.gc.pause",
   "description":"Time spent in GC pause",
   "baseUnit":"seconds",
   "measurements":[
      {
         "statistic":"COUNT",
         "value":16
      },
      {
         "statistic":"TOTAL_TIME",
         "value":0.096
      },
      {
         "statistic":"MAX",
         "value":0
      }
   ],
   "availableTags":[
      {
         "tag":"cause",
         "values":[
            "G1 Preventive Collection",
            "GCLocker Initiated GC",
            "G1 Evacuation Pause",
            "Metadata GC Threshold"
         ]
      },
      {
         "tag":"action",
         "values":[
            "end of minor GC"
         ]
      }
   ]
}
```

### Exemplo: hikaricp.connections
```json
{
   "name":"hikaricp.connections",
   "description":"Total connections",
   "baseUnit":null,
   "measurements":[
      {
         "statistic":"VALUE",
         "value":10
      }
   ],
   "availableTags":[
      {
         "tag":"pool",
         "values":[
            "HikariPool-1"
         ]
      }
   ]
}
```

## 3. Micrometer e Prometheus

### Configuração do Micrometer

> **Micrometer**: https://micrometer.io/

### Adicionando a dependência:
```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>			
</dependency>
```

### Configuração no application.properties:

```properties
# actuator
management.endpoint.health.show-details=always
management.endpoints.web.exposure.include=health,info,metrics,prometheus

# prometheus
management.metrics.enabled.jvm=true
management.metrics.export.prometheus.enabled=true
management.metrics.distribution.sla.http.server.requests=50ms, 100ms, 200ms, 300ms, 500ms, 1s
management.metrics.tags.application=app-forum-api
```

### Exemplo de métricas no formato Prometheus

**Endpoint Prometheus**: http://localhost:8080/actuator/prometheus

```prometheus
# HELP hikaricp_connections_active Active connections
# TYPE hikaricp_connections_active gauge
hikaricp_connections_active{application="app-forum-api",pool="HikariPool-1",} 0.0
# HELP jdbc_connections_max Maximum number of active connections that can be allocated at the same time.
# TYPE jdbc_connections_max gauge
jdbc_connections_max{application="app-forum-api",name="dataSource",} 10.0
# HELP system_load_average_1m The sum of the number of runnable entities queued to available processors and the number of runnable entities running on the available processors averaged over a period of time
# TYPE system_load_average_1m gauge
system_load_average_1m{application="app-forum-api",} 1.740234375
# HELP process_files_open_files The open file descriptor count
# TYPE process_files_open_files gauge
process_files_open_files{application="app-forum-api",} 20.0
# HELP jdbc_connections_active Current number of active connections that have been allocated from the data source.
# TYPE jdbc_connections_active gauge
jdbc_connections_active{application="app-forum-api",name="dataSource",} 0.0
# HELP jvm_buffer_total_capacity_bytes An estimate of the total capacity of the buffers in this pool
# TYPE jvm_buffer_total_capacity_bytes gauge
jvm_buffer_total_capacity_bytes{application="app-forum-api",id="mapped - 'non-volatile memory'",} 0.0
jvm_buffer_total_capacity_bytes{application="app-forum-api",id="mapped",} 0.0
jvm_buffer_total_capacity_bytes{application="app-forum-api",id="direct",} 8192.0
# HELP jvm_threads_daemon_threads The current number of live daemon threads
# TYPE jvm_threads_daemon_threads gauge
jvm_threads_daemon_threads{application="app-forum-api",} 21.0
# HELP jvm_threads_peak_threads The peak live thread count since the Java virtual machine started or peak was reset
# TYPE jvm_threads_peak_threads gauge
jvm_threads_peak_threads{application="app-forum-api",} 28.0
# HELP jvm_memory_max_bytes The maximum amount of memory in bytes that can be used for memory management
# TYPE jvm_memory_max_bytes gauge
jvm_memory_max_bytes{application="app-forum-api",area="nonheap",id="Compressed Class Space",} 1.073741824E9
jvm_memory_max_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'profiled nmethods'",} 1.22896384E8
jvm_memory_max_bytes{application="app-forum-api",area="heap",id="G1 Survivor Space",} -1.0
jvm_memory_max_bytes{application="app-forum-api",area="heap",id="G1 Old Gen",} 2.147483648E9
jvm_memory_max_bytes{application="app-forum-api",area="nonheap",id="Metaspace",} -1.0
jvm_memory_max_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'non-nmethods'",} 5849088.0
jvm_memory_max_bytes{application="app-forum-api",area="heap",id="G1 Eden Space",} -1.0
jvm_memory_max_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'non-profiled nmethods'",} 1.22912768E8
# HELP jvm_classes_loaded_classes The number of classes that are currently loaded in the Java virtual machine
# TYPE jvm_classes_loaded_classes gauge
jvm_classes_loaded_classes{application="app-forum-api",} 15334.0
# HELP tomcat_sessions_expired_sessions_total  
# TYPE tomcat_sessions_expired_sessions_total counter
tomcat_sessions_expired_sessions_total{application="app-forum-api",} 0.0
# HELP jvm_threads_live_threads The current number of live threads including both daemon and non-daemon threads
# TYPE jvm_threads_live_threads gauge
jvm_threads_live_threads{application="app-forum-api",} 27.0
# HELP system_cpu_count The number of processors available to the Java virtual machine
# TYPE system_cpu_count gauge
system_cpu_count{application="app-forum-api",} 8.0
# HELP tomcat_sessions_alive_max_seconds  
# TYPE tomcat_sessions_alive_max_seconds gauge
tomcat_sessions_alive_max_seconds{application="app-forum-api",} 0.0
# HELP process_uptime_seconds The uptime of the Java virtual machine
# TYPE process_uptime_seconds gauge
process_uptime_seconds{application="app-forum-api",} 24.152
# HELP jvm_gc_pause_seconds Time spent in GC pause
# TYPE jvm_gc_pause_seconds summary
jvm_gc_pause_seconds_count{action="end of minor GC",application="app-forum-api",cause="Metadata GC Threshold",} 2.0
jvm_gc_pause_seconds_sum{action="end of minor GC",application="app-forum-api",cause="Metadata GC Threshold",} 0.013
jvm_gc_pause_seconds_count{action="end of minor GC",application="app-forum-api",cause="G1 Preventive Collection",} 1.0
jvm_gc_pause_seconds_sum{action="end of minor GC",application="app-forum-api",cause="G1 Preventive Collection",} 0.009
jvm_gc_pause_seconds_count{action="end of minor GC",application="app-forum-api",cause="G1 Evacuation Pause",} 12.0
jvm_gc_pause_seconds_sum{action="end of minor GC",application="app-forum-api",cause="G1 Evacuation Pause",} 0.051
# HELP jvm_gc_pause_seconds_max Time spent in GC pause
# TYPE jvm_gc_pause_seconds_max gauge
jvm_gc_pause_seconds_max{action="end of minor GC",application="app-forum-api",cause="Metadata GC Threshold",} 0.009
jvm_gc_pause_seconds_max{action="end of minor GC",application="app-forum-api",cause="G1 Preventive Collection",} 0.009
jvm_gc_pause_seconds_max{action="end of minor GC",application="app-forum-api",cause="G1 Evacuation Pause",} 0.008
# HELP hikaricp_connections_acquire_seconds Connection acquire time
# TYPE hikaricp_connections_acquire_seconds summary
hikaricp_connections_acquire_seconds_count{application="app-forum-api",pool="HikariPool-1",} 2.0
hikaricp_connections_acquire_seconds_sum{application="app-forum-api",pool="HikariPool-1",} 0.0
# HELP hikaricp_connections_acquire_seconds_max Connection acquire time
# TYPE hikaricp_connections_acquire_seconds_max gauge
hikaricp_connections_acquire_seconds_max{application="app-forum-api",pool="HikariPool-1",} 0.0
# HELP hikaricp_connections Total connections
# TYPE hikaricp_connections gauge
hikaricp_connections{application="app-forum-api",pool="HikariPool-1",} 10.0
# HELP hikaricp_connections_usage_seconds Connection usage time
# TYPE hikaricp_connections_usage_seconds summary
hikaricp_connections_usage_seconds_count{application="app-forum-api",pool="HikariPool-1",} 3.0
hikaricp_connections_usage_seconds_sum{application="app-forum-api",pool="HikariPool-1",} 1.758407246223E9
# HELP hikaricp_connections_usage_seconds_max Connection usage time
# TYPE hikaricp_connections_usage_seconds_max gauge
hikaricp_connections_usage_seconds_max{application="app-forum-api",pool="HikariPool-1",} 1.7584072462140002E9
# HELP hikaricp_connections_max Max connections
# TYPE hikaricp_connections_max gauge
hikaricp_connections_max{application="app-forum-api",pool="HikariPool-1",} 10.0
# HELP process_cpu_usage The "recent cpu usage" for the Java Virtual Machine process
# TYPE process_cpu_usage gauge
process_cpu_usage{application="app-forum-api",} 0.07450235068435083
# HELP tomcat_sessions_created_sessions_total  
# TYPE tomcat_sessions_created_sessions_total counter
tomcat_sessions_created_sessions_total{application="app-forum-api",} 0.0
# HELP jvm_gc_live_data_size_bytes Size of old generation memory pool after a full GC
# TYPE jvm_gc_live_data_size_bytes gauge
jvm_gc_live_data_size_bytes{application="app-forum-api",} 0.0
# HELP jvm_gc_max_data_size_bytes Max size of old generation memory pool
# TYPE jvm_gc_max_data_size_bytes gauge
jvm_gc_max_data_size_bytes{application="app-forum-api",} 2.147483648E9
# HELP process_files_max_files The maximum file descriptor count
# TYPE process_files_max_files gauge
process_files_max_files{application="app-forum-api",} 10240.0
# HELP jvm_buffer_count_buffers An estimate of the number of buffers in the pool
# TYPE jvm_buffer_count_buffers gauge
jvm_buffer_count_buffers{application="app-forum-api",id="mapped - 'non-volatile memory'",} 0.0
jvm_buffer_count_buffers{application="app-forum-api",id="mapped",} 0.0
jvm_buffer_count_buffers{application="app-forum-api",id="direct",} 2.0
# HELP jvm_threads_states_threads The current number of threads having NEW state
# TYPE jvm_threads_states_threads gauge
jvm_threads_states_threads{application="app-forum-api",state="runnable",} 8.0
jvm_threads_states_threads{application="app-forum-api",state="waiting",} 11.0
jvm_threads_states_threads{application="app-forum-api",state="terminated",} 0.0
jvm_threads_states_threads{application="app-forum-api",state="timed-waiting",} 8.0
jvm_threads_states_threads{application="app-forum-api",state="blocked",} 0.0
jvm_threads_states_threads{application="app-forum-api",state="new",} 0.0
# HELP hikaricp_connections_creation_seconds_max Connection creation time
# TYPE hikaricp_connections_creation_seconds_max gauge
hikaricp_connections_creation_seconds_max{application="app-forum-api",pool="HikariPool-1",} 0.0
# HELP hikaricp_connections_creation_seconds Connection creation time
# TYPE hikaricp_connections_creation_seconds summary
hikaricp_connections_creation_seconds_count{application="app-forum-api",pool="HikariPool-1",} 0.0
hikaricp_connections_creation_seconds_sum{application="app-forum-api",pool="HikariPool-1",} 0.0
# HELP jvm_gc_memory_allocated_bytes_total Incremented for an increase in the size of the young generation memory pool after one GC to before the next
# TYPE jvm_gc_memory_allocated_bytes_total counter
jvm_gc_memory_allocated_bytes_total{application="app-forum-api",} 7.53926144E8
# HELP tomcat_sessions_rejected_sessions_total  
# TYPE tomcat_sessions_rejected_sessions_total counter
tomcat_sessions_rejected_sessions_total{application="app-forum-api",} 0.0
# HELP hikaricp_connections_idle Idle connections
# TYPE hikaricp_connections_idle gauge
hikaricp_connections_idle{application="app-forum-api",pool="HikariPool-1",} 10.0
# HELP hikaricp_connections_pending Pending threads
# TYPE hikaricp_connections_pending gauge
hikaricp_connections_pending{application="app-forum-api",pool="HikariPool-1",} 0.0
# HELP jdbc_connections_idle Number of established but idle connections.
# TYPE jdbc_connections_idle gauge
jdbc_connections_idle{application="app-forum-api",name="dataSource",} 10.0
# HELP hikaricp_connections_timeout_total Connection timeout total count
# TYPE hikaricp_connections_timeout_total counter
hikaricp_connections_timeout_total{application="app-forum-api",pool="HikariPool-1",} 0.0
# HELP tomcat_sessions_active_max_sessions  
# TYPE tomcat_sessions_active_max_sessions gauge
tomcat_sessions_active_max_sessions{application="app-forum-api",} 0.0
# HELP hikaricp_connections_min Min connections
# TYPE hikaricp_connections_min gauge
hikaricp_connections_min{application="app-forum-api",pool="HikariPool-1",} 10.0
# HELP process_start_time_seconds Start time of the process since unix epoch.
# TYPE process_start_time_seconds gauge
process_start_time_seconds{application="app-forum-api",} 1.758407236171E9
# HELP jvm_memory_used_bytes The amount of used memory
# TYPE jvm_memory_used_bytes gauge
jvm_memory_used_bytes{application="app-forum-api",area="nonheap",id="Compressed Class Space",} 1.0168336E7
jvm_memory_used_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'profiled nmethods'",} 1.2726016E7
jvm_memory_used_bytes{application="app-forum-api",area="heap",id="G1 Survivor Space",} 6291456.0
jvm_memory_used_bytes{application="app-forum-api",area="heap",id="G1 Old Gen",} 2.7943424E7
jvm_memory_used_bytes{application="app-forum-api",area="nonheap",id="Metaspace",} 7.351584E7
jvm_memory_used_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'non-nmethods'",} 1353728.0
jvm_memory_used_bytes{application="app-forum-api",area="heap",id="G1 Eden Space",} 0.0
jvm_memory_used_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'non-profiled nmethods'",} 3637248.0
# HELP jvm_classes_unloaded_classes_total The total number of classes unloaded since the Java virtual machine has started execution
# TYPE jvm_classes_unloaded_classes_total counter
jvm_classes_unloaded_classes_total{application="app-forum-api",} 0.0
# HELP logback_events_total Number of error level events that made it to the logs
# TYPE logback_events_total counter
logback_events_total{application="app-forum-api",level="info",} 23.0
logback_events_total{application="app-forum-api",level="trace",} 0.0
logback_events_total{application="app-forum-api",level="warn",} 1.0
logback_events_total{application="app-forum-api",level="error",} 0.0
logback_events_total{application="app-forum-api",level="debug",} 0.0
# HELP jvm_memory_committed_bytes The amount of memory in bytes that is committed for the Java virtual machine to use
# TYPE jvm_memory_committed_bytes gauge
jvm_memory_committed_bytes{application="app-forum-api",area="nonheap",id="Compressed Class Space",} 1.0354688E7
jvm_memory_committed_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'profiled nmethods'",} 1.277952E7
jvm_memory_committed_bytes{application="app-forum-api",area="heap",id="G1 Survivor Space",} 6291456.0
jvm_memory_committed_bytes{application="app-forum-api",area="heap",id="G1 Old Gen",} 4.718592E7
jvm_memory_committed_bytes{application="app-forum-api",area="nonheap",id="Metaspace",} 7.3924608E7
jvm_memory_committed_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'non-nmethods'",} 2555904.0
jvm_memory_committed_bytes{application="app-forum-api",area="heap",id="G1 Eden Space",} 7.340032E7
jvm_memory_committed_bytes{application="app-forum-api",area="nonheap",id="CodeHeap 'non-profiled nmethods'",} 3670016.0
# HELP jvm_gc_memory_promoted_bytes_total Count of positive increases in the size of the old generation memory pool before GC to after GC
# TYPE jvm_gc_memory_promoted_bytes_total counter
jvm_gc_memory_promoted_bytes_total{application="app-forum-api",} 1.7613824E7
# HELP system_cpu_usage The "recent cpu usage" for the whole system
# TYPE system_cpu_usage gauge
system_cpu_usage{application="app-forum-api",} 0.1858144972720187
# HELP jdbc_connections_min Minimum number of idle connections in the pool.
# TYPE jdbc_connections_min gauge
jdbc_connections_min{application="app-forum-api",name="dataSource",} 10.0
# HELP tomcat_sessions_active_current_sessions  
# TYPE tomcat_sessions_active_current_sessions gauge
tomcat_sessions_active_current_sessions{application="app-forum-api",} 0.0
# HELP jvm_buffer_memory_used_bytes An estimate of the memory that the Java virtual machine is using for this buffer pool
# TYPE jvm_buffer_memory_used_bytes gauge
jvm_buffer_memory_used_bytes{application="app-forum-api",id="mapped - 'non-volatile memory'",} 0.0
jvm_buffer_memory_used_bytes{application="app-forum-api",id="mapped",} 0.0
jvm_buffer_memory_used_bytes{application="app-forum-api",id="direct",} 8193.0
```

## 4. Métricas Personalizadas

### Adicionando Counters Personalizados

```java
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;

public class AutenticacaoController {

    Counter authUserSuccess;
    Counter authUserErrors;

    public AutenticacaoController(MeterRegistry registry) {
        authUserSuccess = Counter.builder("auth_user_success")
            .description("usuarios autenticados")
            .register(registry);
        authUserErrors = Counter.builder("auth_user_errors")
            .description("erros de login")
            .register(registry);
    }

    @PostMapping
    public ResponseEntity<TokenDto> autenticar(@RequestBody @Valid LoginForm form) {
        UsernamePasswordAuthenticationToken dadosLogin = form.converter();
        
        try {
            Authentication authentication = authManager.authenticate(dadosLogin);
            String token = tokenService.gerarToken(authentication); 
            authUserSuccess.increment();
            return ResponseEntity.ok(new TokenDto(token, "Bearer"));
            
        } catch (AuthenticationException e) {
            authUserErrors.increment();
            return ResponseEntity.badRequest().build();
        }
    }
}
```

### Métricas Resultantes

**auth_user_success**
```prometheus
# HELP auth_user_success_total usuarios autenticados
# TYPE auth_user_success_total counter
auth_user_success_total{application="app-forum-api",} 0.0
```

**auth_user_errors**
```prometheus
# HELP auth_user_errors_total erros de login
# TYPE auth_user_errors_total counter
auth_user_errors_total{application="app-forum-api",} 0.0
```

### Testando com cURL
```bash
curl --location 'http://localhost:8080/auth' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "moderador@email.com",
    "senha": "123456"
}'
```

### Verificando Métricas de Erro

Após testes com falha de autenticação, verificando em http://localhost:8080/actuator/prometheus:

```prometheus
# HELP auth_user_errors_total erros de login
# TYPE auth_user_errors_total counter
auth_user_errors_total{application="app-forum-api",} 5.0
```

## 5. Docker e Container

### Utilizando o app em container

> **Nota**: Utilize a branch `app-container`.

```bash
git checkout app-container
```

### Executando com Docker Compose
```bash
docker-compose up -d   
```

### URLs de Acesso

- **Aplicação**: http://localhost/metrics
- **Prometheus**: http://localhost:9090/query
- **Grafana**: http://localhost:3000

## 6. Tipos de Dados do Prometheus

> **Documentação**: https://prometheus.io/docs/concepts/metric_types/

### Anatomia de uma métrica no Prometheus

```prometheus
logback_events_total{application="app-forum-api", instance="app-forum-api:8080", job="app-forum-api", level="info"}
```

**Componentes:**
- **metric name**: `logback_events_total`
- **labels (rótulos)**: `{application="app-forum-api", instance="app-forum-api:8080", job="app-forum-api", level="info"}`
- **sample**: resultado da consulta por métrica

> É através dos rótulos que realizamos as pesquisas de séries temporais.

O Prometheus trabalha com diferentes tipos de dados de métricas:

### 1. Counter (Contador)
- **Descrição**: Valor que só pode aumentar ou ser resetado para zero
- **Uso**: Contagem de eventos, requisições, erros, etc.
- **Características**: 
  - Sempre cresce ou reseta
  - Nunca diminui
  - Útil para calcular taxas

**Exemplos:**
```
http_requests_total{method="GET", status="200"} 1234
errors_total{type="timeout"} 42
```

### 2. Gauge (Medidor)
- **Descrição**: Valor que pode subir ou descer arbitrariamente
- **Uso**: Temperatura, uso de CPU, memória, número de conexões ativas
- **Características**:
  - Pode aumentar ou diminuir
  - Representa valor atual/instantâneo

**Exemplos:**
```prometheus
cpu_usage_percent{cpu="0"} 65.2
memory_usage_bytes{instance="app-1"} 1073741824
active_connections{service="database"} 25
```

### 3. Histogram (Histograma)
- **Descrição**: Amostra observações e as conta em buckets configuráveis
- **Uso**: Latência de requisições, tamanhos de resposta, durações
- **Características**:
  - Múltiplas séries temporais
  - Buckets cumulativos
  - Inclui `_count`, `_sum` e `_bucket`

**Exemplos:**
```prometheus
http_request_duration_seconds_bucket{le="0.1"} 1000
http_request_duration_seconds_bucket{le="0.5"} 1500
http_request_duration_seconds_bucket{le="1.0"} 2000
http_request_duration_seconds_bucket{le="+Inf"} 2100
http_request_duration_seconds_count 2100
http_request_duration_seconds_sum 850.5
```

### 4. Summary (Resumo)
- **Descrição**: Similar ao histogram, mas calcula quantis no lado do cliente
- **Uso**: Latência, tamanhos quando você precisa de percentis específicos
- **Características**:
  - Quantis pré-calculados
  - Inclui `_count` e `_sum`
  - Menos flexível que histogram para agregação

**Exemplos:**
```prometheus
http_request_duration_seconds{quantile="0.5"} 0.232
http_request_duration_seconds{quantile="0.9"} 0.821
http_request_duration_seconds{quantile="0.99"} 1.234
http_request_duration_seconds_count 2100
http_request_duration_seconds_sum 850.5
```

### Labels (Rótulos)

Todos os tipos podem ter labels para adicionar dimensões:

```prometheus
metric_name{label1="value1", label2="value2"} value timestamp
```

**Exemplo:**
```prometheus
http_requests_total{method="GET", endpoint="/api/users", status="200"} 1500
```

### Casos de Uso por Tipo

| Tipo | Quando Usar | Exemplos |
|------|-------------|----------|
| **Counter** | Eventos que só aumentam | Requisições HTTP, erros, bytes enviados |
| **Gauge** | Valores que sobem/descem | CPU, memória, temperatura, filas |
| **Histogram** | Distribuição de valores | Latência, tamanho de resposta |
| **Summary** | Percentis específicos | SLA de latência, tamanhos de arquivo |

### Exemplo Prático no Spring Boot

Para o projeto Spring Boot com Actuator, você verá métricas como:

```prometheus
# Counter
http_server_requests_seconds_count{method="GET",status="200",uri="/actuator/health"} 45

# Gauge  
jvm_memory_used_bytes{area="heap",id="PS Old Gen"} 1.234567E8

# Histogram
http_server_requests_seconds_bucket{le="0.001",method="GET",status="200",uri="/topicos"} 10
```

## 7. Tipos de Dados de Consulta

### 1. Instant Vector (Vetor Instantâneo)
- **Descrição**: Conjunto de séries temporais contendo uma única amostra para cada série temporal em um timestamp específico
- **Formato**: `metric_name{labels} value`
- **Uso**: Valores atuais/mais recentes

**Exemplos:**
```promql
# Consulta
http_requests_total

# Resultado (instant vector)
http_requests_total{method="GET", status="200"} 1234 @1632150000
http_requests_total{method="POST", status="201"} 567 @1632150000
http_requests_total{method="GET", status="404"} 89 @1632150000
```

### 2. Range Vector (Vetor de Intervalo)
- **Descrição**: Conjunto de séries temporais contendo múltiplas amostras ao longo de um período de tempo
- **Formato**: `metric_name{labels}[time_range]`
- **Uso**: Análise de tendências, cálculos de taxa

**Exemplos:**
```promql
# Consulta
http_requests_total[5m]

# Resultado (range vector)
http_requests_total{method="GET", status="200"} 
  1200 @1632149700
  1220 @1632149760
  1234 @1632150000

http_requests_total{method="POST", status="201"}
  550 @1632149700
  560 @1632149760
  567 @1632150000
```

### 3. Scalar (Escalar)
- **Descrição**: Valor numérico simples de ponto flutuante
- **Uso**: Resultado de funções matemáticas, constantes

**Exemplos:**
```promql
# Consulta que retorna scalar
count(up)
# Resultado: 5

# Operação matemática
rate(http_requests_total[5m]) * 60
# Resultado: 12.5 (requests per minute)
```

### 4. String (String)
- **Descrição**: Valor de string simples (raramente usado)
- **Uso**: Principalmente em funções específicas

### Conversões entre Tipos

#### Range Vector → Instant Vector
Funções que convertem range vectors em instant vectors:

```promql
# rate() - taxa por segundo
rate(http_requests_total[5m])

# increase() - aumento total no período
increase(http_requests_total[5m])

# avg_over_time() - média no período
avg_over_time(cpu_usage[10m])

# max_over_time() - valor máximo no período
max_over_time(memory_usage[1h])
```

#### Instant Vector → Scalar
Funções de agregação:

```promql
# sum() - soma de todos os valores
sum(http_requests_total)

# count() - conta quantas séries
count(up == 1)

# avg() - média de todos os valores
avg(cpu_usage)
```

### Exemplos Práticos por Categoria

#### Instant Vector Queries:
```promql
# CPU atual de cada instância
cpu_usage_percent

# Memória atual com filtro
memory_usage_bytes{instance="app-1"}

# Status de saúde
up{job="prometheus"}
```

#### Range Vector Queries:
```promql
# CPU nos últimos 10 minutos
cpu_usage_percent[10m]

# Requisições HTTP na última hora
http_requests_total[1h]

# Latência nos últimos 5 minutos
http_request_duration_seconds[5m]
```

#### Resultados Scalar:
```promql
# Taxa de requisições por segundo
rate(http_requests_total[5m])

# Percentual de instâncias online
(count(up == 1) / count(up)) * 100

# Diferença entre valores
max(memory_usage) - min(memory_usage)
```

### Uso em Dashboards do Grafana

#### Para Gráficos de Linha (Time Series):
```promql
# Instant vector - mostra evolução no tempo
rate(http_requests_total[5m])
```

#### Para Single Stat/Gauge:
```promql
# Scalar - valor único atual
sum(rate(http_requests_total[5m]))
```

#### Para Tabelas:
```promql
# Instant vector - múltiplas séries
cpu_usage_percent
```

### Funções Importantes por Tipo

#### Para Range Vectors:
- `rate()` - Taxa por segundo
- `irate()` - Taxa instantânea
- `increase()` - Aumento total
- `avg_over_time()` - Média no período
- `max_over_time()` - Máximo no período
- `min_over_time()` - Mínimo no período

#### Para Instant Vectors:
- `sum()` - Soma
- `avg()` - Média
- `max()` - Máximo
- `min()` - Mínimo
- `count()` - Contagem
- `topk()` - Top K valores

### Dica Importante

A maioria dos alertas e dashboards usam **instant vectors** porque você quer o valor "atual" ou uma taxa calculada. Range vectors são principalmente usados como entrada para funções que os convertem em instant vectors.

## 8. PromQL: Seletores, Modificadores e Funções

### Seletores (Selectors)

#### Seletor Básico
```promql
# Seleciona todas as séries de uma métrica
http_requests_total

# Resultado: todas as séries com diferentes labels
http_requests_total{method="GET", status="200"}
http_requests_total{method="POST", status="201"}
```

#### Seletores com Labels
```promql
# Igualdade
http_requests_total{method="GET"}

# Desigualdade
http_requests_total{status!="200"}

# Regex (=~)
http_requests_total{status=~"2.*"}

# Regex negativa (!~)
http_requests_total{endpoint!~"/health|/metrics"}

# Múltiplos labels
http_requests_total{method="GET", status="200", instance="app-1"}
```

### Modificadores (Modifiers)

#### Offset (Deslocamento no Tempo)
```promql
# Valor de 5 minutos atrás
http_requests_total offset 5m

# Comparação atual vs. 1 hora atrás
http_requests_total - http_requests_total offset 1h

# Range vector com offset
rate(http_requests_total[5m] offset 10m)
```

#### @ (Timestamp Específico)
```promql
# Valor em timestamp específico
http_requests_total @ 1609459200

# Range vector em timestamp específico
rate(http_requests_total[5m] @ 1609459200)
```

### Funções Principais

#### Funções de Taxa/Rate
```promql
# Taxa por segundo (mais comum)
rate(http_requests_total[5m])

# Taxa instantânea (último ponto)
irate(http_requests_total[5m])

# Aumento total no período
increase(http_requests_total[1h])
```

#### Funções de Agregação
```promql
# Soma de todas as séries
sum(http_requests_total)

# Soma agrupada por label
sum by (method) (http_requests_total)

# Média
avg(cpu_usage_percent)

# Máximo e mínimo
max(memory_usage_bytes)
min(disk_free_bytes)

# Contagem
count(up == 1)  # quantas instâncias estão up
```

#### Funções de Tempo (Over Time)
```promql
# Média nos últimos 10 minutos
avg_over_time(cpu_usage[10m])

# Máximo nas últimas 2 horas
max_over_time(response_time[2h])

# Mínimo no último dia
min_over_time(memory_free[1d])

# Delta (diferença entre primeiro e último valor)
delta(cpu_usage[1h])
```

#### Funções de Ranking
```promql
# Top 5 maiores valores
topk(5, http_requests_total)

# Bottom 3 menores valores
bottomk(3, memory_usage)

# Quantile (percentil)
quantile(0.95, http_request_duration)
```

#### Funções Matemáticas
```promql
# Arredondamento
round(cpu_usage_percent)

# Valor absoluto
abs(temperature_diff)

# Raiz quadrada
sqrt(power_consumption)

# Logaritmo
ln(growth_rate)
```

#### Funções de String/Label
```promql
# Adicionar/modificar labels
label_replace(up, "environment", "prod", "instance", ".*")

# Agrupar labels
group_left (cpu_usage * on(instance) group_left(datacenter) server_info)
```

### Exemplos Práticos Combinados

#### Monitoramento de Aplicação
```promql
# Taxa de erro nos últimos 5 minutos por endpoint
sum by (endpoint) (rate(http_requests_total{status=~"5.*"}[5m]))

# Percentil 95 de latência
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# Comparação de tráfego (agora vs. 1 semana atrás)
sum(rate(http_requests_total[1h])) / sum(rate(http_requests_total[1h] offset 7d))
```

#### Monitoramento de Sistema
```promql
# CPU média por datacenter
avg by (datacenter) (cpu_usage_percent)

# Memória disponível em porcentagem
(memory_free / memory_total) * 100

# Top 5 instâncias com maior uso de disco
topk(5, 100 - (disk_free / disk_total * 100))
```

#### Alertas Comuns
```promql
# Alta taxa de erro (>5%)
sum(rate(http_requests_total{status=~"5.*"}[5m])) / sum(rate(http_requests_total[5m])) > 0.05

# CPU alto por mais de 5 minutos
avg_over_time(cpu_usage[5m]) > 80

# Serviço down
up == 0
```

### Dicas de Uso

1. **Sempre use rate() com counters**: `rate(counter[5m])` não `counter`
2. **Agrupe por labels relevantes**: `sum by (service, method)` para agrupar
3. **Use offset para comparações**: comparar com períodos anteriores
4. **Combine funções**: `avg(rate(http_requests[5m]))` para taxa média

---

## 9. Grafana

### Configurando o Grafana
Crie a pasta:
> mkdir grafana

Ajuste as permissões de gravação:
> chmod 777 grafana

Ajuste o arquivo `docker-compose.yml`:
> vim docker-compose.yml

E adicione o trecho abaixo:
```properties
  grafana-forum-api:
    image: grafana/grafana
    container_name: grafana-forum-api
    volumes:
      - ./grafana:/var/lib/grafana
    restart: unless-stopped
    ports:
      - 3000:3000
    networks:
      - monit
    depends_on:
      - prometheus-forum-api
```

Inicie o docker novamente:
> docker-compose up -d

Para acessar o Grafana com usuário `admin` e senha `admin` e altere a senha a seguir:
> http://localhost:3000/login

Após logar em `Connections > Add new connection` procure por `Prometheus` e `Add new data source` com os dados a seguir:
- `nome`: prometheus
- `connection`: http://prometheus-forum-api:9090

Clique no botão `Sava & Test` para salvar.

### Variáveis no Grafana

#### Por que usar variáveis?

**Problema**: Em sistemas distribuídos você tem múltiplas instâncias, ambientes, regiões, etc.
**Solução**: Variáveis permitem reutilizar um dashboard para diferentes contextos.

#### Benefícios
- **Escalabilidade**: 1 dashboard para N instâncias
- **Eficiência**: Reduz manutenção de múltiplos dashboards  
- **Flexibilidade**: Mudança rápida de contexto (dev→prod)
- **Troubleshooting**: Drill-down eficiente

#### Entendendo Como Configurar Variáveis

##### 1. Acesse Dashboard Settings
```
Dashboard → Settings → Variables → New variable
```

##### 2. Variável Custom (Ambiente)
```
Name: environment
Type: Custom
Custom options: dev,test,prod
Multi-value: ❌
Include All option: ❌
```

##### 3. Variável Query (Instâncias)
```
Name: instance
Type: Query
Query: label_values(up{environment="$environment"}, instance)
Multi-value: ✅
Include All option: ✅
```

##### 4. Variável Query (Serviços)
```
Name: service
Type: Query  
Query: label_values(up{environment="$environment"}, service)
Multi-value: ✅
Include All option: ✅
```

#### Usando Variáveis em Painéis

##### CPU por Instância
```promql
avg by (instance) (cpu_usage{environment="$environment", instance=~"$instance"})
```

##### Requisições HTTP por Serviço
```promql
sum by (service) (rate(http_requests_total{environment="$environment", service=~"$service"}[5m]))
```

##### Taxa de Erro Global
```promql
sum(rate(http_requests_total{status=~"5.*", environment="$environment", service=~"$service"}[5m])) / 
sum(rate(http_requests_total{environment="$environment", service=~"$service"}[5m])) * 100
```

#### Exemplo Prático: Dashboard de Monitoramento

##### Configuração das Variáveis:
1. **environment**: `dev,test,prod`
2. **service**: `label_values(up{environment="$environment"}, service)`
3. **instance**: `label_values(up{environment="$environment", service=~"$service"}, instance)`

##### Painéis com Variáveis:

**1. Painel: Uptime por Serviço**
```promql
up{environment="$environment", service=~"$service"}
```

**2. Painel: Memória JVM**
```promql
jvm_memory_used_bytes{environment="$environment", instance=~"$instance", area="heap"}
```

**3. Painel: Top 5 Endpoints com Mais Requisições**
```promql
topk(5, sum by (uri) (rate(http_server_requests_seconds_count{environment="$environment", instance=~"$instance"}[5m])))
```

#### Resultado Prático
- **Sem variáveis**: 3 ambientes × 5 serviços = **15 dashboards**
- **Com variáveis**: **1 dashboard** reutilizável

#### Dicas Importantes
- Use regex `=~` para multi-value: `instance=~"$instance"`
- Ordem das variáveis importa (dependências)
- Teste queries antes de criar painéis
- Use `Include All` quando apropriado


### Criando o Dashboard
### Criando uma pasta para armazenar os dashs do projeto

Acesse o caminho a seguir e adicione `dash-forum-api`:
```
Dashboard > New > New Folder
```

#### Criando o Dashboard
Em `Dashboards > dash-forum-api` clique no botão `New > New Dashboard`, então clique em `Settings` e em `Title`entre com o valor `dash-forum-api`. Depois clique em `Save dashboard`.

#### Adicionando Váriaveis ao nosso projeto

Clique em `Variables` em `Settings` no dash `dash-forum-api`.

#### Criando a váriavel ***application***:
- type: query
- name: application
- label: application
- data source: prometheus
- query type: label values
- label: application

Salve e volte a `Variables` para adicionar novas variaveis.

![](./images/variables.png)

#### Criando uma Row e Adicionando Paineis

![](./images/dash_1.png)
1. Em `dash-api-forum` adicione a `Row` ***API Basic***
2. Depois adicione as méticas:
    - **process_uptime_seconds**:
        - Visualization: Stat
        - process_uptime_seconds{application="$application", instance="$instance", job="app-forum-api"}
        - Title: Uptime
        - Description: API Uptime
        - Graph mode: None
        - Unit: Duration(hh:mm:ss)
        - Threshold: Base (Azul)
    - **process_start_time_seconds**:
        - Visualization: Stat
        - process_start_time_seconds{application="$application", instance="$instance", job="app-forum-api"} * 1000
        - Title: Start Time
        - Description: Hora de inicialização da API
        - Graph mode: None
        - Unit: Datetime ISO
        - Threshold: Base (Azul)
3. Então arreste os paineis para dentro da `Row API Basic`


## 📚 Referências

- **Prometheus Documentation**: https://prometheus.io/docs/
- **Micrometer**: https://micrometer.io/
- **PromQL (Queries Prometheus)**: https://prometheus.io/docs/prometheus/latest/querying/

