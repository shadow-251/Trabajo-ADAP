# Patrones de diseño aplicados al sistema (Turbine)

A partir del análisis de los casos de uso del sistema de facturación y cobros, se han seleccionado los patrones de diseño que resuelven los puntos donde hay mayor variabilidad, estados diferenciados, integración con sistemas externos o acciones que requieren control y trazabilidad.

## Patrones creacionales

### Factory Method

* **Casos de uso:** CU-07, CU-08, CU-09, CU-10, CU-14.

* **Explicación:** El sistema genera distintos tipos de documentos y avisos (facturas ordinarias recurrentes o puntuales, facturas rectificativas, recordatorios previos al vencimiento y avisos de impago). Usar una fábrica permite instanciar cada tipo concreto según el flujo sin llenar el código cliente de condicionales (`if/else`) cada vez que se crea un documento o notificación.

### Builder

* **Casos de uso:** CU-08, CU-10, CU-19.

* **Explicación:** Tanto un borrador de factura puntual (con varias líneas, cantidades, descuentos e impuestos opcionales) como una factura rectificativa o una consulta de informes con múltiples filtros se van configurando por pasos antes de confirmarse o ejecutarse. El patrón *Builder* separa esa construcción progresiva de la validación y representación final del objeto.

### Singleton

* **Casos de uso:** CU-23.

* **Explicación:** Existe una configuración global del sistema (tarifas por rango, series de facturación, impuestos, calendario laboral y umbrales de aprobación) que debe ser única y compartida por todos los módulos de facturación y cobros. Centralizar su acceso en una única instancia evita inconsistencias entre módulos, manteniendo el versionado por fecha de efecto para no alterar operaciones ya emitidas.

## Patrones estructurales

### Adapter

* **Casos de uso:** CU-02, CU-05, CU-06, CU-09, CU-13, CU-14, CU-16.

* **Explicación:** La aplicación interactúa con formatos y servicios externos que tienen sus propias interfaces: ficheros CSV con columnas variables en la importación de clientes (CU-02), fuentes externas de facturación anual (CU-05), la API externa de Brain (CU-06), la pasarela de cobro (CU-13) y el servicio de mensajería para correo y WhatsApp (CU-09, CU-14, CU-16). Los adaptadores traducen esas estructuras externas al modelo interno sin acoplar el dominio a terceros.

### Decorator

* **Casos de uso:** CU-08, CU-09, CU-16, CU-19, CU-24.

* **Explicación:** Hay responsabilidades transversales que se añaden sobre operaciones existentes sin modificar su lógica principal, como el registro obligatorio en auditoría con valor anterior y nuevo (CU-24), el marcado de exportaciones masivas para revisión (CU-19) o el cálculo dinámico de descuentos y ajustes sobre conceptos de factura.

### Facade

* **Casos de uso:** CU-06, CU-09, CU-13, CU-19, CU-20.

* **Explicación:** Operaciones como emitir una factura (CU-09) o calcular los indicadores del dashboard financiero e informes (CU-19, CU-20) coordinan varios subsistemas internos (validaciones fiscales, numeración atómica, generación de PDF, envío, auditoría y consultas agregadas). Una fachada ofrece un punto de entrada sencillo y reduce el acoplamiento con la interfaz de usuario o los procesos automáticos.

### Proxy

* **Casos de uso:** CU-06, CU-13, CU-17, CU-18, CU-19, CU-20, CU-22, CU-24.

* **Explicación:** Se utiliza como intermediario para controlar el acceso y la ejecución de recursos: filtra qué clientes puede ver cada usuario operativo frente a un administrador (CU-22), bloquea accesos directos no autorizados a informes globales o auditoría (CU-20, CU-24), verifica la autenticación en las llamadas de la API externa (CU-06) y gestiona la ejecución diferida en segundo plano de informes o importaciones pesadas (CU-02, CU-19).

## Patrones de comportamiento

### Observer

* **Casos de uso:** CU-04, CU-07, CU-09, CU-11, CU-12, CU-13, CU-14, CU-16, CU-18, CU-21, CU-22.

* **Explicación:** Muchos eventos del sistema desencadenan reacciones automáticas en otros módulos o notificaciones a distintos responsables: cuando falla un envío se abre incidencia y se avisa al responsable (CU-09, CU-16), al solicitar o resolver una aprobación se notifica a aprobador y solicitante (CU-11, CU-12), al conciliar un cobro se detienen los recordatorios pendientes (CU-13, CU-15) y el panel de trabajo pendiente (CU-18) se actualiza ante cada evento.

### Strategy

* **Casos de uso:** CU-01, CU-03, CU-05, CU-09, CU-13, CU-14.

* **Explicación:** Hay reglas de negocio que cambian según el contexto o la configuración: la validación del identificador fiscal según el país (CU-01), la evaluación de reglas de aprobación (CU-03, CU-05, CU-09), la cadencia y traslado por festivos de los recordatorios de cobro (CU-14) o los criterios para conciliar cobros automáticamente frente a dejarlos para revisión manual (CU-13). Encapsular cada política permite cambiarlas sin reescribir el flujo base.

### Command

* **Casos de uso:** CU-02, CU-07, CU-08, CU-11, CU-12, CU-13, CU-14, CU-15, CU-19, CU-23.

* **Explicación:** Encapsular operaciones como objetos permite retener una acción sensible hasta que un administrador la apruebe (CU-11, CU-12), lanzar tareas programadas desde el temporizador o en segundo plano (CU-02, CU-07, CU-14, CU-19), controlar reintentos sin duplicar resultados y deshacer operaciones dejando trazabilidad, como ocurre al revertir una conciliación manual errónea (CU-15).

### State

* **Casos de uso:** CU-03, CU-04, CU-06, CU-16.

* **Explicación:** Entidades como la suscripción (pendiente de activación, activa, pausada, baja solicitada, inactiva), la factura (borrador, pendiente de aprobación, emitida, pagada, rectificada) o la incidencia cambian su comportamiento según su estado actual. Por ejemplo, una suscripción pausada no genera mensualidades nuevas pero mantiene el recobro de facturas pendientes (CU-04), y una factura emitida no admite edición directa (CU-09, CU-10).

### Template Method

* **Casos de uso:** CU-07, CU-08, CU-09, CU-10.

* **Explicación:** El caso de uso de emitir factura (CU-09) define un flujo fijo de pasos: validar datos fiscales, comprobar reglas de aprobación, asignar número atómico de serie, congelar datos y generar PDF, enviar al contacto y auditar. Este esqueleto común se reutiliza en la facturación recurrente (CU-07), en las facturas puntuales (CU-08) y en las rectificativas (CU-10), variando únicamente los pasos previos de preparación y vinculación.
