# Ejemplo práctico: Tarjeta de perfil

En este ejemplo construiremos una tarjeta de perfil interactiva usando HTML, CSS y JavaScript.

## Resultado final

Al terminar tendrás una tarjeta que muestra información de un usuario, con un botón que cambia el tema entre claro y oscuro.

## HTML — estructura de la tarjeta

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tarjeta de Perfil</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="tarjeta">
        <img class="avatar" src="https://i.pravatar.cc/100" alt="Avatar">
        <h2 class="nombre">María García</h2>
        <p class="rol">Desarrolladora Frontend</p>
        <p class="bio">Apasionada por crear interfaces accesibles y bonitas.</p>
        <button class="btn-tema" id="btn-tema">🌙 Modo oscuro</button>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

## CSS — estilos de la tarjeta

```css
:root {
    --fondo: #f0f4f8;
    --fondo-tarjeta: #ffffff;
    --texto: #1e293b;
    --texto-secundario: #64748b;
    --acento: #3b82f6;
}

body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background-color: var(--fondo);
    transition: background-color 0.3s;
}

.tarjeta {
    background: var(--fondo-tarjeta);
    border-radius: 16px;
    padding: 2rem;
    text-align: center;
    width: 280px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    transition: all 0.3s;
}

.avatar {
    border-radius: 50%;
    width: 100px;
    height: 100px;
    margin-bottom: 1rem;
    border: 3px solid var(--acento);
}

.nombre {
    font-size: 1.4rem;
    color: var(--texto);
    margin-bottom: 0.25rem;
}

.rol {
    color: var(--acento);
    font-weight: 600;
    margin-bottom: 0.75rem;
}

.bio {
    color: var(--texto-secundario);
    font-size: 0.9rem;
    margin-bottom: 1.5rem;
}

.btn-tema {
    background: var(--acento);
    color: white;
    border: none;
    padding: 0.5rem 1.25rem;
    border-radius: 999px;
    cursor: pointer;
    font-size: 0.9rem;
    transition: opacity 0.2s;
}

.btn-tema:hover {
    opacity: 0.85;
}

/* Tema oscuro */
body.oscuro {
    --fondo: #0f172a;
    --fondo-tarjeta: #1e293b;
    --texto: #f1f5f9;
    --texto-secundario: #94a3b8;
}
```

## JavaScript — lógica del botón

```javascript
const boton = document.getElementById('btn-tema');

boton.addEventListener('click', () => {
    document.body.classList.toggle('oscuro');

    const estaOscuro = document.body.classList.contains('oscuro');
    boton.textContent = estaOscuro ? '☀️ Modo claro' : '🌙 Modo oscuro';
});
```

## Conceptos aplicados

- **Variables CSS** para gestionar los dos temas sin duplicar código
- **`classList.toggle`** para añadir/quitar clases con JavaScript
- **Transiciones CSS** para animar el cambio de tema suavemente
- **Flexbox** para centrar la tarjeta en la pantalla

!!! success "¡Pruébalo!"
    Abre `index.html` con Live Server y haz clic en el botón para ver el cambio de tema en acción.
