El juego consiste básicamente en un bucle while infinito que finalizará cuando el usuario presione la cruz situada en la esquina derecha superior de la ventana. De esta forma coge funciones de la biblioteca principal y las va implementando en cada repetición.

A continuación se presenta el bucle para el modo multijugador. Se irá analizando paso por paso:

     while(ejecutando)
      {

        while(SDL_PollEvent(&evento)!=0)
        {                               
            if(evento.type==SDL_QUIT)
            {
                ejecutando=0;
            }
            if (evento.type==SDL_KEYDOWN)
            {
                if (evento.key.keysym.sym==SDLK_SPACE)
                {
                    if (jugador[0].recargando==0 && jugador[0].bala_existe==0)
                    disparar(jugador,0,jugador,1,escenario,&distx1,&disty1);
                }
                if(evento.key.keysym.sym==SDLK_f)
                {
                    if (jugador[1].recargando==0 && jugador[1].bala_existe==0)
                    disparar(jugador,1,jugador,0,escenario,&distx2,&disty2);

                }
            }
        }

        recargar_y_movimiento(jugador,0,&tiempo_estructura,distx1,disty1);
        recargar_y_movimiento(jugador,1,&tiempo_recarga_estructura,distx2,disty2);

        movimiento_jugador(jugador,0,&tiempo_jugador);
        movimiento_jugador(jugador,1,&tiempo_jugador2);

        limites_mapa(jugador,0);
        limites_mapa(jugador,1);

        interseccion(jugador,0,jugador,1);
        interseccion(jugador,1,jugador,0);

        if(jugador[1].intersecan)
        {
            vidas_restantes(jugador,1);
        }

        if(jugador[0].intersecan)
        {
            vidas_restantes(jugador,0);
        }

        SDL_RenderClear(escenario);
        copiar_atributos(jugador,0,escenario); 
        copiar_atributos(jugador,1,escenario);
        SDL_RenderPresent(escenario);

    }


La condición para que el bucle siga repitiéndose es que *ejecutando* sea 1. Este valor solo puede cambiar si se clicka en la cruz antes mencionada. Esto se implementa mediante otro bucle while secundario:

        while(SDL_PollEvent(&evento)!=0)
        {                               
            if(evento.type==SDL_QUIT)
            {
                ejecutando=0;
            }

Para poder usar este bucle es necesario definir un evento previamente.

Un evento es cualquier interacción que el usuario tenga con el ordenador (pulsar una tecla, mover el ratón, etc...).

El bucle se rige por *SDL_PollEvent*. Esta función procesa los eventos que han sucedido tras la última repetición del bucle principal. Mientras halla eventos a la cola el valor de esta función será distinto de 0. El bucle secundario finaliza cuando no queden eventos por procesar.

A continuación se presenta un if. *Evento* es el nombre que le hemos dado al evento (se define por SDL_Event).

Si el evento es del tipo *SDL_QUIT* entonces *ejecutando* cambia su valor a 0 y finaliza el programa.

* Nota: *SDL_QUIT* es el evento pulsar la cruz de la esquina superior derecha.

Dentro de este bucle secundario hemos definido más funciones asociadas a eventos. Es decir, si una cierta interacción con el ordenador ocurre (p.ej. pulsar la tecla *k*) el programa va a ejecutar una función:

     if (evento.type==SDL_KEYDOWN)
            {
                if (evento.key.keysym.sym==SDLK_SPACE)
                {
                    if (jugador[0].recargando==0 && jugador[0].bala_existe==0)
                    disparar(jugador,0,jugador,1,escenario,&distx1,&disty1);
                }
                if(evento.key.keysym.sym==SDLK_f)
                {
                    if (jugador[1].recargando==0 && jugador[1].bala_existe==0)
                    disparar(jugador,1,jugador,0,escenario,&distx2,&disty2);

                }
            }

Se ha definido un evento del tipo *SDL_KEYDOWN*, es decir, pulsar una tecla.

Para acceder al sistema de asignación de teclas de SDL2 es necesario introducir la secuencia *evento.key.keysym.sym* donde *evento* es el nombre que se la ha dado al evento.

Si ese evento es del tipo *SDLK_SPACE* (pulsar el espacio) ejecuta la función disparar para el jugador 0 si y solo si no está recargando y no existe ninguna otra bala asociada al jugador. En el caso de pulsar la tecla *f* es el jugador 1 quien dispara.

Si no quedan eventos acaba el bucle secundario y se pasa a las siguientes líneas del bucle principal:


        recargar_y_movimiento(jugador,0,&tiempo_estructura,distx1,disty1);
        recargar_y_movimiento(jugador,1,&tiempo_recarga_estructura,distx2,disty2);

        movimiento_jugador(jugador,0,&tiempo_jugador);
        movimiento_jugador(jugador,1,&tiempo_jugador2);

        limites_mapa(jugador,0);
        limites_mapa(jugador,1);

        interseccion(jugador,0,jugador,1);
        interseccion(jugador,1,jugador,0);


Todas ellas son funciones de la biblioteca principal:

1. *recargar_y_movimiento* sirve para el movimiento de la bala y su recarga.
1. *movimiento_jugador* mueve el jugador por la pantalla.
1. *limites_mapa* comprueba que los jugadores no sobrepasen las barreras definidas.
1. *interseccion* comprueba si 2 objetos intersecan.

* Nota: las funciones se ejecutan tantas veces como jugadores haya. Las comprobaciones (p.ej. si existe la bala o no) se realizan internamente.

A continuación:

    if(jugador[1].intersecan)
        {
            vidas_restantes(jugador,1);
        }

        if(jugador[0].intersecan)
        {
            vidas_restantes(jugador,0);
        }

Tras haber pasado por la función intersección se comprueba si esta ha modificado el valor *_Bool intersecan* de cada jugador.

En caso afirmativo se ejecutará la función *vidas_restantes* que revisa las vidas que le quedan a cada jugador después de intersecar. Cambia el color de la textura del jugador en cuestión y recorta la textura de las vidas en función del número que reciba.


Y bien, todas las funciones se han ejecutado, ya sepuede pasar a la próxima repetición del bucle... NO!!!!

Lo único que se ha hecho es modificar valores de ciertos números, falta presentarlos en pantalla. Para ello se usará la siguiente secuencia:


        SDL_RenderClear(escenario);
        copiar_atributos(jugador,0,escenario); 
        copiar_atributos(jugador,1,escenario);
        SDL_RenderPresent(escenario);

Se compone de 3 pasos:

1. *SDL_RenderClear* limpia lo que pudiera quedar en el render de la anterior repetición.
2. *copiar_atributos* es una función que implementa *SDL_RenderCopy* para todos los elementos asociados a un jugador. Su existencia se debe únicamente a razones de legibilidad del código, es completamente prescindible.
3. *SDL_RenderPresent* presenta sobre el render los nuevos cambios que ha habido en los valores de las variables tras la ejecución del bucle.


Aquí termina el bucle principal. Esta secuencia se ejecuta infinitamente, modificando en cada repetición los valores de las variables y presentándolos por pantalla, hasta que el usuario salga del programa.

