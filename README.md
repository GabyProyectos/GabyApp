# Oficios Cerca para Android

App para el celular de [Oficios Cerca](https://oficios-cerca.oficioscerca-ar.workers.dev).

## Instalarla

Bajá [OficiosCerca.apk](https://github.com/GabyProyectos/GabyApp/releases/latest/download/OficiosCerca.apk) desde el celular y abrilo. Android avisa que viene de afuera de Play Store: hay que permitirlo una vez.

## Cómo funciona

Es una Trusted Web Activity: abre la página a pantalla completa usando Chrome. Los cambios de la página aparecen solos, sin actualizar la app.

Cada cambio en `main` compila el APK con GitHub Actions. Para publicarlo hace falta el secreto `FIRMA` del repositorio, con el formato `clave:archivo .p12 en base64`. La firma nunca se sube al repositorio.
