# Observabilidad: coletando métricas de uma aplicação com Prometheus

## Iniciando a aplicação em modo Dev
```bash
java -jar target/forum.jar --spring.profiles.active=test
```

## Iniciando a aplicação em modo Prod
```bash
java -jar -Xms128M -Xmx128M -XX:PermSize=64m -XX:MaxPermSize=128m -Dspring.profiles.active=prod target/forum.jar
```

## Exemplo de métricas 

> http://localhost:8080/actuator/metrics/

**jvm.gc.pause**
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

**hikaricp.connections**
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

## Micrometer: Adequando os dados para o Prometheus

> Micrometer: [Link](https://micrometer.io/)

Adicionando a dependência:
```xml
    <dependency>
			<groupId>io.micrometer</groupId>
			<artifactId>micrometer-registry-prometheus</artifactId>			
		</dependency>
```


Configurando:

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

Exemplo de métricas no formato para o Prometheus:

> [http://localhost:8080/actuator/prometheus](http://localhost:8080/actuator/prometheus)

```properties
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

## Adicionando métricas personalizadas

```java
...

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;

public class AutenticacaoController {

	Counter authUserSuccess;
	Counter authUserErrors;

    public AutenticacaoController(MeterRegistry registry) {
		authUserSuccess = Counter.builder("auth_user_success").description("usuarios autenticados").register(registry);
		authUserErrors = Counter.builder("auth_user_errors").description("erros de login").register(registry);
	}

    ...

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


```

auth_user_sucess
```properties
# HELP auth_user_success_total usuarios autenticados
# TYPE auth_user_success_total counter
auth_user_success_total{application="app-forum-api",} 0.0
```

auth_user_errors
```properties
# HELP auth_user_errors_total erros de login
# TYPE auth_user_errors_total counter
auth_user_errors_total{application="app-forum-api",} 0.0
```

Testando com o Postman
```bash
curl --location 'http://localhost:8080/auth' \
--header 'Conte: application/json' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "moderador@email.com",
    "senha": "123456"
}'
```

Verificando em http://localhost:8080/actuator/prometheus que agora contém 5 erros:
```properties
# HELP auth_user_errors_total erros de login
# TYPE auth_user_errors_total counter
auth_user_errors_total{application="app-forum-api",} 5.0

```

# Utilizando o app em container

> Utilize a branch: app-container.  

```bash
 git checkout app-container
```

Execute:
```bash
 docker-compose up -d   
```

Teste:
```
http://localhost/metrics
```

Prometheus:
```
http://localhost:9090/query
```