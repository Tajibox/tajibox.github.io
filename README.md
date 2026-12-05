# TAJIBOX — Technology Solutions

Sitio web de **TAJIBOX**, socio tecnológico integral nacido en Santa Cruz de la Sierra, Bolivia: software a medida, ERP/CRM, IA, cloud y consultoría.

> **Tecnología que florece resultados.**

## Estructura
- `index.html`: sitio completo (HTML + CSS + JS mínimo, sin dependencias de compilación).
- `assets/`: logotipos (fondo oscuro y claro), isotipo e íconos.
- `favicon.ico`

## Sistema de marca
| Token | Color | Uso |
|---|---|---|
| Grafito Corporativo | `#292B32` | Fondos oscuros, texto |
| Rosa Tajibo | `#E9A0B7` | Acento principal |
| Rosa Pétalo | `#F6DCE5` | Fondos suaves |
| Café Oscuro | `#665047` | Nodos del isotipo |
| Café Cálido | `#A87965` | Detalles |
| Verde Cruceño | `#159B62` | Estados positivos en UI |

Regla 60 / 30 / 10: fondos neutros, tipografía y estructura, acentos.
Tipografías: Plus Jakarta Sans (titulares), Inter (texto), JetBrains Mono (código y métricas).
Modo claro y oscuro con `[data-theme="dark"]`.

Submarcas: TAJIBOX SOFTWARE · AI · CLOUD · SYSTEMS · BUSINESS.

## Ver en local
Abre `index.html` en el navegador, o:
```bash
python -m http.server 8000
```

## Publicación
Sitio en vivo: **https://tajibox.github.io**
Se publica solo con GitHub Pages cada vez que hay un cambio en `main` (tarda 1–2 minutos).

## Cómo trabajamos en grupo
1. Clona el repo: `git clone https://github.com/Tajibox/tajibox.github.io.git`
2. Crea una rama para tu cambio: `git checkout -b mi-cambio`
3. Haz tus cambios, revisa en local (`python -m http.server 8000`) y sube la rama: `git push -u origin mi-cambio`
4. Abre un Pull Request en GitHub y avisa al grupo para que alguien lo revise.
5. Al fusionarlo en `main`, la web se actualiza sola.

Cambios pequeños (un texto, un color) se pueden hacer directo desde la web de GitHub con el botón del lápiz.
Reglas: no subir claves ni datos privados, mantener la paleta y tipografías de la marca, y probar en celular antes de fusionar.

## Licencia
© TAJIBOX. El código del sitio es público para consulta; el logotipo y la identidad de marca son propiedad de TAJIBOX y no pueden reutilizarse sin autorización.
