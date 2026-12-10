# UI Kit - Sistema de Rescate y Adopcion Animal
Actividad #5 - Desarrollo de Sistemas Informaticos - UTM
Estudiante: Suarez Choez Juan Leonardo - Refugio Manta - Manabi

## Como usar
1. Abrir `index.html` en el navegador.
2. `style.css` tiene todo el Design System.
3. No se necesita instalar nada, es CSS3 puro.

## Design System - Variables en :root
| Variable | Uso |
| --- | --- |
| --color-primario | Botones, encabezados |
| --color-secundario | Acciones secundarias |
| --color-exito | Exito, badge baja |
| --color-error | Peligro, error |
| --color-advertencia | Advertencia, badge media |

Regla general: `* { box-sizing: border-box }`

## Componentes y clases
- **Botones:** `btn` + `btn-primario` / `btn-secundario` / `btn-peligro`
  Ejemplo: `<button class="btn btn-primario">Guardar</button>`
- **Formularios:** `campo` + `input` / `select`
  Ejemplo: `<input class="input" placeholder="Nombre">`
- **Tarjetas:** `card` + `card-img` + `card-body`
- **Badges urgencia:** `badge` + `badge-alta` / `badge-media` / `badge-baja`
- **Badges estado:** `badge-exito` / `badge-info`
- **Alertas:** `alerta` + `alerta-exito` / `alerta-error` / `alerta-advertencia`

## Accesibilidad
- Todos los `input` tienen `label` con `for`.
- Botones e inputs con `:focus-visible` visible.
- Alertas con `role="alert"`.
- Respeta `prefers-reduced-motion`.

## Responsive
- Menos de 700px: formulario a 1 columna, botones al 100%.
- Grid de tarjetas con `auto-fit` se adapta solo.

## Reutilizacion en Actividad #6
Copiar `style.css` al proyecto de rescates y aplicar las mismas clases en `index.html`, `reportar.html` y `rescates.html`.
Actualización para Pull Request hacia develop.