# 📦 Guía de Instalación en GitHub

Esta guía te ayudará a publicar tu infografía en GitHub Pages paso a paso.

---

## 🚀 Publicar en GitHub (Método Recomendado)

### Requisitos Previos
- Una cuenta en GitHub (gratis en [github.com](https://github.com))
- Los archivos del proyecto descargados

---

## 📋 Pasos Detallados

### 1️⃣ Crear cuenta en GitHub (si no tienes)
1. Ve a [github.com](https://github.com)
2. Haz clic en "Sign Up" (Registrarse)
3. Completa el registro con tu email
4. Verifica tu correo electrónico

### 2️⃣ Crear un nuevo repositorio
1. Inicia sesión en GitHub
2. Haz clic en el botón **"+"** en la esquina superior derecha
3. Selecciona **"New repository"**
4. Configura tu repositorio:
   - **Repository name:** `infografia-telenovelas` (o el nombre que prefieras)
   - **Description:** "Infografía sobre idealización del romanticismo en telenovelas"
   - **Visibility:** Selecciona **"Public"** (público)
   - ✅ Marca **"Add a README file"** (opcional, ya tienes uno)
   - **License:** Selecciona "MIT License"
5. Haz clic en **"Create repository"**

### 3️⃣ Subir los archivos

#### Opción A: Interfaz Web (Más fácil)
1. En tu repositorio, haz clic en **"Add file"** → **"Upload files"**
2. Arrastra todos los archivos del proyecto:
   - `index.html` (archivo principal - IMPORTANTE)
   - `README.md`
   - `LICENSE`
   - `.gitignore`
3. Escribe un mensaje de commit: "Subir infografía inicial"
4. Haz clic en **"Commit changes"**

#### Opción B: Git Command Line (Para usuarios avanzados)
```bash
# Clona tu repositorio
git clone https://github.com/TU-USUARIO/infografia-telenovelas.git
cd infografia-telenovelas

# Copia los archivos al repositorio
cp /ruta/a/tus/archivos/* .

# Añade los archivos
git add .

# Haz commit
git commit -m "Subir infografía inicial"

# Sube los cambios
git push origin main
```

### 4️⃣ Activar GitHub Pages
1. Ve a tu repositorio en GitHub
2. Haz clic en **"Settings"** (Configuración)
3. En el menú izquierdo, busca **"Pages"**
4. En la sección **"Source"** (Fuente):
   - **Branch:** Selecciona `main`
   - **Folder:** Selecciona `/ (root)`
5. Haz clic en **"Save"** (Guardar)

### 5️⃣ Obtener tu URL pública
1. Espera 1-2 minutos para que GitHub procese
2. Refresca la página de Settings → Pages
3. Verás un mensaje verde con tu URL:
   ```
   Your site is published at https://TU-USUARIO.github.io/infografia-telenovelas/
   ```
4. ¡Haz clic en el enlace para ver tu infografía en vivo! 🎉

---

## 🔧 Actualizar tu infografía

Si haces cambios y quieres actualizarlos:

### Método Web:
1. Ve a tu repositorio
2. Haz clic en el archivo que quieres editar
3. Haz clic en el ícono del lápiz (editar)
4. Haz los cambios
5. Haz clic en "Commit changes"
6. GitHub Pages se actualizará automáticamente en 1-2 minutos

### Método Git:
```bash
# Haz tus cambios en los archivos locales
# Luego:
git add .
git commit -m "Descripción de los cambios"
git push origin main
```

---

## 🌟 Personalizar tu URL (Opcional)

Si quieres un dominio personalizado como `www.tu-infografia.com`:

1. Compra un dominio (en Namecheap, GoDaddy, etc.)
2. En GitHub Pages Settings, añade tu dominio personalizado
3. Configura los registros DNS en tu proveedor de dominios
4. Espera 24-48 horas para la propagación DNS

---

## ❓ Solución de Problemas

### "404 - Page not found"
- Verifica que el archivo se llame exactamente `index.html`
- Asegúrate de que GitHub Pages esté activado
- Espera 2-3 minutos después de activar Pages

### "Los estilos no se ven"
- Verifica que todas las fuentes de Google Fonts estén cargando
- Revisa la consola del navegador (F12) para errores

### "No veo mi repositorio"
- Asegúrate de que sea público, no privado
- GitHub Pages solo funciona con repositorios públicos (en cuentas gratuitas)

---

## 📱 Compartir tu Infografía

Una vez publicada, puedes compartir tu URL:
- Por WhatsApp, email, redes sociales
- En tu currículum o portafolio
- Como proyecto académico

---

## 🆘 Ayuda Adicional

- **Documentación oficial de GitHub Pages:** https://docs.github.com/en/pages
- **Tutoriales de Git:** https://git-scm.com/docs
- **Contacto del desarrollador:** gonzalezacevedoscristofer@gmail.com

---

## ✅ Checklist Final

Antes de compartir tu infografía, verifica:
- [ ] El archivo `index.html` está en el repositorio
- [ ] GitHub Pages está activado
- [ ] La URL funciona correctamente
- [ ] Todos los estilos se ven bien
- [ ] Las animaciones funcionan
- [ ] Es responsive (se ve bien en móvil)
- [ ] Actualizaste el README con tu URL real

---

¡Felicidades! 🎉 Tu infografía está ahora publicada y accesible para todo el mundo.
