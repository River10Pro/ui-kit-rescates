# UI Kit - Sistema de rescates y adopciones

Librería de componentes hecha con HTML y CSS3 puro, sin frameworks.

## Cómo usar
Enlaza la hoja de estilos y abre `index.html` en el navegador:

    <link rel="stylesheet" href="style.css">

## Componentes

| Componente | Clases |
|---|---|
| Botones | `btn` + `btn-primario`, `btn-secundario` o `btn-peligro` |
| Formularios | `formulario`, `campo` (con `input` o `select`) |
| Tarjetas | `tarjetas` (rejilla), `tarjeta`, `tarjeta-icono` |
| Alertas | `badge` + `badge-alta`, `badge-media`, `badge-baja` o `badge-estado` |

Ejemplo:

    <button class="btn btn-primario">Adoptar</button>
    <span class="badge badge-alta">Alta</span>

## Personalización
Los colores, espacios y la tipografía se cambian en `:root` dentro de `style.css`.
