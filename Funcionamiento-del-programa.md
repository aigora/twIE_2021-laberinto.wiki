# Biblioteca Funciones_principales.h

Se incluyen todas las funciones relativas al jugador y la estructura *variables_jugador*.

## Variables_jugador

Contiene todas las características relativas al jugador.

    typedef struct
    {
        int numero_jugador; //Cantidad de jugadores
        int numero_vidas;`
        int ancho_vida,alto_vida; //Alto, ancho imagen vida
        int ancho_municion,alto_municion;//Alto, ancho imagen municion
        int ancho_animacion, alto_animacion;//Alto, ancho imagen animacion
        int contador_bala; //Numero de balas usadas

        _Bool recargando; //Si la funcion recargar esta activa
        _Bool intersecan;//Si 2 jugadores intersecan
        _Bool bala_existe;//Si la bala esta en pantalla


        SDL_Texture *animacion; //Texturas relacioadas con el jugador
        SDL_Texture *vidas;
        SDL_Texture *bala;
        SDL_Texture *municion;

        SDL_Rect posicion_bala;

        SDL_Rect recortar_vidas; //Recortar hara referencia a la parte de la imagen que se recorta
        SDL_Rect posicion_vidas;

        SDL_Rect recortar_animacion;
        SDL_Rect posicion_animacion;

        SDL_Rect recortar_municion;
        SDL_Rect posicion_municion;

    }variables_jugador;

Donde:
*  SDL_Texture: son las texturas que se imprimen sobre la ventana (vidas, balas, munición, imagen del jugador).
*  SDL_Rect: son de 2 tipos:
    * Recortar: recorta la imagen de la textura en cuestión.
    * Posición: asocia un tamaño y una posición a la imagen.
*   Las variables *int* se ocuparán de medir tamaños de las texturas, contar las vidas restantes, balas usadas y el número del  jugador.
*  Las variables *_Bool* regularán la existencia de las balas, las intersecciones entre objetos y la recarga.

En el programa se liberará con *malloc* el espacio adecuado al número de jugadores que que haya. Un vector de dimensión igual al número de jugadores contendrá en cada componente una estructura *variables_jugador* que almacenará los datos inherentes a cada jugador.

## Funciones de la biblioteca


    SDL_Texture *cargar_texturas (char ruta[50],SDL_Renderer *render);

Se encarga de crear las texturas. Requiere un *render* y la ruta donde se encuentra la imagen, p.ej. **''Municion.png''**.

Las imágenes deben estar en la carpeta del proyecto.
    
    void generar_jugador(variables_jugador jugador[], int numero_jugador, SDL_Renderer *escenario);

Se le indicará el jugador con su respectivo número y un render. 

Generará las imágenes correspondientes a cada jugador y asignará valores iniciales a las diferentes variables que contiene la estructura.

    void copiar_atributos(variables_jugador jugador[], int numero_jugador, SDL_Renderer *escenario); 

Se le indicará el jugador con su respectivo número y un render. 

Imprime en pantalla todos los elementos relativos al jugador correspondiente.

    void destruir_atributos(variables_jugador jugador[], int numero_jugador); 

Se le indicará el jugador con su respectivo número.

Al finalizar el código es necesario destruir las texturas generadas. Es necesario emplearla con cada jugador.

    void movimiento_jugador(variables_jugador jugador[], int numero_jugador, int *tiempo);

Se le indicará el jugador con su respectivo número y un puntero *tiempo*.

Regula el desplazamiento de cada jugador por pantalla, así como el efecto de movimiento.

    void limites_mapa(variables_jugador jugador[],int numero_jugador);

Se le indicará el jugador con su respectivo número.

Se encarga de establecer unos límites que los jugadores no podrán sobrepasar.

    void disparar (variables_jugador jugador[], int numero_jugador, variables_jugador victima[], int numero_victima, SDL_Renderer *escenario, int 
    *distx, int *disty);

Se le indicará un jugador víctima y otro shooter con sus respectivos números, un render y 2 punteros *distx* y *disty*.

Genera la bala y le asocia posiciones iniciales. Calcula un vector con dirección a la víctima que será el movimiento que describirá la bala.

    void recargar_y_movimiento(variables_jugador jugador[], int numero_jugador, int *tiempo_recarga, int distx, int disty);

Se le indicará el jugador con su respectivo número, un puntero *tiempo_recarga* y los valores *distx* y *disty*.

Genera el movimiento de la bala en la dirección marcada por los valores *distx* y *disty* y regula su existencia. Además regula el tiempo que tardará en recargar el jugador en cuestión hasta poder disparar de nuevo.

    void interseccion(variables_jugador jugador[], int numero_jugador,variables_jugador victima[], int numero_victima);

Se le indicará una víctima y un shooter con sus respectivos números.

Regula si la bala del shooter interseca con la víctima. En caso afirmativo modifica la variables *_Bool interseccion* de la estructura del jugador correspondiente.

    int vidas_restantes(variables_jugador victima[], int numero_victima);

Se le indicará el jugador con su respectivo número. 

Si *_Bool interseccion* es verdadero se le restará una vida al jugador en cuestión.

    void fichero (variables_jugador jugador[], int numero_jugador); 

Se le indicará el jugador con su respectivo número. 

Guarda en un fichero los datos relativos al jugador en cuestión.

    void cargar_partida(variables_jugador jugador[], int numero_jugador, _Bool cargar,  SDL_Renderer *escenario);

Se le indicará el jugador con su respectivo número, una variable *cargar* y un render.

En el caso de que *cargar* se 1 asigna los valores contenidos en el fichero previamente generado al jugador en cuestión. Estos serán sus valores iniciales y de esta forma se cargará la partida.


    void datos_partida(_Bool estadisticas);

Se le indicará una variable *estadísticas*.

Si *estadísticas* es 1 mostrará en la consola los datos de la partida, leídos del fichero previamente generado.


    void multijugador(_Bool cargar);

Se le indicará una variables *cargar*.

Regula el modo jugador y es la función principal para este modo. Une las funciones antes definidas y las pone en marcha.

Si el valor *cargar* es 1 retomará la partida anterior. Si no asigna valores iniciales predeterminados a cada jugador.

    void you_win (SDL_Rect *posicion_texto, int numero_vidas, SDL_Renderer *escenario, SDL_Texture *texto); 

Se le indicará una posición para el texto, el número de vidas de cada jugador, un render y una textura *texto*.

Una vez terminado el juego salta un mensaje indicando el ganador en el caso del modo multijugador.



