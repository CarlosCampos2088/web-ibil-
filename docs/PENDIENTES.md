# Estado y pendientes de la web IBIL (05/12/2026)

La web está publicada en https://www.iglesiabautistalogrono.com, en Cloudflare Pages. Cada push a `main` en GitHub (`CarlosCampos2088/web-ibil-`) la reconstruye en uno o dos minutos.

## Cómo se actualiza sola
- **Tarea horaria «IEBIL actualizar web»** (a los :50). Ejecuta `scripts/exportar_feed.py` y sube sermones, shorts y piezas diarias.
  - El exportador consulta oEmbed y oculta los vídeos privados o borrados en YouTube. La lista queda en `privados` de `datos/feed.json`.
  - Las predicaciones de esos vídeos tampoco salen, por el filtro de `eleventy.config.js`.
- **Mensajes diarios**: sesión «IBIL · Mensajes diarios para la web», abierta el 05/12/2026. Carlos pega ahí los mensajes del WhatsApp y esa sesión los corrige y publica en `contenido/reflexion-diaria/`. Sustituye al bot de Telegram, que queda por cancelar en la sesión «IBIL · Redes y vídeos».
- **Noticias**: rutina quincenal, los días 1 y 15 a las 18:00. Desde el 05/12/2026 publica directamente, sin borrador, por decisión de Carlos.

## Decisiones (05/12/2026)
- Sermones: solo sinopsis más el vídeo de YouTube; nunca el texto completo reescrito. Lo que pueda confundir se omite, por indicación del pastor.
- Las preguntas frecuentes de «Qué creemos» están aprobadas y publicadas, con documentación del pastor en Drive.
- El ministerio juvenil está reactivado y se reúne una vez al mes.
- Los 15 vídeos con el audio flojo se borraron de YouTube (Carlos, 05/12). Entre ellos estaba el sermón del 01/11, que se retiró de la web. En `cola_youtube.json` quedan en estado «borrado».
- No hay grabación de los sermones del 8, 15, 22 y 29/11. No es un fallo.
- Fotos:
  - Las favoritas de Carlos están en Drive «20 IBIL/60 Multimedia/Fotos Iglesia/01 Favoritas».
  - Sin pies de foto con nombres.
  - DSC02544 es Carlos (no es Gabriel Pérez) y ya está publicada.
- Mapa: imagen estática de OpenStreetMap; nunca un mapa de Google incrustado.
- Cantata del 20/12: descrita con sencillez (himnos y canciones).
- Calendario público «IBIL · Actividades» (lo mantiene la sesión de Redes y avisos). Desde el 05/12 la web enlaza a la suscripción en /agenda/ y no lo inserta. Las invitaciones automáticas están desactivadas. La agenda sigue saliendo de agenda_iglesia.json.

- Bloqueos de LaLiga (05/12): en horas de partido, los operadores españoles bloquean las IP de Cloudflare y la web no abre en España (unas 45 h al mes: sábados y domingos por la tarde y algún miércoles; nunca el domingo por la mañana). Carlos decide quedarse en Cloudflare: ninguna alternativa gratis se libra. Si la web «no abre», mirar antes https://hayahora.futbol.
- Revisión de calidad en móvil (05/12): entre 99 y 100 en las cuatro categorías de PageSpeed y ningún enlace roto.

## Pendiente de Carlos
1. **Dominio con ñ**: iglesiabautistalogroño.com (xn--iglesiabautistalogroo-vbc.com) muestra todavía la página de aparcamiento de GoDaddy. Hay que crear en GoDaddy, en «Reenvío», una redirección permanente (301), sin enmascaramiento, a https://www.iglesiabautistalogrono.com. Carlos lo deja para otro día.
2. **Search Console**: confirmar si está dado de alta y enviar `/sitemap.xml`.
3. Cloudflare Web Analytics (sin cookies), unos 5 minutos.
4. Comprobar el enlace de privacidad de la app IEBIL Publicador en Google Cloud.
5. Cancelar el bot de Telegram (sesión Redes y vídeos).
6. Confirmar si el pastor revisó «Nosotros» y «Qué creemos» (las preguntas frecuentes sí están aprobadas).
7. La ficha de Google como propietario, las reseñas y los directorios ya están hechos (Carlos, 05/12).

## Ideas para Claude, cuando Carlos diga
- Opcional: subir a 24 px de alto los enlaces legales del pie (ahora 22 px; ya cumplen la norma por el espacio que tienen alrededor).
- Hecho (05/12): borradas las ramas fusionadas fotos-favoritas, mejoras-noche, preguntas-que-creemos y sermon-texto-1018.
- Descartado por Carlos (05/12): no se hacen páginas de Navidad.

## Reglas que no cambian
- Contraseñas y claves las teclea Carlos; nunca en el chat ni en el código.
- Nada de Gabriel Pérez. Sin direcciones de hogares. Sin comprar dominios. Nunca «diezmos».
- Sin cookies y sin banner de cookies. Nada de terceros antes del consentimiento.
- La rama `quitar-hombres-de-valor` no se toca.
- Relevo por contexto (CLAUDE.md global): al cerrar un lote o al pasar de unos 200.000 tokens, se actualiza este archivo y se abre una sesión hermana.
