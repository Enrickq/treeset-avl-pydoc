# Cómo publicar esta documentación en GitHub Pages

## Opción recomendada

1. Crear un repositorio nuevo en GitHub, por ejemplo:
   `treeset-avl-docs`.
2. Subir a ese repositorio todo el contenido de esta carpeta, no la carpeta como subcarpeta.
   En la raíz del repositorio deben verse directamente:
   - `index.html`
   - `api/`
   - `assets/`
   - `.nojekyll`
   - `README.md`
   - `PROMPTS_UTILIZADOS.txt`
   - `salida_tests.txt`
3. Entrar en el repositorio de GitHub.
4. Ir a **Settings** → **Pages**.
5. En **Build and deployment**, seleccionar:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Guardar.
7. GitHub generará un enlace público de tipo:
   `https://usuario.github.io/nombre-del-repositorio/`

## Cómo citarlo en la memoria

Se puede incluir una frase como esta en el anexo de documentación:

> Como complemento a la memoria, se ha generado documentación técnica en formato HTML a partir de los docstrings del código Python mediante pydoc. La documentación se ha publicado en GitHub Pages para facilitar la consulta de la estructura de módulos, clases, métodos públicos y funciones auxiliares de la implementación.

## Nota

Esta documentación no sustituye a la entrega VPL. El VPL debe contener únicamente el código, las pruebas y el fichero de prompts dentro del límite de archivos permitido. Esta carpeta se usa solo como documentación técnica complementaria.
