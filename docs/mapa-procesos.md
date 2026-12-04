# Mapa de Procesos y Modelo de Ciclo de Vida

> Generado con el workflow de flujo único. RenewPower sigue un modelo
> incremental: esta cadena de procesos clave se repite en cada uno de
> los cuatro incrementos (la fase de inicio ejecuta 6.4.2 a 6.4.4 una
> sola vez para todo el producto). La definición formal del modelo de ciclo de
> vida (justificación, orden, relación entre procesos) se documenta en
> la wiki, página `04c-Modelo-Ciclo-Vida`, no en este archivo.

## Proceso: Definición de necesidades y requisitos de los interesados (6.4.2)

- **Entradas:** Enunciado de RenewPower, extensión del Paso 1, necesidades de negocio N-01 a N-07, retroalimentación de la validación del incremento anterior
- **Actividades:** Identificar interesados y estrategia de elicitación; definir las necesidades de cada actor; describir el concepto de operación (compra, instalación, activación, seguimiento, alerta y mantenimiento); transformar necesidades en requisitos de interesados; analizarlos y gestionar su línea base con el cliente
- **Salidas:** Actores (02b), necesidades de interesados NI-01 a NI-19 (02d), línea base acordada con RenewPower
- **Recursos:** BABOK v3, representante de RenewPower, instaladores y una entidad financiera aliada consultados, wiki

## Proceso: Definición de requisitos del sistema/software (6.4.3)

- **Entradas:** Necesidades de interesados NI-XX, requisitos de interfaz, restricciones del enunciado
- **Actividades:** Definir RF como historias con criterios Dado/Cuando/Entonces y RNF con métrica y umbral; analizar ambigüedades y conflictos; gestionar la trazabilidad N, NI, RF y asignar cada RF a un incremento
- **Salidas:** Módulos MOD-00 a MOD-08, 41 RF y 12 RNF como issues, requisitos de interfaz RI-01 a RI-05 (02e), vista Registro de Requisitos
- **Recursos:** Formularios de issues de GitHub, Project del equipo

## Proceso: Definición de la arquitectura (6.4.4)

- **Entradas:** RF y RNF (en especial RNF-01, RNF-03, RNF-05, RNF-06 y RNF-11), RI-01 a RI-05, restricción React, Node.js y NoSQL
- **Actividades:** Definir puntos de vista de rendimiento, seguridad e integración; modelar arquitecturas candidatas; evaluarlas contra los RNF con una prueba de concepto de lectura de datos de los dos fabricantes (RSG-01); gestionar la arquitectura seleccionada
- **Salidas:** Documento de arquitectura (vistas de componentes y despliegue), formato interno único de telemetría, resultado de la prueba de concepto, decisión registrada en 6.3.3
- **Recursos:** Integrante con rol de arquitecto, cuentas de prueba (sandbox) de las APIs de fabricantes y de la pasarela

## Proceso: Definición del diseño (6.4.5)

- **Entradas:** Arquitectura, RF y RNF del incremento, tablas de estados de modulos.md
- **Actividades:** Diseñar el modelo de datos NoSQL (usuarios, órdenes, lecturas, alertas), los contratos de la API y las pantallas accesibles (WCAG 2.1 AA); evaluar construir o usar un servicio externo; gestionar el diseño
- **Salidas:** Modelo de datos, especificación de la API, prototipos de pantallas, máquinas de estados de las órdenes
- **Recursos:** Herramienta de prototipado, especificación OpenAPI

## Proceso: Implementación (6.4.7)

- **Entradas:** Diseño del incremento, estándares de codificación
- **Actividades:** Preparar la estrategia de ramas y el entorno; implementar los componentes en React y Node.js con pruebas unitarias; revisar por pares e integrar al repositorio
- **Salidas:** Componentes del incremento con pruebas unitarias
- **Recursos:** Desarrolladores del equipo, GitHub, integración continua

## Proceso: Integración (6.4.8)

- **Entradas:** Componentes implementados; sandboxes de la pasarela, APIs de fabricantes, irradiancia, notificaciones y entidades financieras
- **Actividades:** Definir el orden de integración (componentes internos y luego cada servicio externo); integrar frontend, backend y servicios externos; registrar y corregir defectos de interfaz
- **Salidas:** Versión integrada del incremento en el entorno de pruebas, lista de interfaces integradas
- **Recursos:** Entorno de pruebas, credenciales de sandbox, simulador de lecturas de instalaciones

## Proceso: Verificación (6.4.9)

- **Entradas:** Versión integrada, criterios Dado/Cuando/Entonces, umbrales de los RNF
- **Actividades:** Derivar casos de prueba de los criterios; ejecutar pruebas funcionales, de rendimiento (RNF-01), carga (RNF-05), accesibilidad (RNF-04), seguridad (RNF-06, RNF-11) y oportunidad de la alerta (RNF-10); registrar defectos y verificar su corrección
- **Salidas:** Informe de verificación del incremento, defectos registrados
- **Recursos:** Herramientas de pruebas automatizadas, de carga y de accesibilidad (axe o Lighthouse), escáner de seguridad

## Proceso: Validación (6.4.11)

- **Entradas:** Versión verificada en el entorno de pruebas, necesidades de negocio N-01 a N-07, criterios de aceptación pactados en el contrato
- **Actividades:** Planear la validación con RenewPower y al menos 10 usuarios representativos; ejecutar en el entorno de pruebas las pruebas de aceptación de RenewPower y la prueba SUS (RNF-07); firmar el acta de aceptación y pasar los ajustes a 6.4.2 del incremento siguiente. En el incremento 3 se usan instalaciones piloto y lecturas históricas cargadas por archivo
- **Salidas:** Acta de aceptación del incremento, resultados SUS, solicitudes de ajuste
- **Recursos:** Representante de RenewPower, usuarios representativos, instalaciones piloto, encuesta SUS

## Proceso: Transición (6.4.10)

- **Entradas:** Versión aceptada (acta de 6.4.11), plan de liberación, catálogo inicial de productos
- **Actividades:** Preparar el despliegue, la carga del catálogo y la capacitación de los administradores e instaladores que usan lo nuevo del incremento; desplegar a producción y anunciar a los usuarios; atender las incidencias de la liberación
- **Salidas:** Incremento en producción, notas de la versión, personal del cliente capacitado en lo liberado
- **Recursos:** Despliegue continuo, entorno de producción, administradores de RenewPower

## Proceso: Operación (6.4.12)

- **Entradas:** Incremento en producción, RNF-03 y RNF-08, solicitudes de soporte escaladas por RenewPower
- **Actividades:** Preparar monitoreo, alarmas y turnos de atención; vigilar disponibilidad, rendimiento y frescura de los datos; registrar y medir incidentes; dar soporte técnico de segundo nivel a los administradores; recoger la satisfacción de usuarios reales con la encuesta RF-36 desde el incremento 2. Se ejecuta desde la liberación hasta el cierre del proyecto
- **Salidas:** Informe mensual de disponibilidad y fallas, incidentes registrados, resultados de satisfacción
- **Recursos:** Servicio de monitoreo, análisis de uso de la plataforma (RF-33), integrante de guardia

## Proceso: Mantenimiento (6.4.13)

- **Entradas:** Incidentes y errores reportados en operación, RNF-09
- **Actividades:** Clasificar errores por severidad; corregir, verificar y liberar la corrección como versión menor (críticos en 48 h o menos, los demás en 7 días o menos); registrar errores y tiempos de resolución; pasar las mejoras a 6.4.2 del incremento siguiente
- **Salidas:** Correcciones liberadas (versiones menores), registro de errores con su tiempo de resolución
- **Recursos:** Desarrolladores del equipo, despliegue continuo, tablero de errores de RF-33

