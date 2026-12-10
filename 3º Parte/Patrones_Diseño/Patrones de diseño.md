# Patrones de diseño

Hemos partido del diagrama de clases de la segunda entrega y le hemos añadido cuatro patrones: State, Observer, Adapter y Singleton. Las clases que ya teníamos no cambian, solo hemos añadido las nuevas y algún método en Factura y en Cobro. En el diagrama cada patrón está dentro de un recuadro con su nombre para que se vea fácil.

## State

Una factura pasa por varios estados: borrador, pendiente de aprobación, emitida, pagada y vencida. Según el estado se pueden hacer unas cosas u otras. Por ejemplo, un borrador se puede emitir pero no pagar, y una factura pagada no se puede volver a emitir.

Antes lo teníamos con un enum y eso nos obligaba a llenar Factura de if para comprobar el estado. Ahora hay una interfaz EstadoFactura y una clase por cada estado. La factura le pasa la petición a su estado y es el estado el que decide qué se puede hacer y a qué estado pasa. Por ejemplo, cuando llega un pago (CU-13) una factura emitida pasa a pagada.

## Observer

Cuando una factura cambia de estado tienen que pasar varias cosas. Si se paga hay que dejar de mandar recordatorios (CU-14) y hay que guardar el cambio en la auditoría.

Para que la factura no tenga que conocer todas esas clases, le hemos puesto una lista de observadores. Cada vez que cambia de estado los avisa con notificar(). Ahora mismo hay dos: GestorRecordatorios, que para o activa los recordatorios, y GestorAuditoria, que crea el RegistroAuditoria. Si más adelante hace falta avisar a alguien más, por ejemplo a Brain, solo hay que añadir otro observador.

## Adapter

Los pagos pueden llegar por Stripe, por Revolut o por transferencia, y cada uno funciona a su manera. Esas APIs no son nuestras, así que no podemos cambiarlas.

Hemos hecho una interfaz PasarelaPago con un solo método, procesarPago(), y un adaptador para cada pasarela que traduce nuestra llamada a la suya. Así el resto del sistema siempre usa lo mismo y no le importa qué pasarela hay detrás. Como en el caso la pasarela está simulada, el día que se use la real solo habrá que hacer otro adaptador. También hemos añadido idExterno en Cobro para no registrar el mismo pago dos veces.

## Singleton

Hay algunos valores que usan varias partes del sistema y que tienen que ser iguales para todas, como el descuento máximo que se puede poner sin pedir aprobación (CU-08 y CU-11) o cada cuántos días se manda un recordatorio. Estos valores los cambia el superadministrador.

Por eso ConfiguracionSistema es un Singleton: tiene el constructor privado y se accede a ella con getInstancia(), que siempre devuelve el mismo objeto. Así nos aseguramos de que todo el sistema lee la misma configuración y no hay una parte usando un límite distinto.
