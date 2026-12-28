# SuperHábitos

PWA de hábitos para uso diario en iPhone, con API para Atajos y bot de Telegram. Qué hace y estructura: `README.md`. Decisiones: `docs/ARCHITECTURE.md`. Qué sigue: `docs/ROADMAP.md`. Textos en español argentino, sin emojis en la interfaz.

## Verificación

- Siempre: `npm run lint && npm run typecheck && npm test && npm run build`.
- Si toca pantallas, sincronización o la entrada: también `npm run e2e` (usa el Chrome instalado y su propio build).

## Reglas

- El servidor toma el usuario de la sesión o del token, nunca del cliente. Drizzle se conecta salteando RLS: toda consulta filtra por usuario.
- Fechas: siempre en la zona horaria del usuario con `date-fns-tz`. Prohibido `toISOString().split('T')`.
- Los registros llevan `client_id`; los reintentos no pueden duplicar.
- La lógica va en `lib/domain` como funciones puras con tests.
- El bot confirma antes de escribir.
- Todo tiene que funcionar sin conexión y dentro de los planes gratuitos (`docs/FREE_TIER.md`).
- three.js se carga solo cuando se usa el personaje: no importarlo desde código común.
- No correr migraciones contra la base real sin confirmación.
- No commitear ni pushear sin que se pida. Sin atribuciones de asistentes en commits.
