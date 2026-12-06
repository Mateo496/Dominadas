# Camino a las 12 dominadas

App Android (WebView) con un plan abierto de solo tren superior (sesiones de máximo 30 min, desde el 7 de diciembre de 2026) que se ajusta con cada test hasta llegar a 12 dominadas, con cronómetro guiado por voz.

- La página está en `app/src/main/assets/index.html`.
- Cada vez que se sube un cambio a `main`, GitHub Actions compila el APK firmado y lo publica en **Releases**.
- La clave de firma está en `keystore/`. Si se cambia, las actualizaciones ya no se podrán instalar encima de la versión anterior (y se perdería el progreso guardado).
