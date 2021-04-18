# Librería SDL2 y extensiones
## Descargar librería SDL2

**1.-**Dirigirse al siguiente enlace:
https://www.libsdl.org/download-2.0.php

**2.-**En la sección "Development libraries" seleccionar la opción:
SDL2-devel-2.0.14-mingw.tar.gz

**3.-**Descomprimir archivo en una carpeta localizable (recomendable usar WinRAR o similares en este paso).

## Descargar extensión para usar diferentes formatos de imágenes

**1.-**Dirigirse al siguiente enlace:
https://www.libsdl.org/projects/SDL_image/

**2.-**En la sección "Development libraries" seleccionar la opción:
SDL2_image-devel-2.0.5-mingw.tar.gz 

**3.-**Descomprimir archivo en una carpeta localizable (recomendable usar WinRAR o similares en este paso).

# Configuración del proyecto en CodeBlocks

**1.-**Crear un nuevo proyecto en CodeBlocks y guardarlo en una carpeta localizable.

**2.-**En la barra de tareas seleccionar:
Proyect   ->   Build options... 

En la sección "Linker settings" incluir el siguiente texto: 
-lmingw32 -lSDL2main -lSDL2 -lSDL2_image

En la sección "Search directories" se realizarán varias modificaciones:

   a) En el apartado "Compiler" incluir ("Add") las 2 carpetas "include" pertenecientes a los archivos descargados anteriormente. Tras 
      seleccionarlos CodeBlocks nos preguntará "Keep as a relative path?" y le diremos que no.

   b) En el apartado "Linker" incluir ("Add") las 2 carpetas "lib" pertenecientes a los archivos descargados anteriormente. Tras seleccionarlos 
      CodeBlocks nos preguntará "Keep as a relative path?" y le diremos que no.

Nota: dentro de los archivos previamente descargados tenemos 2 carpetas: "x86_64-w64-mingw32" para ordenadores de 64 bits y "i686-w64-mingw32" para ordenadores de 32 bits.

**3.-**Cerrar el proyecto. En los archivos que hemos descargado antes abrir la carpeta "bin", copiar los archivos de tipo .dll y pegarlos en la carpeta del proyecto. Son 7 en total.

Nota: dentro de los archivos previamente descargados tenemos 2 carpetas: "x86_64-w64-mingw32" para ordenadores de 64 bits y "i686-w64-mingw32" para ordenadores de 32 bits.

**4.-**Es posible que el proyecto todavía no funcione debido a que no detecta la extensión para usar diferentes formatos de imágenes. Si esto es así es necesario seguir una serie de pasos:

   a) Dirigirse a la carpeta "include" del archivo extensión para usar diferentes formatos de imágenes.
  
   b) Una vez dentro, seleccionar el archivo "SDL_image" y abrirlo con el bloc de notas.
   
   c) En las directivas #include sustituir las comillas dobles por <> y añadir "SDL2/" delante de todas las cabeceras. Hay 4 directivas #include:
      #include <SDL2/SDL.h>
      #include <SDL2/SDL_version.h>
      #include <SDL2/begin_code.h>
      #include <SDL2/close_code.h>

5.-El proyecto está configurado y listo para empezar!
 





