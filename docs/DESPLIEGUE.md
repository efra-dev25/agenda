# Despliegue y actualización

**Estado:** descripción inicial; el procedimiento debe cotejarse con la configuración vigente de GitHub Pages.

## 1. Publicación identificada

El README declara que la aplicación se publica mediante GitHub Pages en:

`https://efra-dev25.github.io/agenda/`

## 2. Archivos relevantes

- `index.html`: aplicación.
- `favicon.svg`: icono.
- `README.md`: documentación del repositorio.

## 3. Procedimiento que debe verificarse

Antes de definir un procedimiento definitivo, revisar en GitHub:

1. Settings → Pages.
2. Fuente de publicación configurada.
3. Rama y carpeta seleccionadas, o workflow de GitHub Actions.
4. Estado y resultado del último despliegue.
5. URL publicada.

## 4. Validación posterior

Después de cada publicación:

- Abrir la URL publicada.
- Confirmar que carga la versión esperada.
- Probar inicio de sesión.
- Verificar lectura y escritura con cuentas de prueba.
- Revisar consola del navegador.
- Comprobar que los recursos estáticos carguen correctamente.

## 5. Reversión

La reversión debe realizarse mediante una versión anterior conocida del repositorio. Antes de revertir, evaluar si el cambio afectó datos o estructura de Firebase: restaurar código no revierte automáticamente los datos de la base de datos.

## 6. Pendientes

- Registrar la configuración exacta de GitHub Pages.
- Identificar quién puede publicar cambios.
- Definir revisión previa y aprobación.
- Definir procedimiento de reversión probado.
