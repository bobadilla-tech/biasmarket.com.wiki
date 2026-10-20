## 1. Propósito

Implementar en BiasMarket un flujo en el que el vendedor pueda crear un pedido en nombre de un comprador. El comprador recibe un enlace privado que permite consultar el pedido sin registrarse, sin correo y sin contraseña. La cuenta con Google es opcional y se ofrece cuando ya existe un pago validado.

Esta funcionalidad busca reducir la fricción para los compradores que prefieren coordinar por WhatsApp y, a la vez, ayudar a que las tiendas utilicen BiasMarket para presentar información de pedidos y gestionar su seguimiento.

## 2. Objetivos de V1

- Permitir que el vendedor cree un pedido para un comprador.
- Exigir un número de WhatsApp del comprador y permitir un alias opcional.
- Compartir el pedido por WhatsApp mediante un chat directo y un mensaje precargado; también permitir copiar el mensaje.
- Permitir al comprador consultar el pedido desde un enlace privado, sin iniciar sesión.
- Permitir que el comprador suba un comprobante de pago desde el enlace.
- Permitir que el vendedor registre y valide pagos recibidos directamente por chat.
- Mostrar el estado actual y los datos necesarios para pagar y recibir el pedido.
- Ofrecer avisos manuales de avance, línea de tiempo y confirmación de recepción.
- Ofrecer reclamar/guardar el pedido con Google sin quitar el acceso por enlace.
- Aplicar medidas de seguridad, privacidad, auditoría y medición del piloto.

## 3. No objetivos de V1

No forman parte de esta versión, salvo decisión posterior del equipo:
- Envío automático de mensajes por la API de WhatsApp.
- Verificación del número por WhatsApp o SMS.
- Vinculación automática de pedidos a una cuenta solo por coincidencia de número.
- Inicio de sesión mediante número telefónico y código.
- Recuperación de enlaces mediante código enviado al teléfono.
- Recompra rápida, pedidos en lote, recordatorios automáticos al vendedor y flujos de disputa.
- Uso del teléfono del comprador para marketing sin consentimiento.

## 4. Actores y responsabilidades

### Vendedor
- Crea el pedido con número de WhatsApp, productos, cantidades y modalidad de entrega.
- Comparte el enlace privado con el comprador.
- Registra/valida pagos recibidos por su cuenta.
- Revisa comprobantes subidos por el comprador.
- Actualiza el estado, agrega seguimiento/foto cuando aplique y envía avisos manuales.

### Comprador
- Abre el enlace privado.
- Consulta productos, total, pago, entrega y estado.
- Sube comprobante si pagó por un método que lo permite.
- Puede confirmar la recepción cuando el estado lo permite.
- Puede guardar el pedido en una cuenta con Google, de forma opcional.

### Plataforma
- Valida permisos, tienda, productos, cantidades, stock y reglas de pago.
- Genera un token privado aleatorio y almacena únicamente su hash.
- Expone al comprador solo los datos necesarios de su pedido.
- Registra eventos de pago y cambios de estado.
- Protege los comprobantes y aplica controles de acceso, limitación de intentos y auditoría.

## 5. Flujo funcional completo

1. El vendedor entra al panel de su propia tienda y selecciona “Nuevo pedido”.
2. Introduce el WhatsApp obligatorio, alias opcional, modalidad de entrega, productos y cantidades.
3. El sistema normaliza el número, valida los datos, disponibilidad/stock, precios y permisos.
4. El sistema crea el pedido como `VENDOR_ASSISTED`, asocia el contacto comprador a esa tienda y crea el token privado. Solo almacena el hash del token.
5. La pantalla de confirmación muestra el pedido y un mensaje listo para WhatsApp. Antes de abrir el chat, se confirma visualmente el número destinatario.
6. El comprador abre el enlace y consulta el pedido sin iniciar sesión.
7. El comprador puede subir un comprobante; queda pendiente de revisión. Si envía la captura directamente por chat, el vendedor puede registrar y validar el pago desde el panel.
8. El estado de pago se calcula únicamente a partir de pagos registrados y validados; no se permite marcar pagado con un botón sin evidencia de pago registrada.
9. El vendedor cambia los estados de preparación/entrega y puede abrir un mensaje manual de WhatsApp para informar al comprador.
10. El comprador consulta el estado actualizado y, cuando corresponde, confirma recepción.
11. Después de un pago validado, la plataforma puede invitar al comprador a guardar el pedido con Google. Rechazar la invitación no bloquea ninguna acción.
12. Si el comprador reclama el pedido, este aparece en “Mi cuenta” con su línea de tiempo completa. El enlace original continúa funcionando.

## 6. Reglas de negocio que deben respetarse

- `buyerPhone` es obligatorio para `source = VENDOR_ASSISTED`; `buyerAlias` es opcional.
- El número de teléfono no permite acceder al pedido ni vincula automáticamente una cuenta.
- El acceso público requiere el token privado válido.
- El token debe ser aleatorio, con al menos 128 bits de entropía, y nunca almacenarse en claro.
- El número del comprador se muestra enmascarado en la página pública.
- El vendedor solo puede consultar/modificar pedidos y contactos de su propia tienda.
- Recojo: adelanto del 30% por defecto, de acuerdo con la configuración/regla vigente.
- Courier: pago completo.
- El comprador puede subir un comprobante que queda `PENDING_REVIEW`.
- El pago registrado por el vendedor queda `VALIDATED` en el mismo paso “Registrar y validar”, según el roadmap.
- El pedido no se considera pagado hasta que exista un pago registrado y validado suficiente.
- Los pagos anulados no cuentan para el saldo y deben permanecer en el historial/auditoría.
- No se permite marcar entregado sin pago, respetando la regla actual del sistema.
- Si no hay métodos de pago configurados, mostrar un aviso comprensible.
- Los avisos manuales de avance no crean ni regeneran tokens.
- Solo la acción explícita de reenviar/regenerar enlace genera un token nuevo e invalida el anterior.
- Reclamar con Google suma la asociación a la cuenta; no elimina ni restringe el enlace privado.
- La invitación a crear cuenta no se muestra antes de que exista un pago validado, ni para pedidos cancelados, vencidos o ya reclamados.

## 7. Estados y pagos

### Estados visibles propuestos
- Pendiente de pago.
- Comprobante en revisión.
- Pago validado / pagado o adelanto pagado.
- Empacado.
- Enviado.
- Listo para recojo.
- Entregado.
- Cancelado o vencido, si el modelo actual lo contempla.

El equipo debe mapear estos estados a los enums y transiciones existentes, evitando duplicar sistemas de estados.

### Registro de pagos
Campos propuestos para adaptar al modelo existente:
- Pedido asociado.
- Monto, método, código de operación y fecha.
- Clave de archivo del comprobante en almacenamiento privado.
- Origen (`BUYER` o `SELLER`) y usuario que lo registró cuando corresponda.
- Estado (`PENDING_REVIEW`, `VALIDATED`, `REJECTED`, `VOIDED`).
- Datos de validación/anulación, responsable y motivo.

El saldo debe calcularse a partir de pagos validados. El código de operación repetido dentro de una tienda requiere advertencia y confirmación explícita, según el issue A4/B4.

## 8. Seguridad y privacidad

- Buscar el pedido por hash del token; respuestas genéricas para token inválido, inexistente o revocado.
- Aplicar limitación de intentos para dificultar adivinación de tokens.
- No exponer número completo, notas internas, identificadores internos del vendedor ni otros pedidos en la página pública.
- Añadir `Cache-Control: no-store`, `Referrer-Policy: no-referrer` y `noindex` donde corresponde.
- Evitar scripts de terceros que puedan filtrar el token por `Referer`.
- Guardar comprobantes en almacenamiento privado y servirlos mediante URL firmada.
- Validar tipo y tamaño de archivos.
- No guardar tokens ni teléfonos completos en logs ni eventos de analítica.
- Auditar creación/corrección de número, regeneración de enlace, cambios de estado, registro/anulación de pagos.
- Definir proceso de solicitud de borrado y periodo de conservación para pedidos no reclamados.
- No compartir contactos entre tiendas ni utilizar sus números para marketing sin consentimiento.
- Revisar aislamiento multi-tenant en todos los endpoints y pantallas.

## 9. Cuenta de Google

- Google es opcional: nunca bloquea consulta, pago ni subida de comprobante.
- El token válido del pedido es necesario para reclamarlo; Google por sí solo no autoriza la asociación.
- Solo aceptar correo marcado como verificado.
- Un pedido reclamado no puede asociarse a otra cuenta.
- No marcar el teléfono como verificado ni usarlo para vincular cuentas.
- El enlace original debe seguir funcionando después de reclamar.
- Si el navegador integrado de una aplicación bloquea Google, explicar cómo abrir el enlace en el navegador del teléfono y permitir copiar el enlace.
- Explicar qué datos de Google se guardan y para qué.

## 10. Seguimiento y mensajes

Los mensajes de WhatsApp son manuales en V1. La aplicación abre el chat directo con el texto precargado o permite copiar el texto. No se usa la API de WhatsApp.

Plantillas por estado: pago validado, empacado, enviado (con tracking si existe), listo para recojo y entregado. Los avisos no cambian el token. Las invitaciones para guardar el pedido solo aparecen si se cumplen las reglas de D3.

La página pública muestra lo esencial sin cuenta. La línea de tiempo completa con fechas/horas y todos los pedidos reclamados se ofrece dentro de la cuenta; nunca debe ocultarse información imprescindible para pagar o recibir el pedido.

## 11. Analítica y piloto

El piloto propuesto en el roadmap contempla entre 5 y 10 pedidos reales con KoreaLexa. Medir, al menos:
- Pedidos asistidos frente a pedidos de marketplace por tienda y semana.
- Porcentaje de enlaces abiertos.
- Porcentaje de pedidos reclamados con Google, especialmente sobre los que tienen pago validado.
- Embudo de invitación por momento: mostrada, clic, “Ahora no” y pedido reclamado.
- Uso de “Avisar al comprador” y confirmación de recepción.
- Recompras por el mismo número dentro de la misma tienda.
- Tiempo entre creación del pedido y primer pago.
- Proporción de pagos registrados por el vendedor frente a comprobantes subidos por el comprador.

Los eventos de analítica no deben contener token, teléfono completo ni correo. La meta inicial del 30% de reclamo que aparece en el roadmap es una hipótesis para evaluar, no una garantía de rendimiento.

## 12. Milestones sugeridos

1. `Pedido asistido - Base`
2. `Pedido asistido - Vendedor`
3. `Pedido asistido - Comprador`
4. `Pedido asistido - Seguimiento`
5. `Pedido asistido - Cuenta y cierre`

## 13. Secuencia de implementación

Orden sugerido del roadmap: A1, A2, A3, A4, C1, B1, B2, C2, B3, B4, C3, C4, E1, D1, G1, G2, G3, D2, D3, F1, F2.

Las dependencias expresas de cada issue prevalecen sobre esta secuencia. Los nombres de modelos, endpoints, rutas y campos son propuestas: revisar arquitectura, autorización, almacenamiento, checkout, pagos y estados existentes antes de implementar. Reutilizar los componentes actuales siempre que sea seguro y compatible.

## 14. Definition of Done general

Una tarea se considera terminada cuando:
- Cumple sus criterios de aceptación.
- Incluye pruebas apropiadas (unitarias, integración o end-to-end).
- Verifica permisos y aislamiento entre tiendas cuando aplica.
- No expone datos sensibles ni introduce regresiones en pedidos existentes.
- La interfaz está en español y funciona en móvil.
- El equipo documenta decisiones de implementación y cambios de alcance.
- Los cambios de base de datos tienen migración y estrategia segura para datos existentes.
- Se revisan errores, estados vacíos y casos límite.
