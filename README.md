# Camden Lock | Online Language Learning

Sitio web para Camden Lock - aprendizaje de inglés online.

## Desplegar en GitHub Pages

### Opción 1: Repositorio de proyecto (tu-usuario.github.io/CamdenLock)

1. Crea un repositorio en GitHub llamado `CamdenLock` (o el nombre que prefieras).

2. Sube los archivos del proyecto:
   ```bash
   cd CamdenLock
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/CamdenLock.git
   git push -u origin main
   ```

3. En GitHub: **Settings** → **Pages** → en "Source" elige **Deploy from a branch**.

4. En "Branch" selecciona `main` y carpeta `/ (root)`.

5. Guarda. En 1-2 minutos estará disponible en:
   `https://tu-usuario.github.io/CamdenLock/`

### Opción 2: Sitio de usuario (tu-usuario.github.io)

1. Crea un repositorio llamado exactamente `tu-usuario.github.io`.

2. Sube `index.html` y `logo.png` (si lo usas) en la raíz.

3. El sitio estará en `https://tu-usuario.github.io`

## Archivos necesarios

- `index.html` - Página principal
- `logo.png` - Logo (si se usa)
- `.nojekyll` - Indica a GitHub Pages que no procese con Jekyll

## Formulario de contacto

El formulario tiene `action="#"` como placeholder. Para que funcione, integra un servicio como [Formspree](https://formspree.io): crea cuenta, obtén tu endpoint y reemplaza el `action` del form.
