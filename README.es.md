[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextIoT

**Estado: solo planificación y estructura inicial del repositorio. No se afirma que exista implementación, despliegue, hallazgos de investigación ni contratación. La Universidad de Harran es la primera sede piloto prevista, sujeta a aprobación institucional y ética; se empezará con datos sintéticos y, posteriormente, se invitará voluntariamente a agricultores.**

## Propósito
Infraestructura reutilizable de dispositivos, pasarelas y sensores para universidades, explotaciones agrícolas y futuros entornos inteligentes.

## Apartados y alcance
Registro de dispositivos; alta de pasarelas; observaciones en series temporales; conectividad y estado; calibración, calidad y unidades; metadatos de cámaras; reglas aprobadas y órdenes seguras a actuadores.

## Preguntas de debate e investigación
- ¿Qué protocolos abiertos y diseños de pasarela reducen la dependencia de proveedores y admiten conectividad rural intermitente?
- ¿Cómo distinguir cambios reales de deriva, fallos de sensores, muestras ausentes y mensajes duplicados o tardíos?
- ¿Cómo combinar enclavamientos de seguridad locales, autorización humana, auditoría y funcionamiento alternativo sin conexión con la automatización?

## Límites y responsabilidades
Gestiona la identidad de dispositivos y la telemetría bruta. NextIntegration adapta sistemas externos; NextMonitor vigila el estado de los servicios, no las observaciones físicas; NextData cataloga flujos autorizados; los módulos especializados interpretan las mediciones. NextVision se encarga de la inferencia visual. No existe una vía sin restricciones de la IA a los actuadores.

## Primer hito propuesto
Dar de alta dos dispositivos sintéticos en entornos aislados de campus y explotación agrícola. Simular temperatura, humedad del suelo, lecturas de inversores y cortes; graficar los flujos con sus unidades y estado de calidad, y enviar una alerta simulada por NextNotify. Sin órdenes físicas en la primera versión.

## Evaluación y aceptación propuestas
Rechazar todos los accesos entre entornos aislados y las unidades no válidas; detectar el 100 % de desconexiones inyectadas; reproducir una desconexión de 30 minutos sin duplicar identificadores persistidos; documentar latencia p50/p95, completitud de datos y esfuerzo de mantenimiento. Comparar el tiempo del agricultor u operador con un registro manual.

## Dependencias de diseño (no integración en tiempo de ejecución)
[NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextFlow](https://github.com/human-centered-computing/nextflow) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextLog](https://github.com/human-centered-computing/nextlog)

**Usuarios previstos:** [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextGeo](https://github.com/human-centered-computing/nextgeo)

## Trabajos relacionados y referencias
- Repositorio independiente del producto: [NextIoT](https://github.com/human-centered-computing/nextiot)
- Análisis canónico: [NIOT-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextIoT/ANALYSIS.md)
- Debate de investigación: [NextAgora / NextIoT](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-iot)
- Especificación del marco: [NextIoT](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextIoT)

Los enlaces canónicos de la rama principal estarán disponibles cuando se revisen y fusionen las solicitudes coordinadas de cambios de documentación.

**Referencias de origen (consultadas el 2026-12-06; candidatas, no versiones aprobadas):**
- [OASIS MQTT 5.0](https://www.oasis-open.org/standard/mqtt-v5-0-os/)
- [Eclipse Mosquitto](https://mosquitto.org/)
- [OGC SensorThings API](https://www.ogc.org/standards/sensorthings/)

Antes de implementar, se deben registrar la persona responsable del mantenimiento y una persona revisora independiente. Preparado con ayuda de IA; las preguntas de investigación y los objetivos de aceptación son propuestas, no resultados.

Licencia de software predeterminada de HCC: AGPL-3.0. Los modelos, conjuntos de datos y recursos importados pueden tener otras licencias y permisos. No se han copiado código ni datos de terceros.
