# Mi Tiempo · Carril de la Chupa (Málaga) — Kit PWA

## 1. Publicar gratis en GitHub Pages (HTTPS)
1. Crea un repositorio público en GitHub (por ejemplo `mi-tiempo-malaga`).
2. Sube todos los archivos de esta carpeta (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) a la raíz del repositorio.
3. Ve a **Settings → Pages → Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. En 1 minuto tendrás tu URL HTTPS (`https://TU-USUARIO.github.io/mi-tiempo-malaga/`). Ábrela en Chrome en tu móvil y pulsa **Añadir a pantalla de inicio**.

## 2. Convertirla en APK para Android en el futuro
- **Opción rápida sin código ([PWABuilder](https://www.pwabuilder.com/)):** Pega la URL de tu GitHub Pages en PWABuilder, valida el manifiesto y descarga el paquete Android (TWA / APK).
- **Opción con funciones nativas ([Capacitor](https://capacitorjs.com/docs/android)):** Envuelve esta misma carpeta web en un proyecto Android Studio para generar un APK con notificaciones locales o plugins nativos.
