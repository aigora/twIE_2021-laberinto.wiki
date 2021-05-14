En esta página daremos unas pinceladas generales sobre el uso de SDL2 para aquellos que no hayan tenido contacto con la biblioteca previamente.

### Tipos de variables
Al igual que tenemos las variables *int*, *float*, etc... en SDL2 tenemos otros tipos de variables para indicar que estamos declarando una textura o una ventana, por ejemplo.

Para declarar estas variables se procederá de la siguiente manera:

* *SDL_*: se usará siempre que vayamos a usar alguna función o variable relacionada con la librería.
* Tipo de variable: *Texture* si declaramos una textura, *Window* si declaramos una ventana, etc...
* Identificador de la variable: *ventana_principal* por ejemplo, aunque podríamos ponerle el nombre que quisiéramos.

Aquí incluimos algunos ejemplos:

* SDL_Texture *imagen: declaración de una textura llamada *imagen*. **Se usan punteros**.
* SDL_Window *ventana: declaración de una ventana llamada *ventana*. **Se usan punteros**.
* SDL_Surface *superficie: declaración de una superficie llamada *superficie*. **Se usan punteros**.
* SDL_Event evento: declaración de un evento llamado *evento*. **No se usan punteros**.

Evidentemente el nombre que le asignemos a cada variable debería tener algún significado para mejorar la legibilidad del código.

>Nota: es posible que internamente una variable *window* no sea más que un cúmulo de variables *char* o *int*, pero para la explicación lo entenderemos como otro tipo de variable.

### Inicialización de la librería

Usaremos la función *SDL_Init(SDL_INIT_EVERYTHING)* para inicializar todas las funciones de la librería.

### Creando una ventana

Son necesarios varios pasos:

1. Declarar una ventana y una superficie.
1. Usar la función *SDL_CreateWindow()* y meter dentro los argumentos necesarios.
1. Usar la función *SDL_GetWindowSurface()* con sus respectivos argumentos para poder trabajar sobre la ventana.

Ejemplo:

    ventanaprincipal=SDL_CreateWindow("Juego laberinto",SDL_WINDOWPOS_CENTERED,SDL_WINDOWPOS_CENTERED,960,720,NULL);

Crea una ventana 

    superficieprincipal=SDL_GetWindowSurface(ventanaprincipal);



