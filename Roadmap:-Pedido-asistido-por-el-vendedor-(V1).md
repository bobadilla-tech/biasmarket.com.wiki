**Objetivo:** que el vendedor pueda crear un pedido en nombre del comprador usando su **número de WhatsApp (obligatorio)** y que el comprador lo vea con un enlace privado, sin registrarse, sin correo y sin contraseña. Guardar el pedido en una cuenta con Google es opcional, pero se invita a hacerlo en el momento correcto (cuando el pago ya está validado) y el seguimiento del pedido funciona como incentivo.

**Cómo usar este documento**
- Cada bloque `### [ID]` es un issue de GitHub. Copia el título y el cuerpo.
- Los IDs (A1, B2...) son provisionales. Al crear los issues en GitHub, reemplaza "Depende de: A1" por el número real (`#123`).
- El orden de las fases es el orden sugerido para un solo desarrollador.
- Los nombres de campos, endpoints y rutas son propuestas. Ajústalos a lo que ya existe en el código.

**Milestones sugeridos:** `Pedido asistido - Base`, `Pedido asistido - Vendedor`, `Pedido asistido - Comprador`, `Pedido asistido - Seguimiento`, `Pedido asistido - Cuenta y cierre`.

**Qué cambió en esta versión (cuenta en el momento correcto y seguimiento)**
- Google **sigue siendo opcional**, pero ya no es un botón perdido: se invita a guardar el pedido en una cuenta en momentos concretos (después de validar el pago, con un banner no bloqueante y al confirmar la entrega). Ver D3.
- Nueva **Fase G (seguimiento post-compra)**: avisos de avance por WhatsApp (manuales), línea de tiempo y confirmación de recepción. El seguimiento completo es el incentivo para crear la cuenta.
- Tras reclamar, **el enlace sigue funcionando** (antes D2 pedía sesión). Así el comprador nunca se queda sin acceso, por ejemplo si Google falla dentro del navegador de Instagram.
- D1 contempla los navegadores integrados (Instagram, Twitter) donde el inicio de sesión de Google puede fallar.
- F1 y F2 agregan pruebas y métricas para decidir con datos si hace falta un empujón más fuerte (ver backlog).

**Qué cambió antes (número obligatorio)**
- El **número de WhatsApp es obligatorio** al crear el pedido. El alias pasa a ser opcional (se usa solo para el saludo).
- El botón "Abrir WhatsApp" siempre abre **el chat directo** con ese número.
- Se agrega una entidad de **contacto de comprador por tienda** (A2), para agrupar los pedidos de un mismo número y avisar al vendedor si ya compró antes.
- Como un número mal escrito manda el enlace a otra persona, se agrega una **confirmación del número** antes de abrir WhatsApp y se permite corregirlo mientras el pedido no se haya abierto.
- La página pública muestra el número **enmascarado** para que el comprador vea que es suyo.
- El número **no es una credencial**: el acceso sigue siendo solo el enlace con token. Sin verificación, tener el número de alguien no da acceso a su pedido.

**Decisiones ya tomadas**
- El comprador no necesita cuenta, correo ni contraseña para ver su pedido.
- El acceso es un enlace con un token aleatorio largo, nunca el número ni el alias.
- No hay verificación por número ni WhatsApp automático en V1. El vendedor copia y pega el mensaje o abre el chat con el mensaje precargado.
- Google solo sirve para guardar el pedido en una cuenta. **Es opcional y nunca bloquea** ver el pedido, pagar ni subir el comprobante. No se vuelve obligatorio en V1.
- **Se invita a crear la cuenta en el momento correcto, no al entrar:** nunca antes de que exista un pago validado; después, en la página tras validar el pago, con un banner no bloqueante en cada visita y con un recordatorio al confirmar la entrega (D3). Las invitaciones también se pueden mencionar en los avisos de WhatsApp (G1).
- **El seguimiento es el incentivo.** Lo esencial sigue gratis por el enlace (estado actual, número de seguimiento, foto de lo empacado, cómo pagar). La línea de tiempo completa con fechas y el historial de todos sus pedidos viven en la cuenta (G2, D2).
- **El enlace sigue funcionando después de reclamar.** Reclamar suma la cuenta, no quita el acceso por enlace.
- **Los avisos de avance (G1) no regeneran el token** ni incluyen un enlace nuevo; remiten al enlace que el comprador ya recibió. Solo "reenviar el enlace" (B3) genera un token nuevo.
- Se respetan las reglas de pago actuales: adelanto del 30% solo en recojo, comprobante validado manualmente, nunca "pagado" sin un pago registrado.
- **El comprobante lo puede registrar el comprador (desde su enlace) o el vendedor (desde el detalle del pedido).** Ambos crean el mismo registro de pago y solo cambia el campo `uploadedBy`. Así se cubre el caso en que el comprador manda la captura solo al vendedor por el chat.
- **El pago que registra el vendedor queda validado en el mismo paso** ("Registrar y validar"), porque es él quien confirma el dinero en su app del banco. El que sube el comprador queda "Por validar". Si prefieres un control extra, es un cambio de un solo criterio en B4.

---

## Mapa de dependencias

```
A1 ── A2 ── A3 ── A4 ── B1 ── B2 ── B3 ── B4
 │     │                          │
 │     └──────────────────────────┤
 └── C1 ── C2 ── C3               │
      │     └──── C4 ◄────────────┘
      └── D1 ── D2 ── D3 (invitar a crear cuenta)
C1, B3 ── E1 (seguridad y privacidad)
B3, C4 ── G1 (avisos manuales de avance)
C4, E1, D1 ── G2 (línea de tiempo)
C2, C4 ── G3 (confirmar recepción)
D1, G2 ── D2 ; D1, D2, G2, A4 ── D3
B3, B4, C3, C4, E1, G1, G2, G3, D2, D3 ──► F1 (QA y piloto) ──► F2 (métricas)
```

**Dependencias de pagos:** B4 depende de A4 y B3. C3 depende de A4. F1 depende también de B4.

**Dependencias de cuenta y seguimiento:** G1 depende de B3 y C4. G2 depende de C4, E1 y D1. G3 depende de C2 y C4. D2 depende de D1 y G2. D3 depende de D1, D2, G2 y A4. F1 depende de G1, G2, G3, D2 y D3.

**Orden sugerido:** A1, A2, A3, A4, C1, B1, B2, B3, B4, C2, C3, C4, E1, D1, G1, G2, G3, D2, D3, F1, F2.

La Fase G se numera así para no renombrar los IDs existentes. En el documento aparece antes de la D porque D2 y D3 dependen de ella.

---

## Fase A: Base de datos y API del vendedor
*Milestone: Pedido asistido - Base*

### [A1] Modelo de datos para pedidos asistidos y acceso por token
**Labels:** `backend`, `database`, `pedido-asistido`
**Depende de:** nada

**Descripción**
Extender el modelo de pedido para soportar pedidos creados por el vendedor y acceso por enlace privado.

Campos propuestos en `Order`:
- `source`: enum `MARKETPLACE` | `VENDOR_ASSISTED` (por defecto `MARKETPLACE`)
- `createdByUserId`: vendedor que lo creó (nullable en pedidos normales)
- `buyerPhone`: texto en formato E.164 (por ejemplo `+51987654321`), **obligatorio si `source = VENDOR_ASSISTED`**
- `buyerAlias`: texto, opcional (solo para el saludo)
- `accessTokenHash`: hash del token (nunca guardar el token en claro)
- `accessTokenRevokedAt`: fecha, nullable
- `claimedByUserId` y `claimedAt`: nullable, se llenan al reclamar con Google
- `phoneVerified`: boolean, por defecto `false`, para verificar en el futuro sin migrar datos

**Criterios de aceptación**
- [ ] Migración de Prisma creada y aplicada sin romper los pedidos existentes
- [ ] Los pedidos existentes quedan con `source = MARKETPLACE` y sin número
- [ ] Existe una validación (a nivel de aplicación o de base de datos) que exige `buyerPhone` cuando `source = VENDOR_ASSISTED`
- [ ] Existe un índice para buscar por `accessTokenHash`
- [ ] El token nunca se guarda en claro en la base de datos
- [ ] `buyerAlias` es opcional

---

### [A2] Normalización de números y contacto de comprador por tienda
**Labels:** `backend`, `database`, `pedido-asistido`
**Depende de:** A1

**Descripción**
Crear una función que normalice y valide números de celular, y una entidad `BuyerContact` por tienda para agrupar los pedidos de un mismo número.

`BuyerContact`: `storeId`, `phone` (E.164), `alias` (último usado), `createdAt`. Único por (`storeId`, `phone`).

**Criterios de aceptación**
- [ ] Normaliza entradas como `987654321`, `987 654 321`, `+51 987 654 321` y `51987654321` a `+51987654321`
- [ ] Rechaza números inválidos con un mensaje claro (largo incorrecto, letras, celular peruano que no empieza con 9)
- [ ] Define y documenta qué pasa con números de otros países (aceptar con prefijo internacional o rechazar en V1)
- [ ] Cada pedido asistido se asocia a un `BuyerContact` de su tienda, que se crea si no existe
- [ ] Un vendedor solo puede consultar los contactos de **su** tienda; nunca los de otras
- [ ] Tests unitarios de la función de normalización con casos válidos e inválidos
- [ ] Tests de integración del aislamiento entre tiendas

---

### [A3] Endpoint para crear un pedido asistido
**Labels:** `backend`, `api`, `pedido-asistido`
**Depende de:** A2

**Descripción**
`POST /vendor/orders/assisted` (ruta propuesta). Crea un pedido en nombre de un comprador usando la misma lógica de pedido que el checkout, y devuelve el enlace privado una sola vez.

**Criterios de aceptación**
- [ ] Solo un usuario con rol de vendedor de esa tienda puede usarlo (multi-tenant: nunca crea pedidos en otra tienda)
- [ ] Recibe `buyerPhone` (obligatorio), `buyerAlias` (opcional), método de entrega y productos con cantidades
- [ ] Rechaza número vacío o inválido, cantidades 0 o negativas y productos de otra tienda
- [ ] Valida stock y usa los precios actuales
- [ ] Genera un token aleatorio de al menos 128 bits, guarda solo su hash y devuelve el enlace completo en la respuesta de creación
- [ ] El pedido se guarda con `source = VENDOR_ASSISTED` y `createdByUserId`
- [ ] Devuelve cuántos pedidos previos tiene ese número en esa tienda (para el aviso "ya compró antes")
- [ ] El número **no** vincula ni da acceso a ninguna cuenta existente
- [ ] Tests de integración: éxito, validaciones, permisos y aislamiento entre tiendas

---

### [A4] Reglas de pago, estado y registro de pagos para pedidos asistidos
**Labels:** `backend`, `payments`, `pedido-asistido`
**Depende de:** A3

**Descripción**
Reutilizar las reglas del checkout para que un pedido asistido no pueda saltarse los pagos, y dejar listo el registro de pagos que usarán tanto el comprador (C3) como el vendedor (B4).

Campos propuestos en `Payment` (ajustar a la entidad existente si ya hay una):
- `orderId`, `amount`, `method` (Yape, Plin, efectivo), `operationCode`, `paidAt`
- `receiptFileKey`: captura en MinIO (bucket privado)
- `uploadedBy`: enum `BUYER` | `SELLER`, y `registeredByUserId` cuando lo registra el vendedor
- `status`: enum `PENDING_REVIEW` | `VALIDATED` | `REJECTED` | `VOIDED`
- `validatedAt`, `validatedByUserId`, `voidedAt`, `voidReason`

**Criterios de aceptación**
- [ ] El pedido nace en estado pendiente de pago
- [ ] Recojo: se calcula el adelanto configurado (30% por defecto). Courier: pago completo
- [ ] El vendedor no puede marcar el pedido como pagado sin registrar un pago o validar un comprobante
- [ ] No se puede marcar entregado un pedido sin pago, respetando la regla existente
- [ ] Si la tienda no tiene métodos de pago configurados, el pedido muestra un aviso claro en lugar de campos vacíos
- [ ] Hay tests que cubren los casos de "pagado sin pago" y "entrega sin pago"
- [ ] Existe un registro de pago con `uploadedBy` (`BUYER` o `SELLER`) y estado (`PENDING_REVIEW`, `VALIDATED`, `REJECTED`, `VOIDED`)
- [ ] El estado del pedido se calcula a partir de la suma de pagos **validados**, nunca desde un campo editable a mano
- [ ] El saldo pendiente se calcula con los pagos validados (adelanto de 30% en recojo, pago completo en courier)
- [ ] Un código de operación no se puede repetir dentro de la misma tienda sin una confirmación explícita (la validación se expone para que la use B4)
- [ ] Los pagos anulados no cuentan en el saldo y quedan en el historial

---

## Fase B: Panel del vendedor
*Milestone: Pedido asistido - Vendedor*

### [B1] Pantalla "Nuevo pedido" en el panel del vendedor
**Labels:** `frontend`, `vendor-panel`, `pedido-asistido`
**Depende de:** A3

**Descripción**
Formulario en el dashboard del vendedor (`/dashboard/<tienda>/orders/new`, ruta propuesta) con: **número de WhatsApp (obligatorio)**, alias opcional, entrega (recojo o courier), selección de productos con cantidades y total en vivo.

**Criterios de aceptación**
- [ ] El número de WhatsApp es el primer campo y es obligatorio, con prefijo +51 por defecto y mensaje de error claro si es inválido
- [ ] Muestra el número ya formateado (por ejemplo `+51 987 654 321`) para que el vendedor lo verifique
- [ ] Al escribir un número que ya tiene pedidos en la tienda, muestra "Este número ya tiene N pedidos contigo" y rellena el alias anterior
- [ ] El alias se marca como opcional
- [ ] Muestra el total actualizado al cambiar cantidades
- [ ] No permite crear con total 0
- [ ] Botón "Crear pedido" deshabilitado mientras se envía, para evitar duplicados
- [ ] Funciona bien en celular (el vendedor lo usará mucho desde el móvil)
- [ ] Muestra los errores del servidor de forma legible (stock, producto no disponible)

---

### [B2] Pantalla "Pedido creado" con mensaje y apertura de WhatsApp
**Labels:** `frontend`, `vendor-panel`, `pedido-asistido`
**Depende de:** B1

**Descripción**
Después de crear, mostrar el número de pedido y un mensaje ya redactado con el enlace privado. Como el número es obligatorio, el botón principal abre directamente el chat con el comprador.

Plantilla de ejemplo (sin alias, el saludo es genérico):
> ¡Hola{ alias}! 💜 Ya registré tu pedido en {tienda}.
> Aquí puedes ver el resumen, el estado y cómo pagar:
> {enlace}
> Cualquier duda me escribes por aquí 🌸

**Criterios de aceptación**
- [ ] Botón principal "Enviar por WhatsApp" abre `https://wa.me/<número sin +>?text=<mensaje>` con el chat directo y el mensaje precargado
- [ ] Antes de abrir, muestra el número en grande con "Se enviará a +51 987 654 321. ¿Es correcto?" y un botón "Corregir número"
- [ ] Botón secundario "Copiar mensaje" para pegarlo en Instagram, Twitter u otro chat, con aviso de confirmación
- [ ] Si falla el portapapeles, el texto queda seleccionable para copiarlo a mano
- [ ] Si no hay alias, el saludo funciona sin quedar con espacios ni signos sueltos
- [ ] Los datos del mensaje (alias, tienda) se escapan y codifican correctamente en la URL
- [ ] El enlace completo solo se muestra en esta pantalla y desde el detalle del pedido

---

### [B3] Detalle del pedido: corregir número, volver a enviar y regenerar enlace
**Labels:** `frontend`, `backend`, `vendor-panel`, `pedido-asistido`
**Depende de:** B2, C1

**Descripción**
En el detalle de un pedido asistido el vendedor debe poder reenviar el mensaje, corregir el número si se equivocó y regenerar el enlace si se mandó a la persona equivocada. Como el token solo se guarda hasheado, "volver a enviar" genera un token nuevo. Los avisos de avance de G1 no usan este botón ni regeneran el token.

**Criterios de aceptación**
- [ ] El detalle muestra la etiqueta "Pedido asistido", quién lo creó y el número del comprador
- [ ] Botón "Enviar por WhatsApp" y "Copiar mensaje" disponibles en cualquier momento (generan un token nuevo)
- [ ] **Corregir número:** permitido solo mientras el comprador nunca abrió el enlace ni reclamó el pedido. Al cambiarlo, se regenera el token y el anterior deja de funcionar
- [ ] Botón "Regenerar enlace" invalida el token anterior de inmediato y muestra el nuevo, con confirmación previa
- [ ] Un enlace revocado muestra una página clara en vez de un error técnico (ver C2)
- [ ] Muestra la lista de otros pedidos del mismo número en esa tienda
- [ ] Endpoints restringidos al vendedor dueño del pedido, con tests

---

### [B4] Registrar pago desde el detalle del pedido (vendedor)
**Labels:** `frontend`, `backend`, `payments`, `vendor-panel`, `pedido-asistido`
**Depende de:** A4, B3

**Descripción**
A veces el comprador manda el comprobante solo al vendedor por el chat. El vendedor debe poder registrarlo en el pedido sin pedirle al comprador que lo suba otra vez. Botón "Registrar pago" en el detalle del pedido (asistido o normal) con captura, monto, método, código de operación y fecha. El pago queda validado en el mismo paso ("Registrar y validar").

**Criterios de aceptación**
- [ ] Botón "Registrar pago" en el detalle del pedido, visible solo para el vendedor dueño de ese pedido
- [ ] Campos: captura (imagen o PDF), monto, método (Yape, Plin o efectivo), código de operación y fecha. Monto y método son obligatorios; la captura es obligatoria salvo en efectivo al recoger
- [ ] El monto se precarga con el adelanto o el saldo pendiente y se puede editar
- [ ] El pago se guarda con `uploadedBy = SELLER`, estado `VALIDATED`, quién lo registró y cuándo
- [ ] Un pedido solo pasa a pagado (o adelanto pagado) si existe al menos un pago validado con monto. No existe un botón suelto de "marcar como pagado"
- [ ] El saldo pendiente se recalcula con los pagos registrados y el pedido no queda como pagado si falta saldo
- [ ] Código de operación repetido en la misma tienda: aviso con enlace al pedido donde ya se usó, y requiere confirmación explícita para continuar
- [ ] Si el comprador ya subió un comprobante por validar, el vendedor puede validarlo en vez de crear uno nuevo, para evitar duplicados
- [ ] Se puede anular un pago registrado por error indicando el motivo, y queda en auditoría
- [ ] La captura se guarda en un bucket privado y se sirve con URL firmada, con las mismas validaciones de tipo y tamaño que C3
- [ ] Funciona bien en celular
- [ ] Tests: permisos, aislamiento entre tiendas, cálculo de saldo, código duplicado, pago anulado y validación de un comprobante del comprador

---

## Fase C: Experiencia del comprador por enlace
*Milestone: Pedido asistido - Comprador*

### [C1] API pública de seguimiento por token
**Labels:** `backend`, `api`, `security`, `pedido-asistido`
**Depende de:** A1

**Descripción**
`GET /public/orders/:token` (ruta propuesta). Devuelve el pedido solo a quien tiene el token válido.

**Criterios de aceptación**
- [ ] Busca por hash del token y responde igual (404 genérico) si no existe, está revocado o es inválido
- [ ] Devuelve solo lo necesario: tienda, productos, totales, estado, instrucciones de pago, entrega y su dirección si la ingresó
- [ ] Devuelve el número **enmascarado** (`+51 9** *** 321`), nunca completo
- [ ] No devuelve datos internos (ID del vendedor, notas internas, otros pedidos)
- [ ] No existe ningún endpoint que liste, busque o permita acceder a pedidos solo con un número o un alias
- [ ] Limitación de intentos por IP para frenar adivinación
- [ ] Respuesta con `Cache-Control: no-store` y `Referrer-Policy: no-referrer`
- [ ] Tests: token válido, inválido, revocado y exceso de intentos

---

### [C2] Página pública del pedido `/pedido/[token]`
**Labels:** `frontend`, `buyer`, `pedido-asistido`
**Depende de:** C1

**Descripción**
Página en Next.js que muestra el pedido sin login, con el estilo de Bias Market y pensada primero para celular.

**Criterios de aceptación**
- [ ] Muestra saludo (con alias si existe), estado del pedido, productos, total y datos de la tienda
- [ ] Muestra "Pedido para +51 9** *** 321" y un enlace "¿No es tu número? Avísale a la tienda" que explica cómo contactar al vendedor
- [ ] Muestra cómo pagar (Yape/Plin) y el adelanto o total según la entrega
- [ ] Estado vacío o de error claro cuando el enlace es inválido o fue revocado, con indicación de contactar al vendedor
- [ ] La página lleva `noindex` y no aparece en sitemap ni en buscadores
- [ ] No carga scripts de terceros que puedan filtrar el enlace por el referrer
- [ ] Texto en español, con carga rápida en conexiones móviles lentas
- [ ] Sin necesidad de iniciar sesión ni de dar ningún dato personal
- [ ] No muestra ninguna invitación a crear cuenta mientras no exista un pago validado (las reglas de cuándo invitar están en D3)

---

### [C3] Subir comprobante de pago desde el enlace
**Labels:** `frontend`, `backend`, `payments`, `pedido-asistido`
**Depende de:** C1, C2, A4

**Descripción**
Permitir al comprador subir la captura de su pago desde la página pública, reutilizando el flujo actual de comprobantes (MinIO) y la validación manual del vendedor. Genera un registro de pago (A4) con origen comprador y estado por validar. El vendedor también puede registrar pagos por su cuenta desde el detalle del pedido (B4).

**Criterios de aceptación**
- [ ] Autorización por token (no por sesión) para subir solo al pedido propio
- [ ] Validación de tipo (imagen/PDF) y tamaño máximo, con mensajes claros
- [ ] El comprobante se guarda como pago con `uploadedBy = BUYER` y estado `PENDING_REVIEW`, visible en el panel del vendedor para validar
- [ ] El estado del pedido no cambia a pagado hasta que el vendedor valide
- [ ] El archivo se guarda en un bucket no público y se sirve con URL firmada
- [ ] No se puede subir a un pedido con token revocado

---

### [C4] Estados y avisos del pedido para el comprador
**Labels:** `frontend`, `buyer`, `pedido-asistido`
**Depende de:** C2, B3

**Descripción**
Mostrar de forma simple el avance (pendiente de pago, comprobante en revisión, pagado, empacado, enviado o listo para recojo, entregado) con información de seguimiento cuando exista.

**Criterios de aceptación**
- [ ] Cada estado tiene un texto claro para el comprador
- [ ] Se muestra número de seguimiento y foto de lo empacado cuando el vendedor los registre
- [ ] Un pedido cancelado o vencido explica qué ocurrió y a quién escribir
- [ ] Los cambios de estado hechos por el vendedor se reflejan al recargar la página
- [ ] Cada pago muestra su origen ("Enviado por ti" o "Registrado por la tienda"), monto y fecha, para que el comprador pueda avisar si algo no cuadra
- [ ] Un pago anulado por la tienda se muestra como anulado, con el saldo actualizado

---

## Fase G: Seguimiento post-compra (el incentivo para crear la cuenta)
*Milestone: Pedido asistido - Seguimiento*

La idea de esta fase: lo esencial es gratis por el enlace, y el seguimiento completo es la razón natural para guardar el pedido en una cuenta. El ID "G" se mantiene para no renombrar los existentes.

### [G1] Avisos manuales de avance por WhatsApp
**Labels:** `frontend`, `backend`, `vendor-panel`, `pedido-asistido`
**Depende de:** B3, C4

**Descripción**
Cuando el vendedor cambia el estado de un pedido asistido (pago validado, empacado, enviado o listo para recojo, entregado), la app le ofrece un botón "Avisar al comprador" con un mensaje ya redactado para ese estado, que abre el chat directo igual que en B2. Sin API y sin costo, coherente con la decisión de no automatizar WhatsApp en V1.

Los avisos **no incluyen un enlace nuevo ni regeneran el token**: remiten al enlace que el comprador ya recibió en el chat. Si el vendedor necesita reenviar el enlace, usa B3.

Plantilla de ejemplo para "pago validado":
> ¡Hola{ alias}! 💜 Recibí tu pago de tu pedido en {tienda} ✅
> Puedes ver cómo va en el enlace que te envié antes. Si quieres guardarlo para no perder el seguimiento, ahí mismo puedes hacerlo con Google. Te aviso cuando salga 🌸

**Criterios de aceptación**
- [ ] Al cambiar el estado, aparece "Avisar al comprador" (opcional y descartable, nunca obligatorio para avanzar el pedido)
- [ ] Hay una plantilla por estado: pago validado, empacado, enviado (con número de seguimiento si existe), listo para recojo y entregado
- [ ] Abre `https://wa.me/<número sin +>?text=<mensaje>` con la confirmación del número de B2 y ofrece "Copiar mensaje" como alternativa
- [ ] No genera ni cambia el token en ningún caso
- [ ] Las plantillas de "pago validado" y "entregado" incluyen una frase corta que invita a guardar el pedido en la cuenta, **solo si el pedido aún no fue reclamado** (D3)
- [ ] Si no hay alias, el saludo funciona sin espacios ni signos sueltos
- [ ] Queda registrado en el historial del pedido que el vendedor abrió el aviso (sin guardar el número completo en logs)
- [ ] Funciona bien en celular
- [ ] Tests: plantilla por estado, pedido sin alias, el token no cambia y solo el vendedor dueño puede usarlo

---

### [G2] Línea de tiempo del pedido
**Labels:** `frontend`, `backend`, `buyer`, `pedido-asistido`
**Depende de:** C4, E1, D1

**Descripción**
Historial con fecha y hora de cada cambio ("Pago validado · lunes 10:15", "Enviado · martes 16:40"). Usa el registro de auditoría de E1, o un historial de estados dedicado si esa auditoría no está pensada para mostrarse al comprador. Es el principal incentivo para guardar el pedido: la línea de tiempo completa se ve cuando el pedido está reclamado.

**Criterios de aceptación**
- [ ] Sin cuenta, la página sigue mostrando lo esencial: estado actual, fecha del último cambio, número de seguimiento y foto de lo empacado (C4). Nada necesario para recibir el pedido queda escondido
- [ ] Con el pedido reclamado, muestra la línea de tiempo completa con fechas y horas, incluidos los pagos (origen, monto y anulaciones), tanto en la página del enlace como en "Mi cuenta"
- [ ] Sin cuenta, y solo cuando D3 permite invitar, se muestra un adelanto atenuado de la línea de tiempo con el texto "Guarda este pedido para ver todo el historial"
- [ ] Solo se muestran eventos pensados para el comprador (sin notas internas ni datos del vendedor)
- [ ] Las horas se muestran en zona horaria de Perú (`America/Lima`)
- [ ] Respuesta con `Cache-Control: no-store`
- [ ] Tests: pedido sin reclamar (resumen), pedido reclamado (completa) y eventos internos no expuestos

---

### [G3] Confirmar recepción
**Labels:** `frontend`, `backend`, `buyer`, `pedido-asistido`
**Depende de:** C2, C4

**Descripción**
Cuando el pedido está enviado, listo para recojo o entregado, la página pública muestra "Ya lo recibí". Cierra el ciclo con una confirmación real del comprador y es uno de los momentos de D3 para invitar a guardar el pedido. En V1 no hay flujo de disputas: "Hay un problema" solo lleva a escribirle a la tienda.

**Criterios de aceptación**
- [ ] Botón "Ya lo recibí" visible solo en estados enviado, listo para recojo o entregado, autorizado por token (sin cuenta)
- [ ] La confirmación queda con fecha en el historial y el vendedor la ve en el detalle del pedido
- [ ] La confirmación del comprador no reemplaza el estado "entregado" que marca la tienda; se muestra aparte
- [ ] "Hay un problema" es solo un enlace para contactar a la tienda, sin flujo de disputas
- [ ] Tras confirmar se muestra un agradecimiento y, según D3, la invitación a guardar el pedido
- [ ] Solo se puede confirmar una vez y no con un token revocado
- [ ] Tests: token válido, token revocado, estado no permitido y doble confirmación

---

## Fase D: Cuenta con Google (opcional, invitada en el momento correcto)
*Milestone: Pedido asistido - Cuenta y cierre*

### [D1] Reclamar el pedido con Google
**Labels:** `backend`, `frontend`, `auth`, `pedido-asistido`
**Depende de:** C1, C2

**Descripción**
En la página del pedido, un bloque "Guardar este pedido en mi cuenta" con "Continuar con Google". Al volver, el pedido queda asociado a la cuenta del comprador. Cuándo se muestra el bloque lo define D3. Google nunca es requisito para ver el pedido, pagar ni subir el comprobante.

**Criterios de aceptación**
- [ ] El flujo exige tener el token válido del pedido para poder reclamarlo (Google solo identifica, no autoriza por sí solo)
- [ ] Solo se acepta el correo de Google si viene marcado como verificado
- [ ] Si ya existe un usuario con ese correo, se usa esa cuenta. Si no, se crea
- [ ] Se llena `claimedByUserId` y `claimedAt`
- [ ] El número del pedido **no** se copia como verificado a la cuenta ni se usa para vincular cuentas automáticamente
- [ ] Un pedido ya reclamado no puede ser reclamado por otra cuenta
- [ ] Si el comprador no reclama, el enlace sigue funcionando igual
- [ ] El comprador puede rechazar sin perder acceso ("Ahora no")
- [ ] Tras reclamar, el enlace con token sigue funcionando igual: reclamar suma la cuenta, no quita el acceso
- [ ] Si el navegador integrado de una app (Instagram, Twitter, etc.) bloquea el inicio de sesión de Google, se muestra una instrucción clara para abrir el enlace en el navegador del teléfono y un botón "Copiar enlace". Mientras tanto el pedido sigue accesible
- [ ] Antes de salir a Google se aclara qué se guarda (correo y nombre) y para qué
- [ ] Tests: éxito, correo no verificado, pedido ya reclamado, token inválido y enlace que sigue funcionando después de reclamar

---

### [D2] Pedidos reclamados en "Mi cuenta"
**Labels:** `frontend`, `buyer`, `pedido-asistido`
**Depende de:** D1, G2

**Descripción**
Que el pedido reclamado aparezca en el panel de cuenta del comprador junto con sus demás pedidos, con su línea de tiempo completa (G2). Es el "premio" concreto de crear la cuenta: ver todos sus pedidos y su seguimiento en un solo lugar.

**Criterios de aceptación**
- [ ] Aparece en el historial con etiqueta del origen
- [ ] Cada pedido reclamado muestra su línea de tiempo completa y sus pagos
- [ ] Tras reclamar, el enlace con token **sigue funcionando sin pedir sesión** (no se bloquea al comprador que lo abre desde otro dispositivo o desde el navegador de una app)
- [ ] El vendedor ve que el pedido fue reclamado, sin ver datos de la cuenta del comprador
- [ ] El comprador puede ver sus pedidos reclamados desde cualquier dispositivo

---

### [D3] Invitar a guardar el pedido en el momento correcto
**Labels:** `frontend`, `backend`, `buyer`, `auth`, `analytics`, `pedido-asistido`
**Depende de:** D1, D2, G2, A4

**Descripción**
Reglas de cuándo y cómo se invita al comprador a "Guardar este pedido en mi cuenta" con Google. La invitación nunca bloquea ver, pagar ni subir el comprobante. Se pide cuando el comprador ya está contento, no al entrar.

Momentos de invitación:
1. **Pago validado:** al abrir la página después de que el vendedor valide el primer pago, bloque destacado: "¡Pago confirmado! Guarda este pedido para no perder tu seguimiento".
2. **Banner no bloqueante** en cada visita posterior, colapsable y con "Ahora no".
3. **Recepción o entrega:** recordatorio al confirmar la recepción (G3) o cuando el pedido pasa a entregado.
4. **Chat de WhatsApp:** frase corta en los avisos de "pago validado" y "entregado" (G1).

Beneficio que se comunica: "Recibe el avance de tu pedido con todo el historial y ve todos tus pedidos en un solo lugar".

**Criterios de aceptación**
- [ ] No se muestra ninguna invitación mientras no exista un pago validado (calculado con los pagos validados de A4)
- [ ] No se muestra en pedidos cancelados, vencidos ni ya reclamados
- [ ] Se muestra como máximo una invitación a la vez por página
- [ ] "Ahora no" oculta el banner por un tiempo configurable (propuesta: 7 días) y se recuerda en el navegador, con manejo de errores por si el almacenamiento falla
- [ ] La invitación del momento 3 aparece aunque el comprador haya descartado el banner antes
- [ ] La invitación es siempre un bloque dentro de la página, nunca un modal ni una pantalla intermedia
- [ ] Se registran eventos de analítica `invitación mostrada`, `clic`, `ahora no` y `pedido reclamado`, con el momento (`pago_validado`, `banner`, `entrega`, `adelanto_línea_de_tiempo`), sin guardar número, token ni correo en el evento
- [ ] Los textos y las reglas (días de espera, momentos activos) son fáciles de ajustar sin tocar la lógica
- [ ] Texto en español, claro y corto, pensado para celular
- [ ] Tests: sin pago validado no invita, con pago validado sí, "Ahora no" respetado, pedido reclamado no invita y orden de prioridad entre momentos

---

## Fase E: Seguridad y privacidad
*Milestone: Pedido asistido - Cuenta y cierre*

### [E1] Revisión de seguridad, privacidad y auditoría
**Labels:** `security`, `backend`, `pedido-asistido`
**Depende de:** C1, B3

**Descripción**
Como ahora se guarda el celular de personas que no se registraron, la privacidad pesa más que antes.

**Criterios de aceptación**
- [ ] Registro de auditoría: quién creó, corrigió el número, regeneró el enlace, cambió el estado, registró o anuló un pago de cada pedido asistido, y cuándo
- [ ] Límites de creación por vendedor para detectar abuso (ráfagas de pedidos, muchos números distintos en poco tiempo)
- [ ] Verificado que ningún log guarda el token en claro ni el número completo
- [ ] Verificado que un vendedor no puede ver ni modificar pedidos ni contactos de otra tienda
- [ ] Verificado que el comprador solo ve su pedido con su token, y que conocer un número no da acceso a nada
- [ ] Aviso breve de privacidad en la página pública: quién tiene su número (la tienda) y para qué se usa (avisarle de su pedido)
- [ ] Mecanismo para que el comprador pida borrar su número y alias (contactando a la tienda o a Bias Market) y proceso documentado para atender esa petición
- [ ] Documentado qué pasa con los datos de un pedido asistido nunca reclamado y cuánto tiempo se conservan
- [ ] Los números no se usan para marketing ni se comparten entre tiendas
- [ ] Al reclamar con Google solo se pide el alcance mínimo (correo verificado y nombre) y queda documentado para qué se usan esos datos
- [ ] Los eventos de analítica de D3 y los avisos de G1 no guardan número completo, token ni correo
- [ ] La línea de tiempo (G2) solo expone eventos pensados para el comprador, verificado con tests

---

## Fase F: Cierre y medición
*Milestone: Pedido asistido - Cuenta y cierre*

### [F1] QA end-to-end y piloto con KoreaLexa
**Labels:** `qa`, `pedido-asistido`
**Depende de:** B3, B4, C3, C4, E1, G1, G2, G3, D2, D3

**Criterios de aceptación**
- [ ] Flujo completo probado en celular y en computadora: crear con número, enviar por WhatsApp, abrir enlace, subir comprobante, validar pago, cambiar estados, reclamar con Google
- [ ] Los dos caminos de pago probados: comprobante subido por el comprador desde su enlace y pago registrado por el vendedor desde el detalle
- [ ] Casos de pago probados: código de operación repetido, adelanto de 30% con saldo pendiente, pago anulado, validar un comprobante que el comprador ya había subido
- [ ] Casos límite probados: número con espacios o con +51, número inválido, número duplicado en la misma tienda, número mal escrito corregido antes de abrir, enlace regenerado, enlace revocado, pedido sin métodos de pago, producto sin stock, pedido sin alias
- [ ] Probado con enlaces abiertos desde WhatsApp, Instagram y Twitter
- [ ] Inicio de sesión con Google probado dentro de esos navegadores integrados: si falla, se ve la instrucción para abrir en el navegador del teléfono y el pedido sigue accesible
- [ ] Momentos de invitación probados: no aparece antes del pago validado, aparece tras validar, el banner respeta "Ahora no", el recordatorio aparece al confirmar recepción y no aparece en pedidos reclamados, cancelados o vencidos
- [ ] Después de reclamar, el enlace original sigue funcionando desde otro dispositivo
- [ ] Avisos de G1 probados por estado, sin regenerar el token, y confirmación de recepción (G3) probada de punta a punta
- [ ] Línea de tiempo probada con pedido sin reclamar (resumen) y reclamado (completa)
- [ ] Piloto con 5 a 10 pedidos reales de KoreaLexa
- [ ] Lista de problemas encontrados convertida en issues

---

### [F2] Métricas del pedido asistido
**Labels:** `analytics`, `backend`, `pedido-asistido`
**Depende de:** F1

**Descripción**
Medir si la idea cumple su objetivo: generar curiosidad y registrar compradores.

**Criterios de aceptación**
- [ ] Pedidos asistidos vs pedidos del marketplace, por tienda y por semana
- [ ] Porcentaje de pedidos asistidos abiertos por el comprador
- [ ] Porcentaje de pedidos asistidos reclamados con Google, y porcentaje de reclamo sobre los pedidos con pago validado (a quienes sí se les invitó). Meta inicial propuesta: 30%
- [ ] Embudo de invitación por momento (`pago_validado`, `banner`, `entrega`, `adelanto_línea_de_tiempo`): mostradas, clics, "Ahora no" y reclamos, para saber qué momento funciona mejor
- [ ] Porcentaje de pedidos en los que el vendedor usó "Avisar al comprador" (G1) y porcentaje de compradores que confirmaron recepción (G3)
- [ ] Regla de decisión: si tras el piloto el reclamo queda por debajo de la meta, evaluar el "empujón más fuerte" del backlog y compararlo contra estos números
- [ ] Porcentaje de compradores que repiten (mismo número, más de un pedido)
- [ ] Tiempo entre creación del pedido y primer pago
- [ ] Porcentaje de pagos registrados por el vendedor vs subidos por el comprador (indica si el comprador realmente usa la subida desde el enlace)
- [ ] Vista simple en el panel del administrador, sin mostrar números ni datos personales

---

## Backlog para después de V1

Se dejan fuera a propósito. Cada uno se puede convertir en issue cuando toque.

- **Verificación del número por WhatsApp o SMS:** cuando exista API. Se aprovecha `phoneVerified` y los números ya guardados.
- **Envío automático del mensaje por WhatsApp:** el mismo texto de la plantilla, enviado por API en vez de abrir el chat a mano.
- **Asociación automática por número:** cuando el número esté verificado, vincular pedidos asistidos con cuentas existentes y mostrarlos en "Mi cuenta" sin reclamar.
- **Inicio de sesión con número + código de WhatsApp** como alternativa a Google.
- **Recuperar el enlace desde la pestaña de seguimiento** con un código enviado al número (requiere verificación).
- **Correo transaccional:** servicio dedicado en lugar de Gmail, para compradores que dejen correo.
- **Plantilla de mensaje configurable por tienda.**
- **Pedidos asistidos en lote:** crear varios pedidos a la vez desde una hoja de cálculo.
- **Empujón más fuerte para crear cuenta (solo si el piloto no llega a la meta de F2):** exigir la cuenta únicamente después de validado el pago y solo para funciones extra (línea de tiempo completa, confirmar recepción, recompra rápida). Nunca para ver el pedido ni pagar. Se compara contra el piloto antes de adoptarlo.
- **Reenviar el mismo enlace sin regenerarlo:** guardar el token cifrado (o un segundo token de solo lectura) para poder incluir el enlace en los avisos de G1 sin invalidar el anterior.
- **Recompra rápida** para compradores con cuenta, a partir de sus pedidos anteriores.
- **Recordatorio al vendedor por pedido sin movimiento:** aviso cuando un pedido lleva N días pendiente de pago o con comprobante por validar.
- **Flujo de incidencias** para "Hay un problema" (G3), cuando exista un proceso para atender disputas.
- **Avisos automáticos de avance:** cuando exista API de WhatsApp o verificación del número, las plantillas de G1 se envían solas.
