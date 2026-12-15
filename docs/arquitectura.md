# Diseño técnico: arquitectura e infraestructura

Este documento describe cómo se organizará el clúster PostgreSQL de alta disponibilidad: qué máquinas virtuales se crearán, qué servicios tendrá cada una, cómo se comunican y qué direcciones IP usarán.

## Diagrama de arquitectura

![Diagrama de arquitectura](diagramas/arquitectura.svg)

- Archivo editable (diagrams.net): [arquitectura.drawio](diagramas/arquitectura.drawio)
- Imagen exportada: [arquitectura.png](diagramas/arquitectura.png) · [arquitectura.svg](diagramas/arquitectura.svg)

### Explicación

El entorno se despliega sobre cuatro máquinas virtuales Ubuntu Server 24.04 conectadas a una red interna host-only (192.168.56.0/24). Cada VM tiene además un adaptador NAT para acceder a internet durante la instalación de paquetes.

1. **Tres nodos de base de datos** (`pg-node1`, `pg-node2`, `pg-node3`). Cada uno ejecuta PostgreSQL, Patroni y un miembro del clúster etcd. Patroni decide qué nodo es el primario y cuáles son réplicas, usando etcd como almacén distribuido para el consenso. Esto evita el *split-brain* (que dos nodos se crean primarios a la vez).
2. **Replicación en streaming**: el primario envía los cambios a las dos réplicas de forma continua. Si el primario cae, Patroni promociona automáticamente una réplica; el objetivo es que el failover tarde menos de 30 segundos.
3. **HAProxy** (en `mon-haproxy`) es el único punto de entrada para los clientes. Consulta la API REST de Patroni (puerto 8008) para saber quién es el primario y quiénes son réplicas, y envía el tráfico de escritura (puerto 5000) al primario y el de lectura (puerto 5001) a las réplicas. Así el failover es transparente para la aplicación.
4. **Monitorización**: Prometheus recoge métricas de `node_exporter` y `postgres_exporter` de cada nodo, Grafana las muestra en dashboards y Alertmanager avisa si cae un nodo o aumenta el retraso de replicación.
5. **Copias de seguridad**: pgBackRest guarda copias completas y archiva los WAL en un repositorio de la VM `mon-haproxy`, lo que permite recuperar la base de datos a un instante concreto (PITR).
6. **Cliente**: el equipo anfitrión accede a la base de datos mediante `192.168.56.20:5000` (escritura) y `192.168.56.20:5001` (lectura), y a Grafana desde el navegador.

### Limitación conocida

HAProxy se ejecuta en una sola VM, por lo que es un punto único de fallo en esta primera versión. Como mejora opcional se puede añadir un segundo HAProxy con una IP virtual (keepalived).

## Plan de direccionamiento

| Máquina | Hostname | IP (red interna) | Rol |
|---|---|---|---|
| VM 1 | pg-node1 | 192.168.56.11 | Nodo de BD (líder inicial) |
| VM 2 | pg-node2 | 192.168.56.12 | Nodo de BD (réplica) |
| VM 3 | pg-node3 | 192.168.56.13 | Nodo de BD (réplica) |
| VM 4 | mon-haproxy | 192.168.56.20 | HAProxy, monitorización y repositorio de backup |
| Anfitrión | - | 192.168.56.1 | Cliente y acceso a Grafana |

## Especificación técnica: tabla de componentes

| Componente | Función | Sistema operativo o tecnología | Configuración prevista |
|---|---|---|---|
| Nodos de base de datos (pg-node1, pg-node2, pg-node3) | Almacenar los datos y replicarlos | Ubuntu Server 24.04 LTS / PostgreSQL 16 | 2 vCPU, 4 GB RAM; IPs .11, .12 y .13; puerto 5432; base de datos de prueba con las tablas Clientes, Pedidos y Lineas_Pedido |
| Patroni | Gestionar el clúster y el failover automático | Patroni (Python) sobre cada nodo | API REST en el puerto 8008; parámetros ttl, loop_wait y retry_timeout ajustados para que el failover sea inferior a 30 s |
| etcd | Almacén distribuido de configuración (DCS) y consenso | etcd, 3 miembros (uno por nodo) | Puertos 2379 (clientes) y 2380 (pares) |
| HAProxy | Enrutar escrituras al primario y lecturas a las réplicas | HAProxy en Ubuntu Server 24.04 (mon-haproxy) | IP 192.168.56.20; puerto 5000 escritura, 5001 lectura, 7000 estadísticas; health checks a Patroni :8008 |
| node_exporter y postgres_exporter | Exponer métricas del sistema y de PostgreSQL | Exporters de Prometheus en cada nodo | Puertos 9100 y 9187 |
| Prometheus | Recoger y almacenar métricas | Prometheus (mon-haproxy) | Puerto 9090; scrape de los 3 nodos |
| Grafana | Visualizar el estado del clúster | Grafana (mon-haproxy) | Puerto 3000; dashboard de estado, replicación, rendimiento y failover |
| Alertmanager | Enviar alertas | Alertmanager (mon-haproxy) | Puerto 9093; alertas de nodo caído y retraso de replicación |
| Repositorio de backup | Guardar copias y WAL para recuperación a un punto en el tiempo | pgBackRest (mon-haproxy) | Copia completa semanal, diferencial diaria y archivado continuo de WAL |
| Ansible | Automatizar el despliegue y la configuración | Ansible (nodo de control) | Inventario con las 4 VMs y playbooks por rol |
| Cliente | Usar la base de datos y consultar Grafana | Windows / Linux, psql o pgAdmin y navegador | Acceso a 192.168.56.20:5000/5001 y a http://192.168.56.20:3000 |

## Prototipo de interfaz de usuario

El proyecto no desarrolla una aplicación web propia. La única interfaz gráfica es el dashboard de Grafana, y este es su prototipo inicial:

![Prototipo del dashboard de Grafana](prototipos/dashboard-grafana.png)

El dashboard muestra cuatro bloques:

- **Estado del clúster**: qué nodo es líder y cuáles son réplicas, y si están activos.
- **Replicación**: retraso (lag) de cada réplica respecto al primario.
- **Rendimiento**: CPU, memoria y conexiones activas por nodo.
- **Failover**: histograma con la duración de las conmutaciones por error, para comprobar el objetivo de menos de 30 segundos.
