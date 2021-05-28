## Estructura variables_jugador ##

    typedef struct //Estructura que contiene todas las variables de un jugador
    {
        int numero_jugador; //Cantidad de jugadores
        int numero_vidas;
        int ancho_vida,alto_vida; //Alto, ancho imagen vida
        int ancho_municion,alto_municion;//Alto, ancho imagen municion
        int ancho_animacion, alto_animacion;//Alto, ancho imagen animacion
        int contador_bala; //Numero de balas usadas

        _Bool recargando; //Si la funcion recargar esta activa
        _Bool intersecan;//Si 2 jugadores intersecan
        _Bool bala_existe;//Si la bala esta en pantalla
        _Bool interseca_mina;
        _Bool trampa_cargada;
        _Bool interseca_trampa;


        SDL_Texture *animacion; //Texturas relacioadas con el jugador
        SDL_Texture *vidas;
        SDL_Texture *bala;
        SDL_Texture *municion;
        SDL_Texture *trampa;
        SDL_Texture *fantasma;

        SDL_Rect posicion_trampa;

        SDL_Rect posicion_bala;

        SDL_Rect recortar_vidas; //Recortar hara referencia a la parte de la imagen que se recorta
        SDL_Rect posicion_vidas;

        SDL_Rect recortar_animacion;
        SDL_Rect posicion_animacion;

        SDL_Rect recortar_municion;
        SDL_Rect posicion_municion;

        SDL_Rect recortar_fantasma;
        SDL_Rect posicion_fantasma;

        int aleatorio_fantasma[3];
        int muerto[3];
        int existe[3];
        int fas_x[3];
        int fas_y[3];
        int fas_w[3];
        int fas_h[3];
        double tiempo_muerto[3];

    }variables_jugador;
 

 Esta estructura esta conformada por once componentes de tipo entero:
>**numero_jugador** define cuantas jugadores se muestran en pantalla
 
  >**numero_vidas** define cuantas vidas van ha tener cada jugador

  >**ancho_vida y alto_vida** definen las dimensiones de la textura vida

  >**ancho_municion y alto_municion** definen las dimensiones de la textura munición (que por muy estúpido que parezca esta representado por la imagen de 
    una zanahoria) 

  >**ancho_animacion y alto_animacion** definen las dimensiones de la textura animacion (que es la imagen del jugador, es decir, en monigote verde)

  >**contador_bala** cuenta el número de bala para reflejarlo en el registro de la partida

 Además de las componentes antes mencionadas la estructura esta definida por booleanos:
 
    >**_Bool recargando** comprueba si la función que te permite recargar este o no activa

    >**_Bool intersecan** comprueba si dos jugadores intersecan

    >**_Bool bala_existe** comprueba si la bala de un jugador sigue representada o ya ha impactado

    >**_Bool interseca_mina** comprueba si te chocas con una mina

    >**_Bool trampa_cargada** comprueba si ya has generado una trampa

    >**_Bool interseca_trampa** comprueba si te has chocado contra una trampa

 A continuación están las diferentes texturas que están relacionadas con esta estructura. Si no sabes a que nos referimos con estructura mira la guia de "Funcionamiento SDL2" que te explica como funciona esta biblioteca. A las texturas le siguen los diferentes Rect que recortan la imagen que queremos para luego mostrarla.

Por ultimo se encuentran una serie de componentes que hacen referencia al fantasma (que lo hemos puesto dentro de la estructura por pura comodidad).
 