# Planificación del proyecto

Desglose de las 6 fases del anteproyecto en 24 tareas, con su orden, dependencias, fechas, estimación y criterio de finalización. Estimación total: 122 horas. Las mismas tareas están en el tablero de Jira ([tareas-jira.csv](tareas-jira.csv) para importarlas, con las fases como épicas y las dependencias como enlaces).

## Cronograma

![Cronograma del proyecto](../diagramas/cronograma.png)

**Criterio de las fechas**

- T01 a T08 (fases 1 y 2) se realizan el 14 y 15 de diciembre de 2026, para el Entregable 3.
- Desde el 7 de enero de 2027 se asume una dedicación de 10 horas semanales (2 horas por día laborable, de lunes a viernes, sin contar festivos). Con ese ritmo el proyecto termina el 15/03/2027.
- Las fechas se pueden reajustar en Jira si cambia la dedicación o el calendario del curso.

## Fase 1. Planificación y Análisis

| ID | Tarea | Inicio | Fin | Horas | Depende de | Criterio de finalización |
|---|---|---|---|---|---|---|
| T01 | Comparativa Patroni vs repmgr y requisitos | 14/12/2026 | 14/12/2026 | 4 | - | Documento con la comparativa y la conclusión justificada |
| T02 | Requisitos de red y recursos (VMs e IPs) | 14/12/2026 | 14/12/2026 | 3 | T01 | Tabla de requisitos y plan de IPs cerrados |
| T03 | Planificación de tareas y tablero Kanban en Jira | 14/12/2026 | 14/12/2026 | 3 | T01 | Tablero creado con todas las tareas y accesible por enlace |

## Fase 2. Diseño

| ID | Tarea | Inicio | Fin | Horas | Depende de | Criterio de finalización |
|---|---|---|---|---|---|---|
| T04 | Diagrama de arquitectura e infraestructura | 14/12/2026 | 15/12/2026 | 4 | T02 | Diagrama exportado y archivo editable en el repositorio |
| T05 | Tabla de componentes y plan de direccionamiento IP | 15/12/2026 | 15/12/2026 | 2 | T04 | Tabla completa en docs/arquitectura.md |
| T06 | Modelo E-R y script SQL de prueba | 15/12/2026 | 15/12/2026 | 3 | T01 | Script que crea las 3 tablas sin errores |
| T07 | Prototipo del dashboard de Grafana | 15/12/2026 | 15/12/2026 | 3 | T04 | Imagen del prototipo en docs/prototipos |
| T08 | Repositorio de GitHub, README y GitHub Pages | 15/12/2026 | 15/12/2026 | 5 | T03, T04 | Web accesible mediante URL pública de GitHub Pages |

## Fase 3. Despliegue (implementación)

| ID | Tarea | Inicio | Fin | Horas | Depende de | Criterio de finalización |
|---|---|---|---|---|---|---|
| T09 | Crear 3 VMs Ubuntu Server y red interna | 07/01/2027 | 08/01/2027 | 4 | T05 | Ping entre todas las VMs y acceso por SSH |
| T10 | Instalar clúster etcd de 3 miembros | 11/01/2027 | 12/01/2027 | 4 | T09 | etcdctl endpoint health correcto en los 3 miembros |
| T11 | Instalar PostgreSQL y Patroni con replicación streaming | 13/01/2027 | 18/01/2027 | 8 | T10 | patronictl list muestra líder y 2 réplicas sincronizadas |
| T12 | Desplegar HAProxy (escritura y lectura) | 19/01/2027 | 21/01/2027 | 5 | T11 | Escrituras llegan al primario y lecturas a las réplicas |
| T13 | Cargar BD de prueba y generador de carga | 21/01/2027 | 25/01/2027 | 4 | T06, T11 | Inserciones continuas funcionando a través de HAProxy |
| T14 | Playbooks de Ansible para el despliegue | 25/01/2027 | 01/02/2027 | 10 | T09, T10, T11, T12 | Clúster levantado desde cero con un solo comando |

## Fase 4. Pruebas de Alta Disponibilidad

| ID | Tarea | Inicio | Fin | Horas | Depende de | Criterio de finalización |
|---|---|---|---|---|---|---|
| T15 | Script de caída del primario y medición del RTO | 01/02/2027 | 04/02/2027 | 6 | T12, T13 | RTO medido y menor de 30 segundos |
| T16 | Pruebas de pérdida de datos, split-brain y reincorporación | 04/02/2027 | 08/02/2027 | 5 | T15 | Sin pérdida de datos y nodo reincorporado |
| T17 | Documentar resultados de las pruebas | 09/02/2027 | 10/02/2027 | 3 | T16 | Anexo con las evidencias |

## Fase 5. Monitorización y Backup

| ID | Tarea | Inicio | Fin | Horas | Depende de | Criterio de finalización |
|---|---|---|---|---|---|---|
| T18 | Exporters y Prometheus | 10/02/2027 | 12/02/2027 | 5 | T11 | Métricas de los 3 nodos visibles en Prometheus |
| T19 | Dashboards de Grafana | 15/02/2027 | 17/02/2027 | 5 | T18, T07 | Dashboard con estado del clúster, lag de replicación y failover |
| T20 | Alertmanager | 17/02/2027 | 18/02/2027 | 3 | T18 | Alerta de caída de nodo recibida |
| T21 | Backups con pgBackRest y PITR | 19/02/2027 | 24/02/2027 | 8 | T11 | Backup completo realizado y WAL archivados |
| T22 | Pruebas de restauración PITR | 25/02/2027 | 26/02/2027 | 4 | T21 | Restauración a un punto en el tiempo verificada |

## Fase 6. Documentación y Defensa

| ID | Tarea | Inicio | Fin | Horas | Depende de | Criterio de finalización |
|---|---|---|---|---|---|---|
| T23 | Memoria final | 01/03/2027 | 10/03/2027 | 15 | T17, T19, T22 | Memoria completa y revisada |
| T24 | Presentación y ensayo de la defensa | 10/03/2027 | 15/03/2027 | 6 | T23 | Presentación lista y ensayada |
