# Reportes Axtel – APK

## Opción A: sin Android Studio (GitHub, gratis)
1. Crea una cuenta en github.com y un repositorio nuevo (privado está bien).
2. Sube TODO el contenido de esta carpeta (incluida la carpeta oculta .github).
3. Entra a la pestaña "Actions" → "Construir APK" → "Run workflow".
4. A los ~5 min abre la ejecución terminada y descarga "ReportesAxtel-apk" (un zip con app-debug.apk).
5. Pasa el APK al teléfono, ábrelo y permite instalar desde esa fuente.

## Opción B: con Android Studio
npm install
npx cap add android
npx cap sync android
(agrega el permiso CAMERA en android/app/src/main/AndroidManifest.xml)
npx cap open android  →  Build → Build APK(s)
