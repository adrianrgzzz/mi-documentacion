# Despliegue de tu Proyecto Web

Una vez terminado tu proyecto, puedes publicarlo en internet de forma gratuita usando varias plataformas.

## Opción 1: GitHub Pages (recomendado)

GitHub Pages te permite publicar cualquier proyecto estático directamente desde tu repositorio.

### Pasos

1. Sube tu proyecto a un repositorio de GitHub
2. Ve a **Settings → Pages**
3. En *Source*, selecciona la rama `main` y la carpeta `/root`
4. Haz clic en **Save**

Tu sitio estará disponible en:
```
https://tu-usuario.github.io/nombre-repositorio
```

!!! tip "Actualización automática"
    Cada vez que hagas `git push`, GitHub Pages actualizará tu sitio automáticamente.

## Opción 2: Netlify

Netlify ofrece despliegue con arrastrar y soltar, sin necesidad de Git.

1. Accede a [netlify.com](https://www.netlify.com) y crea una cuenta gratuita
2. Arrastra la carpeta de tu proyecto al panel de Netlify
3. En segundos tendrás una URL pública

### Despliegue continuo con Git

También puedes conectar Netlify con tu repositorio de GitHub para despliegue automático:

```bash
# Instala Netlify CLI
npm install -g netlify-cli

# Despliega desde la terminal
netlify deploy --prod
```

## Opción 3: Vercel

Vercel está especialmente optimizado para proyectos JavaScript modernos.

```bash
# Instala Vercel CLI
npm install -g vercel

# Despliega con un solo comando
vercel --prod
```

## Comparativa de plataformas

| Plataforma | Plan gratuito | Dominio personalizado | CI/CD |
|------------|:---:|:---:|:---:|
| GitHub Pages | ✅ | ✅ | ✅ |
| Netlify | ✅ | ✅ | ✅ |
| Vercel | ✅ | ✅ | ✅ |

!!! info "¿Cuál elegir?"
    Para proyectos simples o de aprendizaje, **GitHub Pages** es la opción más sencilla. Para proyectos más complejos con formularios o funciones serverless, considera **Netlify** o **Vercel**.
