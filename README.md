# micurriculum

Página web personal donde muestro mis antecedentes profesionales, experiencia laboral, formación y demás información de contacto.

> **Convención del proyecto:** este `README.md` se mantiene actualizado con la descripción del proyecto y con el **historial de modificaciones** (sección al final). Cada cambio relevante se registra ahí, del más reciente al más antiguo.

## Descripción

Sitio web de currículum vitae, desarrollado como trabajo del **Ejercicio 28** de la Clase 06 del curso de IA Generativa.
El repositorio remoto es <https://github.com/Dany-gh/micurriculum> (rama `main`).

## Estado del proyecto

| Ítem | Detalle |
|---|---|
| Rama de trabajo | `main` |
| Último commit remoto | `e576745` — *Initial commit* |
| Copia local | `C:\IAGenerativa\Clase06_Ejercicio28` |
| Identidad de Git del repo | `Dany-gh` <daguirreie@gmail.com> (configuración **local**, no global) |
| Estado | 🟡 En desarrollo — landing page publicada en borrador local, pendiente de datos personales definitivos |

## Estructura del repositorio

| Ruta | Descripción |
|---|---|
| `index.html` | Landing page profesional (HTML + CSS en un solo archivo, sin dependencias): hero, sobre mí, áreas de trabajo y contacto. |
| `README.md` | Este archivo: descripción, estado e historial de modificaciones. |
| `HISTORIAL.md` | Bitácora de trabajo local (no se publica en GitHub). |

## Cómo verlo localmente

```bash
# Clonar (Git está en C:\Program Files\Git\cmd\git.exe, fuera del PATH)
"C:\Program Files\Git\cmd\git.exe" clone https://github.com/Dany-gh/micurriculum.git
```

Después, abrir `index.html` con doble clic, o servirlo para probarlo como en producción:

```bash
python -m http.server 8765 --directory .
```

Está pensado para publicarse con **GitHub Pages** (rama `main`, carpeta raíz): la página principal es `index.html`, así que no requiere configuración extra.

## Historial de modificaciones

| Fecha | Cambio | Detalle |
|---|---|---|
| 2026-12-01 | Landing page | Se agregó `index.html`: página de presentación como Ingeniero Electrónico (hero, sobre mí, 6 áreas de trabajo, contacto). HTML + CSS en un archivo, responsive, sin dependencias. |
| 2026-12-01 | README ampliado | Se agregó descripción, estado del proyecto, estructura, instrucciones de uso local y este historial. |
| 2026-12-01 | Repositorio clonado | Clon inicial de `Dany-gh/micurriculum` en `C:\IAGenerativa\Clase06_Ejercicio28` (commit `e576745`, rama `main`) y configuración de la identidad `Dany-gh` / `daguirreie@gmail.com`. |

<!-- Para nuevos cambios: agregar una fila arriba de la tabla con el formato
| AAAA-MM-DD | Título breve | Qué se cambió y por qué | -->
