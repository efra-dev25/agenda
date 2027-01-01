# Instalación y entorno de desarrollo

**Estado:** instrucciones locales pendientes de validación práctica.

## 1. Requisitos conocidos

La aplicación está implementada como una página web cuyo archivo principal es `index.html`. El código consultado incluye bibliotecas JavaScript y referencias a Firebase.

No se ha verificado un proceso de compilación, gestor de paquetes ni archivo de dependencias. Por ello, no se debe asumir que el proyecto requiere Node.js, npm o un paso de build.

## 2. Obtención del código

1. Abrir el repositorio `efra-dev25/agenda` en GitHub.
2. Descargar el repositorio o clonarlo con Git.
3. Mantener juntos los archivos de la raíz, en particular `index.html` y `favicon.svg`.

## 3. Ejecución local

La forma de ejecución local debe probarse antes de publicar instrucciones definitivas. Debe determinarse si basta abrir `index.html` en el navegador o si la aplicación requiere un servidor HTTP local por sus recursos y restricciones de navegador.

## 4. Configuración

No modificar ni compartir valores de configuración de Firebase sin comprender su función. No introducir credenciales privadas en el repositorio.

## 5. Validación

Antes de considerar válida una instalación local, comprobar:

- Carga correcta de la interfaz.
- Carga de recursos y bibliotecas.
- Inicio y cierre de sesión.
- Acceso autorizado a datos de prueba.
- Comportamiento ante pérdida de conexión.
- Ausencia de errores relevantes en la consola del navegador.

## 6. Pendientes

- Validar el procedimiento exacto en Windows y macOS.
- Determinar navegador y versiones compatibles.
- Identificar dependencias externas y sus versiones.
- Documentar configuración de prueba separada de producción.
