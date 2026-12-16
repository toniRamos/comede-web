# Web de Comede

Política de privacidad, condiciones de uso, ayuda y portada, en español y en inglés. Son las direcciones que piden App Store Connect, Play Console, la pantalla de Plus y los mensajes de consentimiento de AdMob. Mismo formato que la web de Primeros Pasos.

| Página | Español | Inglés |
|---|---|---|
| Portada | `/` | `/en/` |
| Privacidad | `/privacidad/` | `/en/privacy/` |
| Condiciones | `/condiciones/` | `/en/terms/` |
| Ayuda | `/soporte/` | `/en/support/` |

## Publicarla (Antonio)

**Antes de publicar:** decidir el nombre de la app (ver `docs/nombre.md`). Si cambia, hay que cambiar el nombre en estas páginas y la dirección `WEB` de `movil/src/compras/ids.ts`.

1. Crear en GitHub el repo `comede-web` (público) y subir el contenido de esta carpeta.
2. Activar GitHub Pages (Settings → Pages → rama `main`, carpeta raíz). Quedará en `https://toniramos.github.io/comede-web/`, que es la dirección que ya usa la app.
3. Poner las URL en:
   - App Store Connect: privacidad y soporte;
   - Play Console: política de privacidad;
   - AdMob: mensajes de consentimiento.
4. **app-ads.txt:** AdMob lo busca en la raíz del dominio de la web del desarrollador, no en una subcarpeta. Va en `https://toniramos.github.io/app-ads.txt`, o sea, en el repo `toniramos.github.io`. Ese archivo sirve para todas las apps, con una línea por cuenta de AdMob:
   ```
   google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
   ```
   El número `pub-…` está en AdMob → Ajustes → Información de la cuenta. Hay que poner `https://toniramos.github.io` como web del desarrollador en las fichas de las dos tiendas.

## Pendiente de revisar

- Los textos legales los ha escrito Claude siguiendo el RGPD y las normas de las tiendas. **No los ha revisado un abogado.**
- El correo de contacto es el mismo que el de Primeros Pasos (devapplicationsgames@gmail.com). Cambiarlo si Comede va a tener otro.
- Si se añade Firebase (Crashlytics o Analytics), hay que añadir un apartado a la política: qué datos se recogen, que el encargado del tratamiento es Google y las transferencias a EE. UU.
