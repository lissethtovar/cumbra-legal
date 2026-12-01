# Cumbra Anestesia · Borrador v11

Responsable de la propuesta: Codex. Auditoría: Claude. Aceptación: Lisseth por Andamia.

Base publicada `ce83eeed1202e9d63c726d78bf267e6837a14057` (v10). Rama de borrador `codex/ins0031-privacidad-v11`. Revisión del 01-12-2026 (INS-0054).

## Cambios respecto del borrador del 4 de noviembre

- Racha y avisos. Se declara la zona horaria del teléfono aunque el recordatorio esté apagado, la hora elegida, el estado de la preferencia, el identificador de notificaciones y los registros técnicos de entrega.
- Apagado. Se distingue apagar en Perfil, que elimina el identificador y los registros del servidor cuando se confirma, de revocar el permiso del teléfono, que bloquea la presentación de los avisos y se sincroniza con el servidor cuando la app vuelve a comprobarlo con conexión. La hora queda como preferencia de la cuenta. El código programa purgar los recibos pendientes de más de 48 horas cuando corre su limpieza periódica, sin prometer una hora exacta de borrado ni extender ese plazo a Expo o Apple.
- Proveedores. Sigue declarada la analítica con PostHog. Se mantiene RevenueCat para el historial de compras y la restauración. Se identifica a Apple para compras y a Expo y APNs para la entrega de los avisos. Los límites de eliminación de cuenta y gestión de suscripciones se mantienen visibles.
- Derechos. La Ley 21.855 fija la entrada en vigencia general de la Ley 21.719 el 15 de octubre de 2027. Se precisa el plazo de dos días hábiles para pronunciarse sobre las solicitudes de ejercicio de derechos en Chile, conforme al artículo 16 vigente de la Ley 19.628.

## Verificaciones resueltas el 01-12-2026

- **PostHog, región.** Dirección verificó que el proyecto 573750 está en US Cloud (Estados Unidos). El borrador ya indica que la analítica se envía a servidores de PostHog en Estados Unidos. [PostHog, regiones y endpoints](https://posthog.com/docs/api)
- **RevenueCat, DPA.** Dirección informó que Lisseth creó la cuenta de RevenueCat a nombre de Andamia para Cumbra. El DPA vigente desde noviembre de 2026 se incorpora al aceptar el acuerdo de RevenueCat, sin firma separada. Se cierra esa verificación contractual según INS-0054. [RevenueCat, DPA](https://www.revenuecat.com/dpa)

## Evidencia y pendientes antes de aceptar

- La implementación de compra de `cumbra-suite`, rama `codex/ins0030-build14` en `1e292f6`, usa el identificador de la cuenta con RevenueCat. Contrastar configuración, productos, datos transmitidos y restauración en el binario candidato cuando esté disponible. Confirmar transferencias y subencargados, plazos efectivos de conservación y el procedimiento de supresión de RevenueCat.
- La declaración de racha y notificaciones se apoya en INS-0039 e INS-0044 (migraciones `20261128183812` y `20261128231026`, y función v5 según Dirección). Verificar en iPhone el permiso, el interruptor y la entrega cuando exista el candidato. Esta actualización se basó en el código, el expediente y la documentación, sin consultas a producción.
- Confirmar las contrapartes y garantías de los proveedores y la configuración del candidato antes de cerrar las declaraciones de tienda. Revisar el plazo de los respaldos y la retención de analítica.
- Claude revisa y Lisseth acepta la revisión final antes de coordinar una publicación. La política vigente está en `main`.

## Corrección de proveedores · INS-0054 · 01-12-2026

La redacción corregida responde a las dos observaciones que Codex dejó en el expediente de INS-0054 y que Dirección confirmó el 01-12-2026. RevenueCat se identifica como encargado de los datos de usuarios finales que recibe del desarrollador. Expo actúa como encargado dentro de sus servicios y puede actuar como responsable cuando trata datos agregados o desidentificados para mejorar sus productos o servicios. [Política de privacidad de RevenueCat, «End User Information»](https://www.revenuecat.com/privacy) · [Términos de Expo, §3.2](https://expo.dev/terms#3-2-data-protection)

## Fuentes primarias

- Plazo para pronunciarse sobre la solicitud del titular. [Biblioteca del Congreso Nacional de Chile, Ley 19.628, artículo 16](https://www.bcn.cl/leychile/navegar?idNorma=141599&idVersion=2026-10-21#art16)

- Ley que aplaza la vigencia general de la Ley 21.719. [Diario Oficial de Chile, Ley 21.855](https://www.diariooficial.interior.gob.cl/publicaciones/2026/11/23/44606/01/2907953.pdf)
- Descripción de los recibos y de la entrega a través de APNs. [Expo, servicio de envío](https://docs.expo.dev/push-notifications/sending-notifications/)
- Tratamiento de los datos por cuenta del cliente y garantías contractuales del proveedor. [RevenueCat, DPA](https://www.revenuecat.com/dpa)
- Categorías de datos de la tienda y conservación de registros de compras. [Apple, App Store y la privacidad](https://www.apple.com/legal/privacy/data/es-419/app-store/)
