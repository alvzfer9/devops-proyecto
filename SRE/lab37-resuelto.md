# POSTMORTEM: OOM (Out of Memory) en devops-app

**Fecha:** 30 Noviembre 2026
**Duración del incidente:** 95 minutos (10:00 - 11:35)
**Impacto:** Usuarios experimentaron 2 minutos de latencia elevada.
**Servicio afectado:** devops-app
**Severidad:** Alta
**Estado:** Resuelto

## 1. Resumen Ejecutivo

A las 10:00 comenzó un crecimiento progresivo del consumo de memoria en los pods de `devops-app`. A las 11:30, uno de los contenedores alcanzó su límite de memoria y fue terminado por Kubernetes mediante el mecanismo OOM Killer.

Kubernetes inició la recuperación del servicio y el contenedor volvió a estar disponible. Durante el proceso, los usuarios experimentaron aproximadamente 2 minutos de latencia elevada. A las 11:35 se confirmó la estabilidad del servicio y se cerró el incidente.

La causa probable fue una fuga de memoria en la aplicación, combinada con la falta de alertas preventivas.

## 2. Timeline del Incidente


| Hora  | Evento                                                       |
| ----- | ------------------------------------------------------------ |
| 10:00 | Comienza el crecimiento del consumo de memoria.              |
| 10:15 | Se observa un incremento sostenido de memoria.               |
| 10:30 | El consumo continúa aumentando progresivamente.             |
| 10:45 | La memoria se aproxima al límite configurado.               |
| 11:00 | Se mantiene el crecimiento del consumo.                      |
| 11:15 | El pod presenta un consumo cercano al límite máximo.       |
| 11:30 | El contenedor alcanza el límite y es terminado (OOMKilled). |
| 11:30 | Kubernetes inicia la recuperación del contenedor o Pod.     |
| 11:31 | La aplicación comienza su proceso de inicialización.       |
| 11:32 | La latencia vuelve a niveles normales.                       |
| 11:35 | Se verifica la estabilidad y se cierra el incidente.         |

## 3. Análisis de Causa Raíz (5 Whys)

**Problema:** El contenedor de devops-app fue terminado por falta de memoria.

1. **¿Por qué se terminó el contenedor?**

   Porque consumió toda la memoria que tenía asignada y Kubernetes tuvo que detenerlo.
4. **¿Por qué consumió toda la memoria?**

   Porque el uso de memoria fue aumentando poco a poco durante aproximadamente 90 minutos.
5. **¿Por qué aumentaba el consumo de memoria?**

   Porque posiblemente la aplicación estaba acumulando información en memoria sin liberarla correctamente.
6. **¿Por qué no nos dimos cuenta antes de que se acabara la memoria?**

   Porque no teníamos alertas que nos avisaran cuando el consumo de memoria comenzaba a subir demasiado.
7. **¿Por qué no teníamos esas alertas?**

   Porque no habíamos configurado nuestro sistema de monitoreo para avisarnos cuando la aplicación estuviera consumiendo más memoria de lo normal

## 4. Acciones Correctivas


| Acción                                                                         | Tipo       | Responsable | Prioridad |
| ------------------------------------------------------------------------------- | ---------- | ----------- | --------- |
| Analizar y corregir posibles fugas de memoria, agregando pruebas de regresión. | Correctiva | Developer   | P1        |
| Configurar alertas en Prometheus cuando el consumo supere el 80% del límite.   | Preventiva | DevOps      | P1        |
| Revisar y ajustar los requests, limits y probes de Kubernetes.                  | Preventiva | SRE         | P2        |

## 5. Lo que funcionó bien

* Kubernetes detectó el problema y terminó el contenedor afectado.
* El Deployment permitió recuperar la capacidad deseada de la aplicación.
* La aplicación recuperó su latencia normal aproximadamente 2 minutos después.
* Prometheus y Grafana proporcionan herramientas para monitorear el consumo de recursos.

## 6. Lo que podría mejorar

* No existían alertas tempranas para detectar el crecimiento progresivo de memoria.
* No se había identificado la posible fuga de memoria antes del incidente.
* Se deben mejorar las verificaciones de salud y los tiempos de inicialización.
* Se necesita establecer un procedimiento para investigar y prevenir errores OOMKilled.

## 7. Métricas Post-Incidente

**Antes de las acciones correctivas:**

* Consumo de memoria: alcanzó el 100% del límite.
* Tiempo desde el inicio de la anomalía hasta el cierre: 95 minutos.
* Tiempo de degradación experimentada por usuarios: 2 minutos.
* Detección preventiva: insuficiente.

**Objetivos después de las acciones correctivas:**

* Generar alertas al superar el 80% del límite de memoria.
* Detectar tendencias anormales antes de alcanzar el límite.
* Reducir el tiempo de recuperación del servicio.
* Evitar recurrencias mediante correcciones de memoria y pruebas de regresión.

## 8. Aprendizajes

El incidente demuestra la importancia de monitorear continuamente los recursos de Kubernetes y detectar anomalías antes de que afecten a los usuarios.

La recuperación automática de Kubernetes permitió restablecer el servicio rápidamente, pero no solucionó la posible causa raíz.

Es necesario complementar la recuperación automática con monitoreo preventivo, alertas y mejoras en el código de la aplicación.

## 9. Próximos pasos

* Investigar posibles memory leaks en devops-app.
* Configurar alertas de memoria en Prometheus.
* Crear un panel de consumo de memoria en Grafana.
* Revisar los límites de memoria de los contenedores.
* Agregar pruebas de estabilidad y consumo de memoria.
* Revisar las acciones correctivas en una reunión de equipo.

**Estado final:** Incidente resuelto. Acciones correctivas pendientes de implementación.
