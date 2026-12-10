# CODEX MISIONES - Keys (solo GitHub)

Esto es un generador de keys temporales que funciona en **GitHub Pages** (sin servidor, sin Netlify).

## Cómo funciona
- La key lleva dentro la **fecha de expiración** + una **firma HMAC-SHA256**.
- La app CODEX MISIONES verifica la firma y la expiración **localmente** (offline), usando el mismo secreto.
- No hay base de datos central: el "control" es el secreto. Quien conozca el secreto puede generar keys.

## Publicar en GitHub Pages
1. Crea un repo en GitHub y sube el contenido de esta carpeta.
2. En GitHub: Settings -> Pages -> Deploy from branch -> main / / (root).
3. Tu generador quedará en https://TU-USUARIO.github.io/TU-REPO/.

## Conectar con la app
- En la app, coloca el mismo secreto en un archivo secret.txt junto a CODEX MISIONES.exe (una sola línea con el secreto), o recompila la app con tu secreto.
- Genera una key en la web y pégala en la app.

> Nota: como no hay servidor, no existe "revocar" una key ya emitida (solo expira por tiempo). Para invalidar todo, cambia el secreto y recompila/redistribuye la app.
