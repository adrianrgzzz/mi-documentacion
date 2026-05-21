# Configuración del Proyecto

## Estructura de un proyecto web

Un proyecto web bien organizado tiene esta estructura:

```
mi-proyecto/
├── index.html          # Página principal
├── css/
│   ├── style.css       # Estilos principales
│   └── reset.css       # Reset de estilos del navegador
├── js/
│   ├── main.js         # Lógica principal
│   └── utils.js        # Funciones auxiliares
└── assets/
    └── images/         # Imágenes y recursos
```

## Estructura básica de HTML

Todo archivo HTML debe incluir esta estructura mínima:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi página web</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <header>
        <h1>Bienvenido</h1>
    </header>

    <main>
        <p>Contenido principal aquí.</p>
    </main>

    <footer>
        <p>&copy; 2025 Mi sitio web</p>
    </footer>

    <script src="js/main.js"></script>
</body>
</html>
```

## Configuración de CSS

Define variables CSS para mantener consistencia en el diseño:

```css
/* reset.css */
*, *::before, *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

/* style.css */
:root {
    --color-primario: #3b82f6;
    --color-secundario: #1e293b;
    --color-fondo: #f8fafc;
    --fuente-principal: 'Segoe UI', sans-serif;
    --radio-borde: 8px;
}

body {
    font-family: var(--fuente-principal);
    background-color: var(--color-fondo);
    color: var(--color-secundario);
    line-height: 1.6;
}
```

## Configuración de JavaScript

Usa `DOMContentLoaded` para asegurarte de que el HTML esté cargado antes de ejecutar tu código:

```javascript
document.addEventListener('DOMContentLoaded', () => {
    console.log('Página cargada correctamente');

    // Tu código aquí
    const boton = document.querySelector('#mi-boton');
    boton.addEventListener('click', () => {
        alert('¡Botón pulsado!');
    });
});
```

!!! warning "Buena práctica"
    Coloca siempre el `<script>` justo antes del cierre de `</body>`, o usa el atributo `defer` para evitar bloquear la carga de la página.
