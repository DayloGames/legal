# Seguimiento interno de información legal faltante

Este archivo reúne las verificaciones y los datos que todavía faltan. No se copia al directorio `site/` ni se publica en el sitio legal. Quitar los avisos de los documentos públicos no significa que estos puntos estén resueltos.

Última revisión: 23 de diciembre de 2026.

## Prioridad alta — privacidad y operación

### 1. Inventario real de proveedores y encargados

- **Documento relacionado:** Política de privacidad, §5.
- **Falta:** confirmar los servicios activos y la configuración efectiva de Supabase, Render, Cloudflare/R2, Sentry, PostHog, AdMob, Meta, RevenueCat, Apple y Google, y de Expo (650 Industries) para el envío de notificaciones push, junto con Apple Push Notification service y Firebase Cloud Messaging; identificar partners publicitarios, entidades contratadas y cualquier proveedor usado para soporte.
- **Datos a reunir:** entidad legal, función, categorías de datos, región de procesamiento, plazo de retención, subencargados y enlace de privacidad.
- **Criterio de cierre:** inventario contrastado contra producción y consolas, con enlaces y texto público corregidos si existen diferencias.

### 2. Transferencias internacionales

- **Documento relacionado:** Política de privacidad, §6.
- **Falta:** identificar los países o regiones reales de almacenamiento y acceso para cada proveedor (incluido Expo, con sede en Estados Unidos, que procesa el token de envío y el contenido de cada notificación), el mecanismo jurídico aplicable a cada transferencia y las salvaguardas disponibles.
- **Criterio de cierre:** mapa de transferencias validado, mecanismo documentado y canal definido para solicitar información sobre las salvaguardas.

### 3. Retención de registros técnicos y datos de proveedores

- **Documento relacionado:** Política de privacidad, §9.
- **Falta:** obtener y documentar la retención efectiva de registros técnicos de Sentry, Render y Cloudflare, además de cualquier otro proveedor confirmado.
- **También verificar:** que la configuración real y los planes contratados coincidan con esos plazos y que los procesos de eliminación alcancen los datos que corresponda borrar en terceros.
- **Criterio de cierre:** tabla de retención por proveedor y categoría, configuración comprobada y texto público actualizado con cualquier plazo relevante.

## Cierre transversal

### 4. Revisión legal y aprobación de versión

- **Alcance:** Política de privacidad, Términos, Reglas de comunidad, Compras, Soporte, Eliminación de cuenta, Créditos y Licencias de código abierto.
- **Falta:** revisión integral por una persona profesional competente para los mercados donde se distribuirá la app y aprobación de una versión identificable.
- **Criterio de cierre:** versión, fecha, responsable de aprobación y registro de cambios conservados.

### 5. Mercados e idiomas futuros

- **Falta:** antes de distribuir fuera de Argentina, revisar jurisdicción, consumidor, privacidad, menores, publicidad, tiendas, domicilio o canales obligatorios y traducciones para cada país.
- **Criterio de cierre:** checklist por mercado e idioma, traducción revisada y contenido publicado en su ruta estable antes de habilitar la distribución.

### 6. Publicación del modo Versus productivo

- **Estado:** el responsable confirmó el 3 de diciembre de 2026 que Versus ya está productivo. Sus [reglas](documents/es/versus.es.md) se incorporan a `documents/es/` y a la navegación pública, con términos y compras actualizados. Crear cuesta 30 tokens al creador; invitados gratis y sin premios. La plantilla de recompensas futuras queda como borrador.
- **Versiones:** `versus-v1`, `terms-2026-12-03` y `purchases-2026-12-03`, vigentes desde el 3 de diciembre de 2026. Los textos anteriores se conservan en el historial enlazado desde el README.
- **También falta:** desplegar los resúmenes en `LEGAL_RELEASES` y configurar la nueva versión de términos en la API para comunicarla y pedir aceptación. El flujo existente registra versiones de términos/comunidad, pero no impide crear o jugar Versus sin aceptar. Sigue pendiente ese control específico, además de un enlace directo desde la pantalla Legal de mobile y la validación con clientes anteriores y sesiones abiertas.
- **Operación:** contrastar la limpieza de jugadas/desafíos en producción y comprobar el procedimiento de soporte para correcciones y restitución de tokens. La publicación no habilita premios ni modifica la mecánica productiva.
- **Criterio de cierre:** textos publicados, aviso/aceptación comprobados, enlaces accesibles desde la app y funcionamiento de soporte verificado. Los controles y premios futuros requieren trabajo separado.

### 7. Aviso de privacidad por push y Versus

- **Versiones:** `privacy-2026-12-03` identifica la política de push ya publicada. `privacy-2026-12-03-versus` agrega visibilidad, estadísticas y conservación de Versus y registros de aceptación/avisos legales, sin quitar push. `privacy-2026-12-10` agrega la medición de campañas publicitarias en Meta. Las anteriores se conservan en el historial indicado en el README.
- **Verificado en `main` de mobile y API:** registro de instalación incluso sin permiso de push, token de Expo, aceptación por el proveedor y aperturas; eliminación de cuenta y limpieza de registros. La limpieza de Versus conserva jugadas 30 días y desafíos 90 días desde el vencimiento, una vez finalizados; las estadísticas siguen ligadas a la cuenta.
- **Falta:** después de publicar, desplegar fecha/resumen en `LEGAL_RELEASES` y configurar en la API la versión de privacidad vigente (ver punto 8). Este repositorio no activa esa configuración.
- **Criterio de cierre:** política publicada, API con la misma versión y aviso comprobado en una sesión existente. El aviso de privacidad es informativo y no equivale a consentimiento publicitario.

### 8. Medición del uso de la app con PostHog

- **Versión:** `privacy-2026-12-23` agrega la medición, el proveedor y cómo desactivarla. El código de mobile usa el servicio de la Unión Europea, un identificador aleatorio por instalación, sin identificador de cuenta y sin ubicación por IP.
- **Falta:** que una persona profesional valide el fundamento elegido (mejora del servicio, activada por defecto y con opción de desactivarla) y la conservación de estos datos cuando se elimina la cuenta; aceptar el acuerdo de tratamiento de datos de PostHog; y activar en PostHog el descarte de la dirección IP.
- **Retención:** §9 informa 1 año, el plazo fijo del plan gratuito de PostHog ([documentación](https://posthog.com/docs/data/events-retention)). Los planes pagos tienen otro plazo: revisar §9 antes de cambiar de plan.
- **También falta:** agregar la versión a `LEGAL_RELEASES`, configurar `LEGAL_PRIVACY_VERSION=privacy-2026-12-23` en la API y actualizar los formularios de Google Play y App Store antes de publicar un build con la clave de PostHog.
- **Criterio de cierre:** política publicada antes del primer build con medición y formularios de las tiendas actualizados.

## Puntos cerrados por los cambios incorporados en `main`

Los PR #4 y #5 completaron o documentaron bases jurídicas, consentimiento publicitario y ATT, control de edad, aceptación de términos, eliminación de cuentas invitadas, verificación de titularidad, exportación de datos, colisión de cuentas, ofertas y cancelaciones, reportes de jugadores/grupos/anuncios, catálogo de Picture Cross, listas de palabras y avisos de software de código abierto. Esos puntos se retiraron del seguimiento activo al resolver el conflicto con `main`.
