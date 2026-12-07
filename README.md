# CYBERLAB — Examen Final Interactivo

Aplicación React + Vite para presentar de forma interactiva el Examen Final Transversal de Ciberseguridad Cloud y Contenedores de DUOC UC.

## Cómo abrirla con Visual Studio Code

1. Descomprime el archivo ZIP en una carpeta de Windows, por ejemplo `Documentos\\CIBERSEGURIDAD-INTERACTIVA`.
2. En VS Code selecciona **Archivo > Abrir carpeta** y abre esa carpeta.
3. En VS Code selecciona **Terminal > Nuevo terminal**.
4. Ejecuta, uno por uno:

```powershell
npm install
npm run dev
```

5. Abre en Edge la dirección que muestre Vite, normalmente `http://127.0.0.1:5173`.

> Requiere Node.js y npm. Puedes comprobarlos con `node -v` y `npm -v`.

## Qué puedes hacer

- Navegar por cuatro ítems y consultar **27 capturas reales** extraídas del informe.
- Ampliar las capturas en una ventana, con una breve explicación.
- Entrar a **Iniciar presentación** y avanzar entre **10 escenas** con los botones o las flechas del teclado.
- Consultar y copiar el **guion por expositor** (Felipe / José) con duración aproximada de 5:45.
- Leer un resumen de resultados y limitaciones.

## Avisos importantes

- **No cambia ni reemplaza las actividades de AWS.** EC2 quedó incompleto por una política de permisos de AWS Academy. Las actividades Apache2, MySQL/phpMyAdmin, Metasploit y DVWA se realizaron localmente en Ubuntu WSL.
- La app es un **recurso interactivo de presentación**. El profesor solicitó expresamente **informe + PPT + video**. No reemplaces el PPT sin autorización del profesor.
- Las capturas originales del informe pueden contener **nombre y RUT en el Bloc de notas**. Por privacidad, **no publiques ni despliegues esta app en Internet sin revisar y anonimizar las imágenes**. Úsala localmente en tu computador para presentar y grabar.
- Las evidencias son **imágenes estáticas**. Los botones no ejecutan pruebas reales ni se conectan a AWS, Docker o DVWA.

## Grabación del video

Abre la aplicación, pulsa **Iniciar presentación**, y utiliza **Xbox Game Bar**, **Clipchamp** o **OBS Studio** para grabar la pantalla mientras explican las diez escenas. El guion está incluido debajo de cada escena; pueden ocultarlo para la grabación. El profesor indicó un máximo de **6 minutos**.

## Estructura del proyecto

- `src/main.jsx`: aplicación, navegación, galería y presentador.
- `src/data.js`: contenido de las secciones y guiones.
- `src/style.css`: estilos.
- `public/evidencias`: 27 capturas reales del documento.

## Autores

Felipe González y José Rosales · Ingeniería en Informática · DUOC UC · Diciembre de 2026.
