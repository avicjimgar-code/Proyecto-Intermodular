# Clúster PostgreSQL de alta disponibilidad con failover automático y monitorización centralizada

Proyecto Intermodular de ASIR · IES Triana · Curso 26/27
Autor: Victor Manuel Jimenez Garcia (2º ASIR)

## Descripción

Diseño, despliegue y validación de una infraestructura de base de datos PostgreSQL que garantiza la continuidad del servicio. Se implementa un clúster de tres nodos gestionado con **Patroni** y **etcd**, con **HAProxy** como punto de entrada (escrituras al primario, lecturas a las réplicas), monitorización con **Prometheus y Grafana** y copias de seguridad automatizadas con recuperación a un punto en el tiempo (**PITR**).

## Justificación

Muchas empresas con información crítica (SaaS, comercio electrónico, finanzas) dependen de una única instancia de base de datos. Si esa máquina falla por hardware, software o mantenimiento, el servicio se detiene y se generan pérdidas económicas, de reputación y de datos.

Existen soluciones comerciales (Oracle RAC, SQL Server Always On) y de código abierto (repmgr, Patroni). Patroni destaca porque usa un sistema de consenso distribuido (etcd) que evita el *split-brain*. Este proyecto va más allá de una instalación básica: automatiza el despliegue y la recuperación ante desastres y valida el tiempo de recuperación (RTO) con pruebas de fallo.

## Objetivos

**Objetivo principal**

- Implementar un clúster PostgreSQL de 3 nodos con conmutación por error automática en menos de 30 segundos.

**Objetivos secundarios**

- Configurar la replicación en streaming entre los nodos.
- Desplegar HAProxy para abstraer la IP del primario y permitir lecturas en las réplicas.
- Monitorizar el estado del clúster y el retraso de la replicación con Prometheus y Grafana.
- Diseñar y automatizar las copias de seguridad con recuperación a un punto en el tiempo (PITR).
- Simular fallos para validar el failover y documentar los resultados.

## Tecnologías

| Área | Tecnología |
|---|---|
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Base de datos | PostgreSQL |
| Alta disponibilidad | Patroni + etcd |
| Enrutamiento | HAProxy |
| Monitorización | Prometheus, Grafana y Alertmanager |
| Copias de seguridad | pgBackRest |
| Automatización | Ansible y Bash |
| Virtualización | Máquinas virtuales (VirtualBox) |
| Gestión del proyecto | Jira (Kanban), Git y GitHub |

## Funcionalidades principales

- Failover automático: si cae el nodo primario, una réplica pasa a primario sin intervención manual.
- Punto de entrada único con HAProxy: puerto 5000 para escritura y 5001 para lectura.
- Replicación en streaming entre los tres nodos.
- Panel de Grafana con el estado del clúster, el lag de replicación, el rendimiento y los tiempos de failover.
- Alertas ante la caída de un nodo o el retraso de replicación.
- Copias de seguridad automáticas y restauración a un instante concreto (PITR).
- Despliegue automatizado con Ansible.

## Planificación

El proyecto se divide en 6 fases y 24 tareas (unas 122 horas), planificadas del 14 de diciembre de 2026 al 15 de marzo de 2027. El detalle completo, con fechas, dependencias y criterios de finalización, está en [docs/planificacion/planificacion.md](docs/planificacion/planificacion.md) y en el tablero de Jira.

![Cronograma del proyecto](docs/diagramas/cronograma.png)

| Fase | Tareas | Contenido |
|---|---|---|
| 1. Planificación y Análisis | T01-T03 | Comparativa Patroni vs repmgr, requisitos de red y planificación |
| 2. Diseño | T04-T08 | Diagramas, tabla de componentes, modelo E-R, prototipo, repositorio y web |
| 3. Despliegue | T09-T14 | VMs, etcd, PostgreSQL + Patroni, HAProxy, base de datos de prueba y Ansible |
| 4. Pruebas de Alta Disponibilidad | T15-T17 | Caída del primario, medición del RTO y verificación de datos |
| 5. Monitorización y Backup | T18-T22 | Prometheus, Grafana, Alertmanager, pgBackRest y pruebas de PITR |
| 6. Documentación y Defensa | T23-T24 | Memoria final y presentación |

## Estado actual del proyecto

**Fase 2: Diseño.** La planificación y el diseño técnico están completados. Pendiente: despliegue (fase 3).

## Diseño técnico

- [Arquitectura, plan de IPs y tabla de componentes](docs/arquitectura.md)
- Diagrama de arquitectura: [imagen](docs/diagramas/arquitectura.png) · [archivo editable .drawio](docs/diagramas/arquitectura.drawio)
- [Prototipo del dashboard de Grafana](docs/prototipos/dashboard-grafana.png)

![Diagrama de arquitectura](docs/diagramas/arquitectura.png)

## Estructura del repositorio

```
.
├── README.md
├── docs/                  # Documentación y web de GitHub Pages
│   ├── index.html
│   ├── style.css
│   ├── arquitectura.md
│   ├── diagramas/
│   ├── prototipos/
│   └── planificacion/
├── ansible/               # Playbooks y roles (fase 3)
├── config/                # Configuración de Patroni, etcd, HAProxy...
├── scripts/               # Scripts de backup y pruebas de failover
└── recursos/              # CSV de tareas para Jira
```

## Enlaces

- Tablero de Jira: <https://iestriana-team-gyxyw7zq.atlassian.net/jira/software/projects/KAN/boards/1>
- Página web del proyecto: <https://avicjimgar-code.github.io/Proyecto-Intermodular/>
- Repositorio: <https://github.com/avicjimgar-code/Proyecto-Intermodular>
