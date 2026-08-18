# ContadorAI

Aplicación personal para organizar ingresos, compras en cuotas, gastos fijos y evaluar nuevos gastos. Los datos se guardan únicamente en el navegador mediante `localStorage`.

## Probar en la computadora

1. Instala Node.js LTS.
2. Abre esta carpeta en Terminal.
3. Ejecuta `npm install` y después `npm run dev`.

## Publicar con GitHub Pages

1. Crea en GitHub un repositorio llamado `contador-ai` y sube todos los archivos de esta carpeta (no solo `src`).
2. En la Terminal de esta carpeta ejecuta `npm install` y `npm run deploy`.
3. En GitHub abre **Settings → Pages** y elige la rama `gh-pages`.

La configuración usa rutas relativas (`base: "./"`), por lo que también funciona si el repositorio tiene otro nombre.

> Los datos no se sincronizan entre dispositivos. Usa **Ajustes → Descargar respaldo** para conservarlos o pasarlos a otro navegador.
