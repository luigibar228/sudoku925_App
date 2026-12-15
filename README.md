# Sudoku App

Aplicación de Sudoku para Windows 11.

Sudoku App permite trabajar con tableros de diferentes dimensiones e incorpora herramientas para resolver sudokus y aprender técnicas de resolución.

## Descargar

Descargá el ejecutable desde este repositorio:

**SudokuApp_V4b.exe**

No necesitás instalar Python ni wxPython.

Descargá el archivo, guardalo en tu computadora y ejecutalo.

Windows puede mostrar una advertencia de seguridad al ejecutar aplicaciones descargadas de Internet que no cuentan con firma digital reconocida. Descargá siempre el programa desde este repositorio oficial.

## Características

- Sudoku clásico de 9×9.
- Soporte para tableros de 24×24.
- RADAR: búsqueda de oportunidades para técnicas de resolución seleccionadas.
- HINTS: tutor interactivo que ayuda a descubrir y aplicar técnicas.
- Explicaciones basadas en causa, consecuencia y deducción.
- Interfaz en español e inglés.

## Tableros de ejemplo

En la carpeta `Tableros_Ejemplo` se incluyen archivos de texto que permiten conocer el formato de los tableros admitidos.

Se proporcionan ejemplos de:

- Sudoku 9×9: Al Escargot.
- Sudoku 9×9: Pesadilla.
- Sudoku 9x9: intermedio.
- Sudoku 24×24.

Estos archivos pueden descargarse y utilizarse como referencia para preparar tableros propios.

## Formato de los archivos de Sudoku

Los tableros se representan mediante archivos de texto plano con extensión `.txt`.

### Sudoku 9×9

- Debe contener 9 filas.
- Cada fila representa 9 casillas.
- Cada línea corresponde a una fila del tablero.
- El carácter `*` representa una casilla vacía.
- Los caracteres restantes representan los valores iniciales (givens).

Ejemplo:

    1****7*9*
    *3**2***8
    **96**5**
    **53**9**
    *1**8***2
    6****4***
    3******1*
    *4******7
    **7***3**

### Sudoku 24×24

Para conocer la representación de los símbolos, la distribución y los separadores utilizados, se recomienda tomar como referencia el archivo `Ejemplo_24x24.txt`.

No se deben eliminar ni modificar los símbolos o separadores del ejemplo.

## Idiomas

La aplicación incluye español e inglés.

## Advertencia de seguridad de windows

Advertencia de seguridad de Windows

Sudoku App es una aplicación independiente de distribución gratuita. Como se trata de un programa nuevo que todavía no cuenta con firma digital de editor, Windows 10/11 puede mostrar una advertencia de Microsoft Defender SmartScreen al intentar ejecutarlo.

El mensaje «Windows protegió su PC» indica que Windows no reconoce todavía la reputación del ejecutable. No significa por sí mismo que el archivo contenga un virus.

Si descargaste Sudoku App desde este repositorio oficial de GitHub y verificaste que se trata del archivo publicado por su desarrollador, podés seleccionar:

Más información.

Ejecutar de todas formas, si Windows ofrece esa opción.

No desactives Microsoft Defender ni otras protecciones de seguridad de Windows.

## Verificación de integridad y seguridad

se puede verificar la integridad con el siguiente comando en un terminal de windows

certutil -hashfile Sudoku925_App_V4b.exe SHA256

comprobar que el código coincide con el del archivo SHA256SUMS_v4b.txt

## About

Sudoku 925 — Versión [4b]
Acerca de: Aplicación de Sudoku para tableros hasta 25x25. Desarrollado por Gustavo Gelardi. © 2026.

## Ayuda y Soporte:
• Descargas y actualizaciones: Disponibles en nuestro repositorio oficial en GitHub (https://github.com/luigibar228/sudoku925_App).
• Reportar errores o sugerencias: Puedes abrir un Issue en GitHub o escribirnos directamente a soporte.sudoku925@gmail.com. (Por favor, indica el sistema operativo y la versión de la app que estás usando).

## Colaboración voluntaria

Sudoku App es de descarga y uso gratuitos.

Si el programa te resulta útil y querés colaborar voluntariamente con su desarrollo, podés hacerlo mediante:

**[Realizar una contribución voluntaria](REEMPLAZAR_POR_ENLACE_)** (próximamente se publicará el enlace)

Importes sugeridos: US$1, US$5, US$10 o US$50.

La contribución es completamente voluntaria y no es necesaria para descargar ni utilizar el programa.

El programa está en fase de desarrollo y se agradecen comentarios y críticas constructivas! ¡Muchas gracias por tu interés y apoyo!