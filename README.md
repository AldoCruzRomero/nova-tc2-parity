# ⚡ Nova (Teamcore One) vs tc2: Matriz Exhaustiva de Paridad

> **Documento base:** *Tareas tc2 vs Nova: documento técnico y casos de prueba* (26-nov-2026).  
> **Total funcionalidades y brechas documentadas:** 49  
> **Versión interactiva web con buscador y filtros:** [Ver Aplicación Web Interactiva](https://gistpreview.github.io/?9a1c66b36d8cbda010e2c64afdff30a8)

---

## Índice de Dominios
1. [Seguridad Multi-tenant y Plataforma (5)](#1-seguridad-multi-tenant-y-plataforma)
2. [Ciclo de Vida de Tareas y Almacenamiento (4)](#2-ciclo-de-vida-de-tareas-y-almacenamiento)
3. [Tareas de Algoritmo y Reglas de Negocio R1-R10 (12)](#3-tareas-de-algoritmo-y-reglas-de-negocio-r1-r10)
4. [Tipos de Tareas no Soportados en Nova (10)](#4-tipos-de-tareas-no-soportados-en-nova)
5. [Variantes de Ejecución y Carga Masiva (10)](#5-variantes-de-ejecución-y-carga-masiva)
6. [App Móvil, Colaboración y UX en Sala (4)](#6-app-móvil-colaboración-y-ux-en-sala)
7. [Ingesta de Datos y Capa de BI / BigQuery (4)](#7-ingesta-de-datos-y-capa-de-bi--bigquery)

---

## 1. Seguridad Multi-tenant y Plataforma

### [GAP-SEC-01] Aislamiento Multi-tenant Forzado en GET /execution-task/v1/answers/
- **Dominio:** Seguridad y Multi-tenant | **Regla / Referencia:** `Observación O1 / Paso 6`
- **Comportamiento en tc2:** Aislamiento estricto por base de datos independiente por tenant. Ningún request puede consultar datos de otra empresa. (`corex/api/tareas_sincronizar.py; DB routing multi-tenant tc2`)
- **Brecha y Gotcha en Nova:** Fuga de datos crítica: router.py:450 filtra únicamente si se proporciona el parámetro opcional query 'company'. En prueba en QA con x-teamcore-tenant: qadiageo.cl, devolvió 985 respuestas de las cuales 574 pertenecían a qacarozzi.cl (org 6). (`tc4-execution-task-service / router.py:450; Medición en QA 26-nov-2026`)
- **Impacto Operativo / Riesgo Técnico:** Vulnerabilidad de fuga de datos sensibles y respuestas entre clientes competidores en producción.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un usuario autenticado para el tenant A, CUANDO ejecute GET /execution-task/v1/answers/, ENTONCES el backend debe inyectar obligatoriamente un filtro de base de datos tenant = A derivado del contexto de autenticación.
2. DADO que el request omite el parámetro query 'company' o envía una empresa distinta a su tenant, CUANDO se ejecute la consulta, ENTONCES el servicio debe ignorar o rechazar el intento y jamás retornar registros de otros tenants.
3. DADO un intento explícito de acceder a respuestas de otro tenant manipulando parámetros, ENTONCES el sistema debe responder HTTP 403 Forbidden y registrar un log de auditoría de seguridad.

---

### [GAP-SEC-02] Validación de Pertenencia de Organización en GET /execution-task/v1/tasks/
- **Dominio:** Seguridad y Multi-tenant | **Regla / Referencia:** `Observación O2 / Paso 5`
- **Comportamiento en tc2:** El usuario solo puede listar tareas pertenecientes a los clientes y locales donde tiene asignación activa. (`corex/api/tareasv2.py:120-185`)
- **Brecha y Gotcha en Nova:** Fuga de tareas entre tenants: Con el token JWT de un usuario de Diageo (org 5), pasando el header x-teamcore-tenant: qacarozzi.cl, el endpoint devolvió 190 tareas de Carozzi (org 6) sin verificar pertenencia. (`tc4-execution-task-service / tasks_api.py; Medición en QA 26-nov-2026`)
- **Impacto Operativo / Riesgo Técnico:** Exposición no autorizada de planes de negocio, surtido y precios de competidores entre cadenas.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un token JWT emitido para una organización X, CUANDO el cliente envíe una petición con header x-teamcore-tenant o x-teamcore-organization-id correspondiente a una organización Y (donde X != Y), ENTONCES el gateway o servicio debe responder HTTP 403 Forbidden.
2. DADO el listado de tareas en GET /tasks/, ENTONCES la consulta en MongoDB debe aplicar un filtro inmutable organization_id = JWT.org_id garantizado a nivel de repositorio.

---

### [GAP-PLT-01] Normalización de Tenant IDs con Guión Bajo vs Punto (DLQ Mismatch)
- **Dominio:** Seguridad y Multi-tenant | **Regla / Referencia:** `Observación O3 / Paso 5`
- **Comportamiento en tc2:** Estandarización única del identificador de tenant en toda la arquitectura. (`teamcore/base.py; corex/models.py`)
- **Brecha y Gotcha en Nova:** Desincronización de nomenclatura: config-service acepta x-teamcore-tenant: devloreal_cl (201) y guarda la tarea con guión bajo. Sin embargo, tc4-actions reemplaza '_' por '.' buscando 'devloreal.cl', falla al buscar store_role y envía el bundle al Dead Letter Queue (tc4-actions-dlq-stream). (`tc4-actions / event_service_publisher.go:174-176; store_roles_repository.go`)
- **Impacto Operativo / Riesgo Técnico:** Pérdida silenciosa de respuestas operativas que quedan atrapadas en la cola de errores sin procesar.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el ingreso de un request en config-service o en el gateway, CUANDO se valide el header x-teamcore-tenant, ENTONCES debe normalizarse a un formato canónico estricto (rechazando o transformando variantes antes de persistir).
2. DADO un tenant registrado, CUANDO tc4-actions consulte la colección store_roles, ENTONCES debe utilizar exactamente el mismo formato canónico persistido por config-service.
3. DADO un bundle en proceso de guardado, CUANDO exista discrepancia de formato, ENTONCES no debe descartarse a DLQ sin antes intentar la resolución con el identificador canónico del resolver.

---

### [GAP-PLT-02] Enrutamiento y VirtualService de execution-algorithm-service
- **Dominio:** Seguridad y Multi-tenant | **Regla / Referencia:** `Observación O8 / Paso 2`
- **Comportamiento en tc2:** Endpoints y crons de algoritmo expuestos y accesibles según topología de red. (`gae_deployment/gae-server/cron/teamcore-multi-2/cron.yaml`)
- **Brecha y Gotcha en Nova:** En dev no existe VirtualService para execution-algorithm-service; en QA la llamada a 4 prefijos distintos del gateway (execution-algorithm-service/v1, execution-algorithm/v1, algorithm/v1, execution-algorithm-service) devolvió HTTP 404. (`tc4-infra / Istio VirtualServices en dev-gke-01 y qa-gke-01`)
- **Impacto Operativo / Riesgo Técnico:** Inaccesibilidad del servicio de algoritmos desde el gateway externo o pipelines automatizados.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el clúster de Kubernetes en dev y qa, CUANDO se despliegue tc4-execution-algorithm-service, ENTONCES debe configurarse su correspondiente VirtualService en Istio apuntando a la ruta canónica /execution-algorithm/v1/.
2. DADO un cliente autenticado o cron interno invocando POST /execution-algorithm/v1/algorithm/process, ENTONCES el gateway debe enrutar la petición correctamente al pod del servicio sin arrojar 404.

---

### [GAP-PLT-03] Inyección de Metadatos gRPC Inter-servicio (x-teamcore-organization-id)
- **Dominio:** Seguridad y Multi-tenant | **Regla / Referencia:** `Casos A1 Dev y A1 QA / Paso 2`
- **Comportamiento en tc2:** Las consultas internas de catálogos y tareas comparten el contexto del tenant en la sesión de base de datos. (`corex/api/tareas_diarias.py:440-470`)
- **Brecha y Gotcha en Nova:** Bloqueo total de algoritmo: POST /algorithm/process en dev y qa falló con 'GetCatalogDetails … Missing required metadata header: x-teamcore-organization-id'. Al llamar gRPC de algorithm-service a config-service/catalog-service no se propagan los headers de contexto. (`tc4-execution-algorithm-service / algorithm_service.go:251; gRPC metadata context`)
- **Impacto Operativo / Riesgo Técnico:** 0 tareas de algoritmo creadas en toda la historia de dev y qa. Ningún proceso de algoritmo puede finalizar exitosamente.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el cliente gRPC en tc4-execution-algorithm-service, CUANDO invoque métodos como GetCatalogDetails en config-service o catalog-service, ENTONCES debe inyectar en el metadata del contexto gRPC los headers requeridos: x-teamcore-organization-id, x-teamcore-tenant y x-teamcore-user-id.
2. DADO un proceso de algoritmo iniciado con organization_id: 16, CUANDO llame a GetCatalogDetails, ENTONCES config-service debe autenticar la llamada interna y retornar el catálogo sin fallar por headers faltantes.
3. DADO el pipeline de algoritmo en ejecución, CUANDO finalice la llamada de catálogo, ENTONCES el estado del proceso en algorithm_task debe pasar de PENDING a COMPLETED.

---


## 2. Ciclo de Vida de Tareas y Almacenamiento

### [GAP-LFC-01] Transición de Estado de Tarea a COMPLETED tras Ingesta de Respuesta
- **Dominio:** Ciclo de Vida de Tareas | **Regla / Referencia:** `Caso C1 / Paso 5 / Detalle 2.2`
- **Comportamiento en tc2:** Cuando un promotor responde una tarea, su estado cambia de asignada a realizada / cerrada (CERRADA). (`corex/api/tareas_sincronizar.py:450-480; models.py`)
- **Brecha y Gotcha en Nova:** Estado estancado: task-service inserta la respuesta en task-answers y agrega el ID a answer_ids de la tarea, pero el estado de la tarea no cambia (en Caso C1 sigue en ASSIGNED). (`tc4-execution-task-service / task_service.py; event handlers`)
- **Impacto Operativo / Riesgo Técnico:** Las tareas nunca figuran como completadas en el sistema; reportes y dashboards muestran 0% de cumplimiento.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO una tarea en estado ASSIGNED, CUANDO el servicio procese exitosamente una respuesta válida asociada a dicha tarea, ENTONCES el estado de la tarea debe actualizarse a COMPLETED (o RESOLVED).
2. DADO que la tarea es de medición única, CUANDO pase a COMPLETED, ENTONCES la app móvil no debe permitir reabrirla ni editarla.
3. DADO el cálculo de cumplimiento en dashboards, ENTONCES debe contabilizarse la tarea como realizada.

---

### [GAP-LFC-02] Idempotencia y Bloqueo de Mediciones Múltiples (is_unique_measurement)
- **Dominio:** Ciclo de Vida de Tareas | **Regla / Referencia:** `Caso C2 / Capacidad E6`
- **Comportamiento en tc2:** Tareas marcadas con medición única no aceptan una segunda respuesta en el mismo período/día. (`MA_Bitacora/ajax.py:417; tareas_sincronizar.py:110-125`)
- **Brecha y Gotcha en Nova:** Violación de regla: En dev una tarea con is_unique_measurement=true aceptó un segundo bundle (answer_ids pasó de 6 a 8). En QA se encontraron 3 tareas con medición única respondidas 2 y 3 veces por el usuario 'pterreno'. (`tc4-actions / tc4-execution-task-service; Caso C2 dev/qa`)
- **Impacto Operativo / Riesgo Técnico:** Duplicación de datos en encuestas y sobreescritura errónea de auditorías de góndola.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO una tarea con is_unique_measurement = true que ya cuenta con al menos una respuesta registrada, CUANDO llegue un segundo bundle de respuestas para esa tarea y local, ENTONCES el backend debe rechazar la inserción con error de duplicidad o registrarla como descartada por idempotencia.
2. DADO el array answer_ids en la tarea de MongoDB, ENTONCES su longitud debe mantenerse estrictamente en 1 para tareas de medición única.

---

### [GAP-LFC-03] Validación Estricta de Existencia de Productos del Catálogo al Crear Tareas
- **Dominio:** Ciclo de Vida de Tareas | **Regla / Referencia:** `Caso D3 / Paso 1`
- **Comportamiento en tc2:** Valida que los productos existan en la maestra del cliente antes de crear o asociar planes. (`corex/utils/tareas/create.py:180-195`)
- **Brecha y Gotcha en Nova:** En Caso D3 dev, config-service aceptó un producto inexistente ('NO-EXISTE-999') respondiendo HTTP 201 Created y guardando la configuración corrupta. (`tc4-execution-configuration-service / task_configuration.py`)
- **Impacto Operativo / Riesgo Técnico:** Creación de tareas fantasmas sobre SKUs que no existen en el catálogo, que luego fallan en la app o en BigQuery.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un payload de creación de configuración de tarea con una lista de productos, CUANDO config-service procese el lote, ENTONCES debe validar cada ID de producto contra el catálogo del tenant.
2. DADO que uno o más productos no existen en el catálogo, ENTONCES la creación debe fallar con HTTP 422 Unprocessable Entity indicando los SKUs no encontrados.

---

### [GAP-LFC-04] Manejo de Imágenes Inexistentes en Exhibiciones Adicionales (PENDING_IMAGE)
- **Dominio:** Ciclo de Vida de Tareas | **Regla / Referencia:** `Caso Q3 / Capacidad V11`
- **Comportamiento en tc2:** Si la foto falla o no se sube, se guarda la medición con marca de foto pendiente o sin foto pero se procesa el registro. (`corex/api/tareas_sincronizar.py:1000-1140`)
- **Brecha y Gotcha en Nova:** En Caso Q3 dev, bundles de exhibición adicional con imageId inexistente quedaron silenciados en estado PENDING_IMAGE sin publicar mensajes a execution-task-service-stream ni action-task-save-response-service-stream. (`tc4-actions / additional_exhibition.go:53-55; additional_exhibition_service.go`)
- **Impacto Operativo / Riesgo Técnico:** Exhibiciones adicionales tomadas por promotores se pierden completamente si la imagen tarda en sincronizarse o tiene un ID huérfano.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un registro de exhibición adicional donde la imagen está en proceso de subida, CUANDO se reciba la metadata en tc4-actions, ENTONCES debe guardarse el registro de la exhibición y programarse un evento de reconciliación de imagen.
2. DADO que la imagen nunca se sube tras cumplirse un TTL máximo, ENTONCES el registro debe transicionar a 'GUARDADO_SIN_FOTO' y publicarse al stream para no perder los datos del mueble y productos.

---


## 3. Tareas de Algoritmo y Reglas de Negocio R1-R10

### [GAP-ALG-01] Filtrado y Asignación de Tareas por Rol Habilitado (Rol2Tarea)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R1 (Roles destinatarios)`
- **Comportamiento en tc2:** Solo asigna tareas de algoritmo a roles que tienen configurado explícitamente el tipo en Rol2Tarea. (`corex/api/tareas_diarias.py:596; corex/planes_masivos.py:60`)
- **Brecha y Gotcha en Nova:** Llama a GetActiveRoles y crea asignaciones indiscriminadas para TODOS los roles activos de la organización. (`tc4-execution-algorithm-service / algorithm_service.go:605-665`)
- **Impacto Operativo / Riesgo Técnico:** Sobrecarga de trabajo y tareas inapropiadas a usuarios que no deben realizar reposición o inventario.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un evento de algoritmo de tipo T, CUANDO el servicio determine destinatarios, ENTONCES solo debe asignar la tarea a usuarios cuyos roles tengan asignado el tipo T en la matriz de roles.
2. DADO un usuario con rol activo que no tiene asignado el tipo T, ENTONCES no debe generarse ninguna tarea para él ni crearse registros en store_roles.

---

### [GAP-ALG-02] Supresión Preventiva de Tareas sin Roles Habilitados en Cliente (task_map)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R2 (Tipo sin roles en el cliente)`
- **Comportamiento en tc2:** Si el cliente no tiene roles para 7 tipos clave (AJUSTE_INVENTARIO, EXCESO_INVENTARIO, PRESENCIA2, PROXIMO_AGOTAR, QUIEBRE_NEGATIVO, SELL_IN, SELL_IN_ALGORITMO), no genera tareas. (`corex/api/tareas_diarias.py:612-628`)
- **Brecha y Gotcha en Nova:** Genera tareas ciegamente si el tipo tiene plantilla en el sistema, creando miles de tareas huérfanas sin ejecutor posible. (`tc4-execution-algorithm-service / task_type_mapping_cache.go:154-169`)
- **Impacto Operativo / Riesgo Técnico:** Acumulación de tareas pendientes eternas que deterioran los indicadores de BI.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un archivo parquet con filas de tipos pertenecientes a task_map, CUANDO inicie el procesamiento, ENTONCES debe verificar si el tenant tiene roles habilitados para cada tipo.
2. DADO un tipo de tarea sin roles asignables en el tenant, ENTONCES todas sus filas deben descartarse antes de publicar a tc4-runtime.

---

### [GAP-ALG-03] Scheduler Automático Desatendido de Algoritmos (CronJobs)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R3 (Frecuencia de ejecución) / Caso A3`
- **Comportamiento en tc2:** Corrida principal automática 05:15 y corridas periódicas cada 30-40 min vía Cron. (`gae_deployment/gae-server/cron/teamcore-multi-2/cron.yaml`)
- **Brecha y Gotcha en Nova:** 0 CronJobs en clústeres dev y qa. Solo ejecutable mediante llamada HTTP manual a POST /algorithm/process. (`Caso A3: kubectl get cronjob -A devolvió 0 CronJobs con 'algor'`)
- **Impacto Operativo / Riesgo Técnico:** En producción las tiendas no reciben tareas de algoritmo a primera hora a menos que alguien ejecute scripts manuales.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el inicio de la jornada a las 05:15 hora local, CUANDO se active el CronJob de Kubernetes, ENTONCES debe dispararse el escaneo y procesamiento de parquets nuevos en GCS.
2. DADO que la jornada está activa, ENTONCES debe correr cada 30 minutos un job incremental que no reprocese particiones ya finalizadas.

---

### [GAP-ALG-04] Exclusión Dinámica de Locales Ya Visitados (excluir_locales_visitados)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R4 (Locales ya visitados)`
- **Comportamiento en tc2:** En corridas intradía excluye locales donde la visita ya fue realizada y cerrada para no generar tareas inútiles. (`corex/api/tareas_diarias.py:564`)
- **Brecha y Gotcha en Nova:** No existe consulta de visitas ni interacción con el estado de visita de los locales. (`algorithm_service.go (sin referencias a visitas)`)
- **Impacto Operativo / Riesgo Técnico:** Asignación de tareas a locales donde el promotor ya se fue, arruinando sus métricas de cumplimiento.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un local donde el promotor ya registró visita cerrada hoy, CUANDO corra una ejecución intradía de algoritmo, ENTONCES las alertas de ese local deben ser excluidas.
2. DADO un local con visita en curso o pendiente, ENTONCES las tareas deben generarse normalmente.

---

### [GAP-ALG-05] Lista de Exclusión de Productos por Cliente/Cadena (get_exclude_task)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R5 (Productos excluidos)`
- **Comportamiento en tc2:** Soporta lista negra configurable de SKUs para que el modelo nunca genere tareas sobre ellos. (`corex/api/tareas_diarias.py:371`)
- **Brecha y Gotcha en Nova:** No existe mecanismo de exclusión de productos en el algoritmo. (`algorithm_service.go (no se encontró)`)
- **Impacto Operativo / Riesgo Técnico:** Generación indebida de tareas sobre productos descontinuados o excluidos por convenio.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un listado de SKUs configurados en la lista de exclusión del tenant, CUANDO se lea el archivo parquet, ENTONCES deben descartarse todas las filas de dichos SKUs.
2. DADO el descarte de SKUs, ENTONCES debe registrarse en las métricas de resumen de ejecución.

---

### [GAP-ALG-06] Presencia Forzada con Priorización de Score (get_override_presencia)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R6 (Presencia forzada)`
- **Comportamiento en tc2:** Agrega presencia obligatoria a productos seleccionados estratégicamente y les asigna el puntaje más alto. (`corex/api/tareas_diarias.py:253`)
- **Brecha y Gotcha en Nova:** No existe lógica de override ni inyección de productos forzados. (`algorithm_service.go (no se encontró)`)
- **Impacto Operativo / Riesgo Técnico:** Incapacidad comercial de auditar lanzamientos críticos no detectados como quiebre por el modelo estadístico.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un listado de SKUs con presencia forzada para una cadena, CUANDO corra el algoritmo, ENTONCES debe crearse la tarea de presencia aun si el parquet no contenía alerta para ellos.
2. DADO el producto con presencia forzada, ENTONCES su score_fin debe asignarse al puntaje máximo para liderar la lista en la app.

---

### [GAP-ALG-07] Parametrización de Presencia 2 en Nota de Visita (CONSIDERA_PRESENCIA2_NOTA)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R7 (Presencia 2 en la nota)`
- **Comportamiento en tc2:** Configuración CONSIDERA_PRESENCIA2_NOTA para decidir si PRESENCIA2 impacta la nota del promotor. (`teamcore/base.py:812-813; MA_Visitas/views.py:77, 600`)
- **Brecha y Gotcha en Nova:** No existe parámetro ni diferenciación en el motor de notas y resúmenes. (`tc4-runtime / tc4-actions (no se encontró)`)
- **Impacto Operativo / Riesgo Técnico:** Distorsión en la evaluación de promotores en clientes donde Presencia 2 es informativo.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un tenant con CONSIDERA_PRESENCIA2_NOTA=False, CUANDO se respondan tareas de PRESENCIA_2, ENTONCES deben guardarse en BI pero no afectar el cálculo de la nota de visita.
2. DADO un tenant con flag en True, ENTONCES debe ponderarse con el peso estándar.

---

### [GAP-ALG-08] Agrupación Canónica: 1 Tarea por Local y Categoría (Consolidación de Filas)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R8 (Agrupación) / 4.4 G1`
- **Comportamiento en tc2:** Consolida todas las alertas del día en 1 sola tarea por local y categoría con su listado de productos. (`corex/planes_masivos.py:65; corex/api/tareasv2.py:595-605`)
- **Brecha y Gotcha en Nova:** Genera 1 evento NATS individual por cada fila del archivo (local + SKU). Un archivo real de 183 alertas emite 183 eventos NATS y crea 183 tareas separadas. (`tc4-execution-algorithm-service / algorithm_service.go:605-665`)
- **Impacto Operativo / Riesgo Técnico:** Colapso de rendimiento del backend y experiencia de usuario inutilizable (cientos de tareas sueltas en la app).

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un archivo de alertas con múltiples SKUs asignables para el mismo local, categoría y tipo de tarea, CUANDO se generen los eventos, ENTONCES deben consolidarse en 1 sola tarea por tupla (local, categoría, tipo).
2. DADO el evento consolidado hacia tc4-runtime, ENTONCES debe contener el array de productos con sus scores individuales.
3. DADO el promotor abriendo la app, ENTONCES debe ver 1 sola tarjeta consolidada para la categoría con el contador de productos a verificar.

---

### [GAP-ALG-09] Vigencia Diaria Estricta y Desfase de Fechas (Proceso vs Archivo)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R9 (Día de la tarea) / 4.4 G5`
- **Comportamiento en tc2:** Vigencia estrictamente diaria: la tarea es válida desde las 05:00 del día procesado hasta el fin de la jornada. (`corex/api/tareas_diarias.py:160; tareasv2.py:164-183`)
- **Brecha y Gotcha en Nova:** Fija start_date/end_date = fecha_tarea del archivo con frecuencia ONCE. El adaptador móvil proyecta hoy+1 día y frecuencia DAILY. (`algorithm_service.go:618-661; interpreter/index.ts:331-335`)
- **Impacto Operativo / Riesgo Técnico:** Desincronización temporal: tareas creadas con fechas pasadas quedan invisibles o tareas que no vencen y reaparecen días posteriores.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un proceso ejecutado en la fecha actual D, CUANDO se cree la tarea en tc4-runtime, ENTONCES start_date debe ser fecha D a las 05:00 y end_date fecha D a las 23:59:59.
2. DADO el adaptador móvil entregando tareas en la fecha D+1, ENTONCES las tareas de algoritmo no respondidas del día D deben figurar como vencidas.

---

### [GAP-ALG-10] Resolución de Plantillas y Encuestas Personalizadas por Cliente (D_TAREAS)
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.2 R10 (Preguntas por cliente) / 4.4 G2`
- **Comportamiento en tc2:** Encuestas y preguntas configurables por cliente en la base del tenant (D_TAREAS). (`corex/api/tareas_diarias.py:44, 681`)
- **Brecha y Gotcha en Nova:** Forzado a una plantilla única de sistema fija (TEMPLATE_CACHE_TENANT / org 0) con 1 pregunta genérica sin variación por cliente. En dev no existe ninguna plantilla (0 tareas creadas). (`task_type_mapping_cache.go:156, 169; config.go:43-44, 79`)
- **Impacto Operativo / Riesgo Técnico:** Incapacidad de personalizar encuestas según acuerdos de clientes; falla total en ambientes donde la plantilla de sistema no fue sembrada manualmente.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un tenant con un formulario personalizado para un tipo de algoritmo, CUANDO se cree la tarea, ENTONCES debe asociarse a la plantilla específica del tenant.
2. DADO un tenant sin plantilla propia, ENTONCES debe recurrir a la plantilla de sistema como fallback garantizado.
3. DADO el inicio del servicio en cualquier ambiente, ENTONCES las plantillas base de sistema deben estar auto-aprovisionadas para los 10 tipos de algoritmo.

---

### [GAP-ALG-11] Mapeo del Código de Modelo SELL_IN_ALGORITMO
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.1 (Códigos del modelo)`
- **Comportamiento en tc2:** Mapea SELL_IN_ALGORITMO y genera tareas de reposición comercial. (`corex/utils/utils_datalake.py:433-443; corex/api/tareas_diarias.py`)
- **Brecha y Gotcha en Nova:** SELL_IN_ALGORITMO figura como 'Sin mapeo'. Filas con este código terminan en error de tipo desconocido. (`tc4-execution-algorithm-service / algorithm_service.go:681-729`)
- **Impacto Operativo / Riesgo Técnico:** Pérdida de alertas de sell-in y quiebres de cadena logística que tc2 gestionaba proactivamente.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un archivo parquet con código sell_in_algoritmo, CUANDO se procese, ENTONCES debe mapearse a SELL_IN_ALGORITMO y asociarse a su plantilla correspondiente.
2. DADO que existen filas válidas con sell_in_algoritmo, ENTONCES deben generar tareas operativas sin descartes.

---

### [GAP-ALG-12] Derivación de Códigos de Acción Escalada (up_*) a Tareas de Supervisión
- **Dominio:** Tareas de Algoritmo | **Regla / Referencia:** `4.1 (Códigos del modelo: up_*)`
- **Comportamiento en tc2:** Códigos up_* generan tareas escaladas de alta prioridad para roles de supervisión. (`corex/utils/utils_datalake.py:433-443`)
- **Brecha y Gotcha en Nova:** Los códigos up_* figuran como 'Sin mapeo' en Nova y son descartados. (`algorithm_service.go:681-729; task_type_mapping_cache.go`)
- **Impacto Operativo / Riesgo Técnico:** Alertas críticas que requieren escalamiento inmediato a supervisores quedan completamente desatendidas.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un archivo con filas que contienen códigos de prefijo up_*, CUANDO se ejecute el pipeline, ENTONCES deben transformarse en tareas escaladas con prioridad alta.
2. DADO el destinatario de la tarea up_*, ENTONCES debe asignarse al rol de supervisión correspondiente al local.

---


## 4. Tipos de Tareas no Soportados en Nova

### [GAP-TYP-01] Motor Completo de Tareas Escaladas (ESCALADA_EXHIBICION, ESCALADA_PROMOCION, etc.)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T2 a T7) / Caso C1 / Tickets TCORE-1694, 1695, 1696`
- **Comportamiento en tc2:** Crea automáticamente tareas escaladas al rol supervisor a partir de respuestas anómalas en encuestas de sala. (`corex/api/tareas_sincronizar.py:705-736; corex/models.py:993-998; corex/api/tareas_escaladas.py`)
- **Brecha y Gotcha en Nova:** No existe el flujo de escalamiento. La marca is_escalable existe en la plantilla pero ningún servicio la lee ni genera tareas (Tickets TCORE-1694, 1695, 1696 sin sprint). (`tc4-actions / tc4-runtime; interpreter/index.ts; form_template.py:55`)
- **Impacto Operativo / Riesgo Técnico:** Ruptura del canal de resolución de problemas en góndola: cuando un promotor detecta quiebre en bodega, el supervisor nunca se entera.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un promotor respondiendo una encuesta donde una alternativa tiene regla de escalamiento, CUANDO se reciba la respuesta en el backend, ENTONCES debe crearse automáticamente una nueva tarea de tipo ESCALADA.
2. DADO la tarea escalada creada, ENTONCES debe direccionarse exclusivamente al rol supervisor de la tienda con prioridad alta.
3. DADO el supervisor abriendo la tarea en su app, ENTONCES debe visualizar la foto original, la respuesta causante, el promotor emisor y disponer de un formulario de resolución.

---

### [GAP-TYP-02] Tareas Personalizadas Dinámicas sobre Maestra (CUSTOM)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T9) / 3.1 (Tipo 20)`
- **Comportamiento en tc2:** Crea tareas a partir del cruce de una maestra local-producto con una encuesta personalizada elegida libremente. (`corex/tareas/custom.py:35-208`)
- **Brecha y Gotcha en Nova:** CUSTOM existe únicamente como evaluation_type en validadores internos; no existe como tipo de tarea operable ni configurable en la web ni en el importador. (`form_template.py:57; tc4-execution-configuration-service`)
- **Impacto Operativo / Riesgo Técnico:** Incapacidad de realizar censos especiales o auditorías ad-hoc requeridas por clientes.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un administrador en el portal web o importador Excel, CUANDO seleccione el tipo de tarea CUSTOM, ENTONCES debe permitir asociar cualquier formulario dinámico activo del tenant.
2. DADO el cruce de locales y productos, ENTONCES deben materializarse las tareas en tc4-execution-task-service con sus preguntas dinámicas.
3. DADO el promotor respondiendo una tarea CUSTOM, ENTONCES las respuestas deben guardarse con el esquema dinámico en BigQuery (<cliente>.task_answers).

---

### [GAP-TYP-03] Auditoría y Gestión de Material POP en Sala (MATERIAL_POP)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T13) / 3.1 (Tipo 24) / Ticket TCORE-7039`
- **Comportamiento en tc2:** Permite auditar material publicitario en góndola (afiches, cenefas, glorificadores) con escalamiento por falta de material. (`corex/tareas/material_pop.py:25-78`)
- **Brecha y Gotcha en Nova:** No implementado en backend ni en app móvil (Ticket TCORE-7039 en backlog sin planificación). (`tc4-execution-configuration-service; tc4-tasks`)
- **Impacto Operativo / Riesgo Técnico:** Imposibilidad de auditar la inversión de Trade Marketing en material publicitario en los puntos de venta.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un plan de Material POP, CUANDO se configure, ENTONCES debe permitir registrar elementos POP asignados por local.
2. DADO el promotor en el local, CUANDO abra la tarea, ENTONCES debe capturar presencia, estado físico y foto por cada elemento.
3. DADO que un elemento está ausente o dañado, ENTONCES debe permitir solicitar reposición al equipo de logística.

---

### [GAP-TYP-04] Checklist de Objetos de Sala con Código/Marca INE (CHECKLIST_OBJETOS)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T11) / 3.1 (Tipo 22)`
- **Comportamiento en tc2:** Checklist específico sobre objetos físicos inventariados en la sala vinculados a su marca/código INE. (`core/models/muebles_sala.py:351-395`)
- **Brecha y Gotcha en Nova:** No existe el tipo ni la asociación a objetos físicos con identificadores patrimoniales INE. (`furniture_type.proto; tc4-execution-configuration-service`)
- **Impacto Operativo / Riesgo Técnico:** Pérdida de control del inventario y estado técnico de activos propios en sala (enfriadores, exhibidores exclusivos).

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un mueble con código INE registrado, CUANDO se cree un plan de CHECKLIST_OBJETOS, ENTONCES debe vincularse al ID unívoco del objeto en la tienda.
2. DADO el promotor escaneando el código del mueble, ENTONCES debe desplegarse el checklist técnico correspondiente (limpieza, temperatura, funcionamiento).

---

### [GAP-TYP-05] Medición y Auditoría de Exhibición Perimetral (EXHIBICION_PERIMETRAL)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T14) / 3.1 (Tipo 25)`
- **Comportamiento en tc2:** Medición de frentes por marca ubicados en el perímetro de la tienda, desglosados por categoría. (`corex/tareas/exhibicion_perimetral.py:20-77`)
- **Brecha y Gotcha en Nova:** No existe en el modelo de Nova ni en plantillas de tipo. (`tc4-execution-configuration-service (no se encontró)`)
- **Impacto Operativo / Riesgo Técnico:** Incapacidad de medir participación en zonas perimetrales de alto tráfico en hipermercados.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un local con layout perimetral, CUANDO se configure la tarea, ENTONCES debe permitir segmentar por zonas perimetrales y categorías.
2. DADO el promotor ejecutando la tarea, ENTONCES debe capturar frentes propios y de la competencia en el perímetro con foto panorámica.

---

### [GAP-TYP-06] Integración y Notificación de Camión en Rampa (TRUCK_NOTIFICATION)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T16) / 3.1 (Tipo 27)`
- **Comportamiento en tc2:** API externa autenticada con clave que dispara tareas operativas inmediatas con timer en minutos y push notifications. (`api/services/truck_notification.py:32-239`)
- **Brecha y Gotcha en Nova:** No existe ningún servicio, endpoint ni webhook para integración con sistemas logísticos de camiones (búsqueda de 'truck' devolvió 0 resultados). (`Repositorios tc4 (no se encontró)`)
- **Impacto Operativo / Riesgo Técnico:** Imposibilidad de coordinar la recepción inmediata de mercadería en rampa, perdiendo horas críticas de disponibilidad de producto.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un sistema logístico externo enviando un POST a la API con API Key válida, ENTONCES debe generarse una tarea de recepción con SLA en minutos.
2. DADO el promotor con turno activo en el local, ENTONCES su app debe recibir un Push Notification urgente con sonido diferenciado.

---

### [GAP-TYP-07] Tareas OLA de Recuperación de Venta Perdida (OLA)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T17) / 3.1 (Tipo 28)`
- **Comportamiento en tc2:** Generación de tareas de alta prioridad a partir de la estimación de venta perdida por categoría en sala. (`corex/views/ola.py:1226-1305; corex/tareas_ola.py:26-31`)
- **Brecha y Gotcha en Nova:** No existe integración ni materialización de tareas basadas en métricas OLA. (`tc4-execution-configuration-service (no se encontró)`)
- **Impacto Operativo / Riesgo Técnico:** Los promotores no conocen qué tareas representan mayor impacto en dinero recuperado para la marca.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el motor analítico calculando merma OLA sobre el umbral configurado, ENTONCES debe crearse automáticamente una tarea OLA en el local.
2. DADO el promotor visualizando la tarea, ENTONCES debe mostrarse el valor monetario estimado de venta perdida como incentivo de urgencia.

---

### [GAP-TYP-08] Formulario Integral de Precios con Fleje y Rangos Tolerados (PRICE)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T1) / 3.5 (V20) / Épica TCORE-8949`
- **Comportamiento en tc2:** Plan de precios con captura en pantalla única: precio regular, precio con fleje, tipo de precio y validación de rangos tolerados. (`corex/utils/tareas/create.py:330-402; corex/api/tareas_sincronizar.py:1285-1370`)
- **Brecha y Gotcha en Nova:** Solo existe el ícono price_v1; la épica TCORE-8949 está pendiente sin desarrollo ni soporte en importador. (`constants/index.ts:8; TCORE-8949`)
- **Impacto Operativo / Riesgo Técnico:** Incapacidad de realizar auditorías de política de precios y detección de incumplimientos comerciales en góndola.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un plan de auditoría de precios, ENTONCES debe desplegar un formulario con campos para precio, presencia de fleje y tipo de precio (normal, oferta, tarjeta).
2. DADO un precio ingresado fuera del rango tolerado configurado en el producto, ENTONCES la app debe mostrar una alerta exigiendo foto obligatoria del fleje.

---

### [GAP-TYP-09] Alternativas Accionables con Solicitud de Ajuste Auditable (actionable)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T10) / 3.8 (M7)`
- **Comportamiento en tc2:** Permite configurar alternativas de respuesta accionables que solicitan ajuste de inventario o aviso directo al supervisor. (`corex/models.py:814-933`)
- **Brecha y Gotcha en Nova:** El adaptador móvil y el backend envían actionable siempre como null. (`interpreter/index.ts:1361 (actionable: null)`)
- **Impacto Operativo / Riesgo Técnico:** Las respuestas operativas quedan muertas en la base de datos sin disparar las acciones correctivas inmediatas que existían en tc2.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el diseñador de encuestas en la web, ENTONCES debe permitir activar la propiedad actionable: true indicando el tipo de acción a gatillar.
2. DADO que el promotor selecciona una opción accionable, ENTONCES tc4-actions debe emitir un evento hacia NATS para activar el flujo de ajuste correspondiente.

---

### [GAP-TYP-10] Flujo Operativo Completo de Promoción Inteligente (SMART_PROMOTION)
- **Dominio:** Tipos de Tareas Faltantes | **Regla / Referencia:** `3.7 (T8) / 3.1 (Tipo 10) / Caso C6`
- **Comportamiento en tc2:** Lista de promociones activas; borra y recrea las tareas (Tarea2); calcula KPI SMART_OSA. (`corex/tareas_promociones.py:87-94; corex/models.py:2398`)
- **Brecha y Gotcha en Nova:** Planificación diaria en tc4-smart-promotions pero sin plantilla de tipo en dev ni qa (Caso C6). Las tareas no se materializan en runtime. (`tc4-smart-promotions; GET /configurations/templates (C6)`)
- **Impacto Operativo / Riesgo Técnico:** Las campañas automatizadas de Smart Promotion no llegan a la app del promotor.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el servicio tc4-smart-promotions planificando promociones diarias, ENTONCES debe disponer de plantillas de tipo registradas y activas en config-service.
2. DADO la materialización en tc4-runtime, ENTONCES debe generar las tareas operativas correspondientes asociadas al KPI SMART_OSA.

---


## 5. Variantes de Ejecución y Carga Masiva

### [GAP-VAR-01] Soporte de Tipo CHECKLIST en Carga Masiva Excel
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Caso C7 / Capacidad K9`
- **Comportamiento en tc2:** Permite importar masivamente tareas de Checklist mediante archivo CSV. (`corex/tareas/checklist.py:75-166`)
- **Brecha y Gotcha en Nova:** El importador rechaza archivos con tipo CHECKLIST con HTTP 400: 'task_type CHECKLIST no soportado; valores válidos: EXHIBITION, PROMOTION, FACING'. (`tc4-execution-importer-service / domain/task_type.go:5-9; Caso C7 dev/qa`)
- **Impacto Operativo / Riesgo Técnico:** Imposibilidad de cargar campañas masivas de checklist mediante plantillas Excel.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un archivo Excel cargado en POST /imports/validate/ con task_type = CHECKLIST, CUANDO el importador lo valide, ENTONCES debe aceptar el tipo sin arrojar error 400.
2. DADO un lote de checklist válido, ENTONCES debe crear las tareas por gRPC CreateBulkConfigurations en config-service.

---

### [GAP-VAR-02] Aprovisionamiento Automático de Tipos de Promoción en Importación (get_or_create)
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidad P2 / Caso Q2`
- **Comportamiento en tc2:** Si el nombre del tipo de promoción no existe en la base, lo crea automáticamente (get_or_create). (`DM_Ventas/views/planes_views.py:378`)
- **Brecha y Gotcha en Nova:** El importador exige que el tipo exista previamente en el catálogo; si no existe rechaza la fila ('NO-EXISTE-PROMO' no es una opción válida). (`tc4-execution-importer-service / promotion_import.go; Caso Q2`)
- **Impacto Operativo / Riesgo Técnico:** Rechazo de planillas masivas cuando Trade Marketing estrena nombres comerciales de promociones.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un archivo Excel de promociones con un promotion_type no registrado previamente, CUANDO se ejecute la importación, ENTONCES debe crear el tipo en el catálogo automáticamente sin fallar la fila.
2. DADO el reporte de importación, ENTONCES debe indicar la cantidad de nuevos tipos auto-creados.

---

### [GAP-VAR-03] Carga Masiva de Exhibiciones Pactadas con Datos del Acuerdo (agreement_details)
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidad V2 / Caso Q1 / Observación O5`
- **Comportamiento en tc2:** Carga con cruce local-SKU, vigencias y detalles de acuerdo comercial. (`corex/tareas/exhibiciones_pactadas.py:17-62`)
- **Brecha y Gotcha en Nova:** La plantilla de importación no tiene columnas de acuerdo. El importador fija exhibition_type=AGREED pero agreement_details queda en null (en QA 1.574 configuraciones tienen AGREED sin ningún dato de acuerdo). (`tc4-execution-importer-service / task_configuration_client.go:131-140; Observación O5`)
- **Impacto Operativo / Riesgo Técnico:** Configuraciones pactadas corruptas en base de datos sin nombre, tipo ni obligación contractual.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el template Excel de exhibición, ENTONCES debe incluir columnas para: nombre de acuerdo, tipo de acuerdo y nivel de obligación.
2. DADO un archivo con dichos datos, ENTONCES config-service debe persistirlos dentro del objeto agreement_details.

---

### [GAP-VAR-04] Soporte de Frecuencia Quincenal (BIWEEKLY) en Reglas de Programación
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidad E11 / Caso D1`
- **Comportamiento en tc2:** Soporta recurrencia quincenal para visitas y auditorías espaciadas. (`corex/utils/tareas/create.py:110-140`)
- **Brecha y Gotcha en Nova:** En Caso D1 dev y qa, config-service rechazó BIWEEKLY con HTTP 400: 'Input should be DAILY, WEEKLY, MONTHLY'. (`tc4-execution-configuration-service / scheduling_rules.py; Enum frequency_type`)
- **Impacto Operativo / Riesgo Técnico:** Incapacidad de programar tareas con frecuencia quincenal.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el enum SchedulingRules.frequency_type en config-service y en el importador, ENTONCES debe admitir el valor BIWEEKLY.
2. DADO una tarea programada con BIWEEKLY, ENTONCES el workflow Temporal en tc4-runtime debe ejecutar la materialización cada dos semanas.

---

### [GAP-VAR-05] Anidamiento Multinivel y Condicional Libre en Formularios (Checklist/Anidada)
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidades K2, K3`
- **Comportamiento en tc2:** Permite anidar preguntas hijas desde cualquier alternativa con múltiples niveles de profundidad. (`corex/models.py:841, 906-909; corex/tareas/anidadas.py`)
- **Brecha y Gotcha en Nova:** En Nova las 56 preguntas anidadas de QA cuelgan exclusivamente de opciones yes_no y solo soportan 1 nivel de profundidad. (`tc4-execution-configuration-service / CaptureBuilder.js:60-98; form_template.py`)
- **Impacto Operativo / Riesgo Técnico:** Imposibilidad de modelar encuestas complejas con árboles de decisión de varios niveles.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el diseñador de encuestas, ENTONCES debe permitir asociar preguntas anidadas a cualquier tipo de alternativa (no solo yes_no).
2. DADO un árbol de formulario, ENTONCES debe admitir al menos 3 niveles de profundidad con validación de ciclos.

---

### [GAP-VAR-06] Captura Combinada de Facing, Precio, Fleje y Tipo de Precio en 1 Pantalla
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidad V20 / Facing por producto`
- **Comportamiento en tc2:** En la misma captura de facing por SKU se registra: número de caras, precio, fleje y tipo de precio. (`corex/api/tareas_sincronizar.py:1285-1390`)
- **Brecha y Gotcha en Nova:** No existe soporte para campos combinados de precio y fleje dentro de la tarea de facing. (`tc4-mobile-adapter / FacingMeasureBuilder.js`)
- **Impacto Operativo / Riesgo Técnico:** El promotor debe abrir dos tareas separadas para auditar la misma góndola, duplicando el tiempo en tienda.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un plan de facing por producto con captura extendida, ENTONCES la pantalla de auditoría debe incluir campos numéricos de caras, precio observado, checkbox de fleje y selector de tipo de precio.
2. DADO el guardado de la captura, ENTONCES todos los atributos deben persistirse en el mismo registro de respuesta.

---

### [GAP-VAR-07] Control de Metas de Exhibición Adicional por Visita
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidad V13`
- **Comportamiento en tc2:** Parametriza una meta de capturas adicionales por visita (ej. 5 adicionales) y advierte al promotor. (`corex/models.py:2430`)
- **Brecha y Gotcha en Nova:** No existe noción de meta de capturas por visita en el modelo de Nova. (`tc4-execution-configuration-service (no se encontró)`)
- **Impacto Operativo / Riesgo Técnico:** Los promotores no tienen visibilidad de si cumplieron la cuota de acuerdos pactados en la visita.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un plan de exhibiciones adicionales con meta de N capturas, ENTONCES la app debe mostrar una barra de progreso durante la visita.
2. DADO el checkout de visita, ENTONCES debe advertir si no se alcanzó la cuota mínima pactada.

---

### [GAP-VAR-08] Auditoría de Cartelería Publicitaria por Sección en Muebles Adicionales
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidad V14`
- **Comportamiento en tc2:** Audita presencia y estado de cartelería asociada a la sección del mueble adicional. (`corex/massive_task_object_room.py:172-181`)
- **Brecha y Gotcha en Nova:** No existe campo ni flujo de cartelería vinculado a la sección. (`tc4-execution-configuration-service; tc4-mobile-adapter`)
- **Impacto Operativo / Riesgo Técnico:** Pérdida de control del material POP accesorio instalado en cabeceras e islas.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el registro de un mueble adicional, ENTONCES el formulario debe permitir auditar la cartelería promocional colocada en dicho punto.

---

### [GAP-VAR-09] Soporte de Agrupación por Columna 'Grupo' y Escaneo EAN en Exhibición
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidades V15, V16`
- **Comportamiento en tc2:** Permite agrupar productos por la columna 'grupo' en la planilla y exige escaneo EAN con reporte especializado. (`corex/tareas_masivas.py:341-372; corex/models.py:898-906`)
- **Brecha y Gotcha en Nova:** La plantilla de importación no tiene columna de grupo ni validación de escaneo EAN. (`tc4-execution-importer-service / Caso Q1`)
- **Impacto Operativo / Riesgo Técnico:** Incapacidad de estructurar auditorías de exhibición agrupadas por sub-categorías comerciales.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un archivo de exhibición con columna grupo, ENTONCES el importador debe agrupar los SKUs bajo el identificador de grupo.
2. DADO el formulario en la app, ENTONCES debe permitir activar la cámara para validar el código EAN del producto.

---

### [GAP-VAR-10] Preservación de Atributos 'Modo de Exhibición' y 'Punto de Contacto'
- **Dominio:** Variantes y Carga Masiva | **Regla / Referencia:** `Capacidades E3, E4 / Caso C5`
- **Comportamiento en tc2:** Campos modo_exhibicion y punto_contacto se parametrizan al crear el plan. (`corex/utils/tareas/create.py:174-229`)
- **Brecha y Gotcha en Nova:** En Nova no existen estos campos en el contrato de creación TaskConfigurationCreate (openapi.json). (`tc4-execution-configuration-service / openapi.json (Caso C5)`)
- **Impacto Operativo / Riesgo Técnico:** Pérdida de granularidad para clasificar exhibiciones primarias, secundarias o puntos de contacto en sala.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el esquema de TaskConfigurationCreate, ENTONCES debe soportar los campos opcionales exhibition_mode y touchpoint_type.
2. DADO el guardado de la configuración, ENTONCES deben propagarse hacia runtime y BigQuery.

---


## 6. App Móvil, Colaboración y UX en Sala

### [GAP-MOB-01] Deduplicación de Tareas Compartidas Multi-Promotor (Algoritmo y Producto)
- **Dominio:** App Móvil y Operación | **Regla / Referencia:** `3.8 (M2) / 4.4 (G4) / 3.5 (V17)`
- **Comportamiento en tc2:** Producto respondido una vez entre promotores de la tienda; se marca como contestado para los demás con su respuesta. (`corex/api/tareasv2.py:787-800, 831-834`)
- **Brecha y Gotcha en Nova:** Solo EXHIBITION implementa modo compartido. Tareas de algoritmo, facing y productos se duplican ciegamente para cada promotor. (`interpreter/index.ts:668-690`)
- **Impacto Operativo / Riesgo Técnico:** Dos promotores en el mismo local auditando los mismos 50 productos en góndola a la vez.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO dos o más promotores asignados al mismo local hoy con tareas compartidas (is_shared: true), ENTONCES ambos deben compartir la misma bolsa de trabajo.
2. DADO que el Promotor 1 responde un SKU, CUANDO el Promotor 2 refresque su app, ENTONCES dicho SKU debe figurar como ya completado mostrando el nombre del Promotor 1 y su respuesta en modo solo lectura.

---

### [GAP-MOB-02] Visualización de Respuesta Anterior en Tareas No-Exhibición (previous_response)
- **Dominio:** App Móvil y Operación | **Regla / Referencia:** `3.8 (M3) / 3.2 (E14)`
- **Comportamiento en tc2:** Permite consultar la respuesta registrada en la última visita como referencia de auditoría. (`corex/api/tareasv2.py`)
- **Brecha y Gotcha en Nova:** El adaptador móvil solo envía previous_response para tareas de EXHIBITION. (`interpreter/index.ts:663-690`)
- **Impacto Operativo / Riesgo Técnico:** El promotor no tiene contexto de si una promoción o facing venía con quiebre en la visita anterior.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un plan de auditoría recurrente, ENTONCES el adaptador móvil debe enviar el objeto previous_response para promociones y tareas de producto.
2. DADO la apertura del formulario en la app, ENTONCES debe mostrar un banner discreto con la última respuesta registrada.

---

### [GAP-MOB-03] Tipado Real, Íconos y Colores Diferenciados por Tarea en la App
- **Dominio:** App Móvil y Operación | **Regla / Referencia:** `3.8 (M1) / 4.4 (G1)`
- **Comportamiento en tc2:** Cada tipo de tarea tiene su tipo propio, color e ícono característico en la lista (Promoción, Smart Promotion, Quiebre, etc.). (`app/utils/constants.py:28-84, 215-258`)
- **Brecha y Gotcha en Nova:** En Nova Task.type = 0 fijo para todas las tareas en la app móvil. Todas usan el formulario genérico sin iconos ni colores propios. (`tc-mobile / models/tasks.ts:3-20; TaskForm.tsx:517-527`)
- **Impacto Operativo / Riesgo Técnico:** Lista caótica y homogénea: el promotor no distingue visualmente tareas urgentes de alertas de quiebre o exhibición.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el contrato entregado por tc4-mobile-adapter, ENTONCES debe asignar un task_type_id numérico unívoco y colores/iconos correspondientes a cada tipo.
2. DADO el promotor navegando en la lista de tareas, ENTONCES las tarjetas deben renderizarse con el color e ícono distintivo de cada módulo.

---

### [GAP-MOB-04] Evidencia Fotográfica Dinámica por Opción y Soporte de Columna 'Foto' de Parquet
- **Dominio:** App Móvil y Operación | **Regla / Referencia:** `3.8 (M6) / 4.4 (G3) / Capacidad P8`
- **Comportamiento en tc2:** Exige foto según la opción elegida (TAREAS_QUE_PERMITE_FOTO_ALTERNATIVA) y respeta columna foto del archivo. (`app/utils/constants.py:142-149; corex/utils/utils_datalake.py`)
- **Brecha y Gotcha en Nova:** Descarta la columna foto del parquet en la ingesta. evidence_required solo está cableado para PROMOTION; los demás tipos usan config estática rígida. (`algorithm_service.go:605-665; interpreter/index.ts:1332-1335`)
- **Impacto Operativo / Riesgo Técnico:** Fricción operativa: se exige foto al promotor para respuestas normales o no se exige cuando realmente hay un quiebre crítico.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el procesador de algoritmo leyendo el parquet, CUANDO la columna foto contenga 1 o true, ENTONCES debe propagar la exigencia de foto en el evento.
2. DADO el formulario en la app móvil, CUANDO una opción de respuesta tenga evidence_required=true, ENTONCES debe activar la cámara de forma obligatoria.

---


## 7. Ingesta de Datos y Capa de BI / BigQuery

### [GAP-DAT-01] Corrección del Canonical Resolver en tc4-tasks-event-collector
- **Dominio:** Ingesta y BigQuery | **Regla / Referencia:** `Observación O4 / Paso 6`
- **Comportamiento en tc2:** Todas las respuestas de tareas se sincronizan de forma confiable a las tablas de mediciones del cliente en BigQuery. (`corex/api/tareas_sincronizar.py; BigQuery ingestion pipelines`)
- **Brecha y Gotcha en Nova:** Pérdida silenciosa de datos: En dev el collector descartó respuestas de pruebas C1, C2 y C3 registrando 'Skipping event task_id=... client_id=4: no canonical mapping found in resolver'. (`tc4-tasks-event-collector / log en dev; BigQuery client resolver`)
- **Impacto Operativo / Riesgo Técnico:** Las respuestas enviadas desde la app no llegan a las tablas de BigQuery, dejando a los clientes a ciegas.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO un evento de respuesta publicado en el stream action-task-save-response-service-events, CUANDO tc4-tasks-event-collector lo consuma, ENTONCES debe resolver correctamente el cliente y dataset correspondiente.
2. DADO que el ID del cliente no tiene mapeo directo, ENTONCES debe consultar el servicio de organizaciones o reintentar sin descartar el evento.

---

### [GAP-DAT-02] Población de Metadatos Críticos en Respuestas: product_hierarchy y unit
- **Dominio:** Ingesta y BigQuery | **Regla / Referencia:** `Observación O7 / Capacidad V22`
- **Comportamiento en tc2:** Estructura la jerarquía completa de categorías y la unidad de medida en cada fila de medición. (`corex/api/tareas_sincronizar.py; view_mediciones`)
- **Brecha y Gotcha en Nova:** Campos vacíos: product_hierarchy quedó vacío en 405 de 405 respuestas de QA de qadiageo.cl; unit quedó vacío en 405 de 405. (`tc4-qa / BigQuery dataset qadiageo_cl.task_answers (Medición 26-nov-2026)`)
- **Impacto Operativo / Riesgo Técnico:** Quiebre de reportes de Business Intelligence: no se puede filtrar ni agrupar por categoría ni unidad.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el guardado de una respuesta de producto o facing, CUANDO se emita el evento a BigQuery, ENTONCES product_hierarchy debe contener la cadena de categorías del producto.
2. DADO una tarea de facing, ENTONCES el campo unit debe poblarse con el valor correspondiente (caras, cm, metros).

---

### [GAP-DAT-03] Capa de Compatibilidad entre view_mediciones y task_answers
- **Dominio:** Ingesta y BigQuery | **Regla / Referencia:** `4.4 (G7) / Anexo 6.2`
- **Comportamiento en tc2:** La vista autoritativa teamcore-data-jobs.<cliente>.view_mediciones provee el histórico analítico utilizado por Looker. (`teamcore-data-jobs.<cliente>.view_mediciones`)
- **Brecha y Gotcha en Nova:** Nova escribe en <cliente>.task_answers con nombres y tipos de columnas incompatibles con los tableros existentes de Looker. (`tc4-tasks-event-collector / bigquery.go:34; schemas`)
- **Impacto Operativo / Riesgo Técnico:** Falta de continuidad analítica durante la migración a Nova: los tableros de clientes dejan de actualizarse.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el dataset de BigQuery del cliente, ENTONCES debe crearse una vista de compatibilidad view_mediciones que unifique los datos de tc2 con task_answers de Nova.
2. DADO un dashboard existente en Looker, ENTONCES debe seguir operando sobre la vista unificada sin requerir reescritura de queries.

---

### [GAP-DAT-04] Incorporación de Hash/URL de Evidencia en Reporte de Resultados
- **Dominio:** Ingesta y BigQuery | **Regla / Referencia:** `Capacidades P5, E10 / Caso C4`
- **Comportamiento en tc2:** El reporte Excel exportable de tareas incluye la columna de hash_imagen / foto para auditoría directa. (`funciones_excel_promociones.py:35-80; corex/tasks/reports.py`)
- **Brecha y Gotcha en Nova:** El endpoint POST /tasks/download/ genera un Excel de 13 columnas sin ninguna columna ni enlace a fotos de evidencia. (`tc4-execution-task-service / Caso C4`)
- **Impacto Operativo / Riesgo Técnico:** Supervisores no pueden auditar visualmente los descargables Excel sin entrar tarea por tarea.

#### Criterios de Aceptación (Gherkin / BDD):
1. DADO el archivo Excel generado por POST /tasks/download/, ENTONCES debe incluir una columna con la URL pública/firmada de la foto de evidencia capturada.
2. DADO que la tarea no requería foto, ENTONCES dicha celda debe figurar vacía o con la etiqueta 'N/A'.

---

