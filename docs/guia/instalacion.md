# Guía de Instalación

En esta sección configurarás tu entorno de desarrollo web desde cero.

## 1. Instalar Visual Studio Code

VS Code es el editor de código más popular para desarrollo web. Descárgalo desde [code.visualstudio.com](https://code.visualstudio.com).

Una vez instalado, ábrelo y verás la pantalla de bienvenida.

## 2. Extensiones recomendadas

Instala las siguientes extensiones desde el panel de extensiones (`Ctrl+Shift+X`):

| Extensión | Descripción |
|-----------|-------------|
| **Live Server** | Recarga el navegador automáticamente al guardar |
| **Prettier** | Formatea el código automáticamente |
| **HTML CSS Support** | Autocompletado de clases CSS en HTML |
| **ESLint** | Detecta errores en JavaScript |

## 3. Instalar Node.js (opcional)

Node.js es necesario si quieres usar herramientas modernas como npm o bundlers.

Descárgalo desde [nodejs.org](https://nodejs.org) e instala la versión **LTS**.

Verifica la instalación:

```bash
node --version
npm --version
```

## 4. Crear tu primer proyecto

```bash
mkdir mi-proyecto-web
cd mi-proyecto-web
```

Crea estos tres archivos básicos:

```
mi-proyecto-web/
├── index.html
├── style.css
└── script.js
```

!!! success "¡Listo!"
    Con esto ya tienes un entorno funcional para empezar a desarrollar.
