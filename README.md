# Oficios Cerca para Android

App para el celular de [Oficios Cerca](https://oficios-cerca.oficioscerca-ar.workers.dev).

## Instalarla

Bajá [OficiosCerca.apk](https://github.com/GabyProyectos/GabyApp/releases/latest/download/OficiosCerca.apk) desde el celular y abrilo. Android avisa que viene de afuera de Play Store: hay que permitirlo una vez.

## Cómo funciona

Es una Trusted Web Activity: abre la página a pantalla completa usando Chrome. Los cambios de la página aparecen solos, sin actualizar la app.

Cada cambio en `main` compila el APK con GitHub Actions. El APK compilado queda en la rama `sin-firmar`. Se firma aparte y se sube a la rama `firmado`: ahí GitHub comprueba que la firma sea la de Oficios Cerca y recién entonces lo publica. La clave de firma nunca se sube al repositorio.

Otra opción es cargar la clave como secreto `FIRMA` (`clave:archivo .p12 en base64`): en ese caso se firma y se publica solo.
