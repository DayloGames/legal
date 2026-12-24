# Daylo Games — documentación legal

Este repositorio público contiene los documentos legales de Daylo Games y el sitio que los publica. Los textos fuente están en [`documents/es/`](documents/es/).

Las [Reglas del modo Versus](documents/es/versus.es.md) se publican en `/es/versus/` y forman parte de los términos vigentes. Describen la función productiva: crear cuesta 30 tokens al creador, los invitados juegan gratis y no hay premios. Los archivos de `propuestas/versus/` conservan el trabajo previo y la plantilla de recompensas futuras; no se publican en el sitio.

GitHub Pages publica el sitio en `https://daylogames.github.io/legal/`, y el sitio `daylo-web` (Cloudflare Worker) lo sirve también en `https://daylogames.com/legal/` mediante un proxy en `src/pages/legal/[...path].ts`. El flujo manual **Publish legal site** genera las páginas en `/es/`, conserva redirecciones desde las antiguas rutas `/borradores/es/` y compila el directorio `site/` con Jekyll.

El [plan de modales legales para mobile](propuestas/versus/04-plan-modales-legales-mobile.es.md) distingue el primer inicio de los avisos por actualización. Su base ya está incorporada en `main` de mobile y API. Los términos enlazan las reglas de Versus; el acceso directo desde la pantalla Legal de mobile y los controles específicos de aceptación de Versus siguen pendientes.

Para publicar, seleccionar **GitHub Actions** como fuente en **Settings → Pages** y ejecutar el flujo desde **Actions**. Las actualizaciones deben conservar las mismas URLs.

La actualización del 3 de diciembre de 2026 incorpora Versus a términos, compras y privacidad, y conserva lo publicado sobre push. Versiones: `terms-2026-12-03`, `purchases-2026-12-03`, `versus-v1` y `privacy-2026-12-03-versus`. Se conserva tanto la [política de push `privacy-2026-12-03`](https://github.com/DayloGames/legal/blob/8866fd167d18b7e62ffc0f2f70156ddb2826baf4/documents/es/privacy.es.md) como los [términos anteriores](https://github.com/DayloGames/legal/blob/8866fd167d18b7e62ffc0f2f70156ddb2826baf4/documents/es/terms.es.md), las [condiciones de compras anteriores](https://github.com/DayloGames/legal/blob/8866fd167d18b7e62ffc0f2f70156ddb2826baf4/documents/es/purchases.es.md) y la [política del 26 de octubre](https://github.com/DayloGames/legal/blob/036aba72cd897cdfcfaddb029ebace0bc13c3d89/documents/es/privacy.es.md) mediante enlaces inmutables.

La actualización del 10 de diciembre de 2026 incorpora a la política de privacidad la medición de campañas publicitarias en Meta (versión `privacy-2026-12-10`). Se conserva la [política `privacy-2026-12-03-versus`](https://github.com/DayloGames/legal/blob/9727bae4384cb0dc30d934bc8807beda325d40a8/documents/es/privacy.es.md) mediante un enlace inmutable.

La actualización del 23 de diciembre de 2026 incorpora a la política de privacidad la medición del uso de la app con PostHog (versión `privacy-2026-12-23`) y regenera los avisos de licencias. Se conserva la [política `privacy-2026-12-10`](https://github.com/DayloGames/legal/blob/c93c56371ee1e27ba1a5f127b7b163ad5b204a34/documents/es/privacy.es.md) mediante un enlace inmutable.

Publicar primero estos textos. Después, desplegar sus fechas/resúmenes en `LEGAL_RELEASES` de la API y configurar `LEGAL_TERMS_VERSION=terms-2026-12-03` y `LEGAL_PRIVACY_VERSION=privacy-2026-12-23`, conservando `LEGAL_COMMUNITY_VERSION`. Los términos incorporan las reglas de Versus y compras; privacidad genera un aviso informativo separado. Mergear o publicar este repositorio no modifica esas variables. Los textos ya publicados se pueden consultar aunque el aviso en mobile todavía no esté activado.

Si se agrega una página mantenida manualmente en `site/es/<ruta>/index.md` o `site/en/<ruta>/index.md`, debe usar `layout: default` y no incluir `generated_page: true`; el generador la preservará. El seguimiento de información y verificaciones todavía necesarias está en [`PENDIENTES.md`](PENDIENTES.md) y no forma parte del sitio publicado.
