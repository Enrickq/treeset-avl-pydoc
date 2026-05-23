# Documentación técnica · TreeSet AVL

Este paquete contiene la documentación HTML de la práctica **TreeSet<E> implementado en Python**.

La documentación se ha generado con `pydoc` a partir de los `docstrings` incluidos en el código fuente y se ha completado con una página inicial (`index.html`) para facilitar la navegación.

## Contenido

- `index.html`: página principal de la documentación.
- `api/`: páginas HTML generadas con `pydoc` para los módulos de implementación y pruebas.
- `assets/style.css`: hoja de estilos de la página principal.
- `salida_tests.txt`: salida real de ejecución de la batería final de tests.
- `PROMPTS_UTILIZADOS.txt`: registro de prompts utilizados como apoyo durante el trabajo.
- `.nojekyll`: archivo para evitar problemas de publicación en GitHub Pages.

## Módulos principales documentados

- `treeset`
- `treeset_impl.treeset`
- `treeset_impl.avl_node`
- `treeset_impl.exceptions`
- `treeset_impl.traversals`
- `treeset_impl.validation`
- `test_treeset`
- módulos de `tests/`

## Pruebas

La versión documentada supera la batería completa de pruebas:

```text
Ran 65 tests
OK
```

## Publicación

Para publicarlo en GitHub Pages, sube todo el contenido de esta carpeta a un repositorio y activa GitHub Pages desde la rama principal.
