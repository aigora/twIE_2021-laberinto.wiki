En esta página daremos unas pinceladas generales sobre el uso de SDL2 para aquellos que no hayan tenido contacto con la biblioteca previamente.

Se puede obtener información más detallada en:

https://wiki.libsdl.org/CategoryAPI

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

>Nota: es posible que internamente las variables *SDL_* no sea más que un cúmulo de variables *char* o *int*, pero para la explicación lo entenderemos como otro tipo de variable.

### Inicialización de la librería

Usaremos la función *SDL_Init(SDL_INIT_EVERYTHING)* para inicializar todas las funciones de la librería.

### Creando una ventana

Son necesarios varios pasos:

1. Declarar una ventana y una superficie.
1. Usar la función *SDL_CreateWindow()* y meter dentro los argumentos necesarios.
1. Usar la función *SDL_GetWindowSurface()* con sus respectivos argumentos para poder trabajar sobre la ventana.

Ejemplo:

    ventanaprincipal=SDL_CreateWindow("Juego laberinto",SDL_WINDOWPOS_CENTERED,SDL_WINDOWPOS_CENTERED,960,720,NULL);

Crea una ventana llamada *Juego laberinto* centrada en el centro para las coordenadas x e y, de tamaño 960x720.

    superficieprincipal=SDL_GetWindowSurface(ventanaprincipal);

Asocia una superficie *superficieprincipal* a la ventana que hemos creado previamente.

>Nota: cuando unna función exija una *flag* pondremos *NULL*.

### Eventos

Se trata de cualquier interacción que el usuario tenga con el ordenador. Estos pueden ir desde pulsar una tecla hasta mover el ratón.

Internamente es una estructura que contiene todas las posibles interacciones con el ordenador.

* Declaración: *SDL_Event nombre_del_evento*

* Procesamiento de eventos con *SDL_PollEvent*:

Esta función procesa todos los eventos que se hayan producido previamente. Si no hay eventos restantes devuelve *NULL*.

Ejemplo:

     while(SDL_PollEvent(&evento)!=0)
        {                               
            if(evento.type==SDL_QUIT)
            {
                ejecutando=0;
            }
    if (evento.type==SDL_KEYDOWN)//Evento del tipo pulsar tecla
            {
                if (evento.key.keysym.sym==SDLK_SPACE)//Si la tecla pulsada es un espacio llama a la funcion disparar para el jugador 0
                {
                    if (jugador[0].recargando==0 && jugador[0].bala_existe==0)
                    disparar(jugador,0,jugador,1,escenario,&distx1,&disty1);
                }

Se puede ver la sintaxis para usar *SDL_PollEvent*. Es necesario incluir el "&" antes del evento.

* Tipos de evento: como hemos dicho antes puede haber varios tipos de evento. Nos limitaremos e explicar algunos de ellos:
    
    * *SDL_QUIT*: se encuentra en la componente *.type* de la estructura de los eventos. Significa clickar la cruz en la esquina superior derecha.

    * *SDLK_*: accede al teclado. Es necesario especificar una tecla después del guón bajo. Se encuentra en la componente *.key.keysym.sym*.

    * *SDL_KEYDOWN*: indica que se ha pulsado una tecla. Se encuentra en la componente *.type*.


### Render y procesamiento de imágenes

Previamente hemos creado una ventana y le hemos asignado una superficie. Para entender el concepto de "render" vamos a hacer una analogía con un cuadro.

La ventana sería el marco del cuadro y la superficie sería el espacio limitado por este. Ahora es necesario un lienzo sobre el que pintar. Esta sería la función de nuestro render.

* Declaración: *SDL_Render* **nombre_del_render* 

* Una vez declarado (**como puntero**) necesita ser creado. Para ello usamos *SDL_CreateRenderer()*. 

Ejemplo:

    escenario=SDL_CreateRenderer(ventanaprincipal,-1,SDL_RENDERER_ACCELERATED|SDL_RENDERER_PRESENTVSYNC);

*escenario* es el nombre de nuestro render y se va a situar sobre *ventanaprincipal*. 

La función requiere que el segundo argumento sea un "-1".

Aunque hemos dicho que en principio las *flags* las íbamos a poner *NULL*, en este caso escribiremos *SDL_RENDERER_ACCELERATED|SDL_RENDERER_PRESENTVSYNC* para que no haya problemas de sincronización con la salida por pantalla.

* Procesamiento de imágenes: para imprimir imágenes por pantalla pueden ser procesadas como superficies o como texturas. En nuestro caso vamos a querer que se procesen como texturas. Para ello usaremos la siguiente secuencia:

    SDL_Surface *superficie= IMG_Load("Imagen.png");
    SDL_Texture *imagen= SDL_CreateTextureFromSurface(render,superficie);
    SDL_FreeSurface(superficie);

1. Declaramos una superficie y la apuntamos a una imagen de nuestro proyecto (Imagen.png).

1. Declaramos una textura y usamos la función *SDL_CreateTextureFromSurface()* para crear la textura a partir de la superficie que hemos escogido antes (Imagen.png). La función requiere como argumentos un render y una superficie.

1. Liberamos la superficie con *SDL_FreeSurface()*.

* Salida por pantalla: para poder ver sacar una textura por pantalla es necesario usar la siguiente secuencia:

1. *SDL_RenderClear()*: limpia lo que pudiese haber previamente sobre el render.

1. *SDL_RenderCopy()*: copia una textura sobre un render con unas dimensiones y en una posición determinadas.

1. *SDL_RenderPresent()*: presenta el lo que haya sobre el render por pantalla.

### SDL_Rect

Se trata de una estructura que almacena 4 variables:

* Componente x

* Componente y

* Componente w (ancho)

* Componente h (alto)

Posiblemente sea la función más importante en nuestro programa. Mediante la variación de sus componentes podemos generar efectos de movimiento y cambiar el tamaño de las texturas.

La vamos a usar combinada con *SDL_RenderCopy()*, antes mencionada.

*SDL_RenderCopy()* admite 4 argumentos: 

     SDL_RenderCopy (render, textura, &Rect_recortar, &Rect_posicion)

Los *SDL_Rect*'s irán precedidos por un "&" en esta función. En la función anterior:

* Rect_recortar: se usa para recortar una textura. Imaginemos que nuestra textura tiene un ancho y un alto determinados pero solo queremos imprimir por pantalla una parte. Para eso sirve esta componente, sus valores significan:

    * Componente x: coordenada x donde queremos que comience a recortar la textura.

    * Componente y: coordenada y donde queremos que comience a recortar la textura.

    * Componente w (ancho): ancho que queremos que recorte de la textura.

    * Componente h (alto): alto que queremos que recorte de la textura.

* Rect_posicion: se usa para imprimir la textura en una posición y con un tamaño determinados. Sus valores significan:

    * Componente x: coordenada x de la pantalla donde queremos que imprima la textura.

    * Componente y: coordenada y de la pantalla donde queremos que imprima la textura.

    * Componente w (ancho): ancho de la textura.

    * Componente h (alto): alto de la textura.

>Nota: si dejamos la las componentes *Rect_posicion* y *Rect_recortar* en *NULL* imprimirá toda la textura sobre toda la pantalla.

### Movimiento por pantalla

Al interactuar con el ordenador y usar eventos dentro de un bucle while puede que no funcione como queremos.

**Spoiler**: no se soluciona usando un bucle for.

Usaremos el comando *SDL_Scancode*, que detecta si una tecla está presionada. Para que esto funcione se procederá de la siguiente forma:

    const Uint8 *estado=SDL_GetKeyboardState(NULL);

    if(captura[SDL_Scancode_D])...

Se define una variable *const Uint8* **nombre* (**puntero**)  y se apunta a *SDL_GetKeyboardState(NULL)* que detectará lo que ocurra en el teclado.

Si la variable *estado (*const Uint8* en el ejemplo) es *SDL_Scancode_D* (esto debe ir entre corchetes), entonces se ejecuta el if. En el ejemplo sucederá algo al presionar la letra "D".

>Nota: como hemos dicho antes se pueden usar eventos para generar movimiento, pero no es aconsejable.

### Finalización del programa

Una vez ha terminado el programa es necesario destruir todo lo que se haya creado y dejar los punteros en *NULL*.

Para apuntar un puntero a *NULL* simplemente: 

puntero=NULL;

Donde *puntero* es el nombre del puntero.

Para destruir los elementos usaremos *SDL_Destroy*. Hay diferentes casos:

* Ventanas: *SDL_DestroyWindow(nombre_ventana)*

* Superficies: *SDL_DestroySurface(nombre_superficie)*

* Render: *SDL_DestroyRender(nombre_render)*

Finalmente, para salir del programa se usará el comando *SDL_Quit()* sin incluir nada entre los paréntesis.

 



