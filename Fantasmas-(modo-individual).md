## Cargar las texturas

Como se ha visto en otras páginas de la wiki lo primero será cargar las texturas. Para ello usaremos la siguiente función:

    void datos_fantasma(variables_jugador jugador[], int numero_jugador, SDL_Renderer *escenario)

Los argumentos son el vector de estructuras del jugador, la componente del vector en la que se encuentra y el render. A continuación el código de la función:

    int ancho_fantasma;
    int alto_fantasma;
    jugador[numero_jugador].fantasma=cargar_texturas("Fantasma.png",escenario);
    SDL_QueryTexture(jugador[numero_jugador].fantasma,NULL,NULL,&ancho_fantasma,&alto_fantasma);
    jugador[numero_jugador].recortar_fantasma.x=jugador[numero_jugador].recortar_fantasma.y=0;
    jugador[numero_jugador].recortar_fantasma.w=ancho_fantasma;
    jugador[numero_jugador].recortar_fantasma.h=alto_fantasma;
    jugador[numero_jugador].posicion_fantasma.w=jugador[numero_jugador].posicion_fantasma.h=30;
    jugador[numero_jugador].muerto[0]=jugador[numero_jugador].muerto[1]=jugador[numero_jugador].muerto[2]=0;
    jugador[numero_jugador].existe[0]=jugador[numero_jugador].existe[1]=jugador[numero_jugador].existe[2]=0;
    jugador[numero_jugador].tiempo_muerto[0]=jugador[numero_jugador].tiempo_muerto[1]=jugador[numero_jugador].tiempo_muerto[2]=0;

Lo primero es cargar la textura con la función *cargar_texturas*. La función *SDL_QueryTexture* asignará el alto y ancho a las variables *ancho_fantasma* y *alto_fantasma*.

Asignamos valores iniciales para que recorte la textura e indicamos la dimensión que tendrá en el mapa. Asignamos valores iniciales a las demás componentes.

>Nota: las variables del fantasma se localizan en el vector de estructuras *variables_jugador*.

## Movimiento del fantasma 

Una vez cargada la textura tenemos que hacer el fantasma se mueva por el mapa persiguiendo al jugador.
Para ello emplearemos la función:

    void hacer_fantasma(variables_jugador jugador[],int numero_jugador,variables_jugador fantasma[],int numero_fantasma,SDL_Renderer 
    *escenario,double tiempo)

Los argumentos son el vector de estructuras *variables_jugador*, la componente en la que se encuentra, el render y el tiempo de la partida.
Inicializamos las variables y para acortar el código y mejorar la legibilidad primero se asignarán valores a algunas variables de la siguiente forma:

    int i;
    int jug_x=jugador[numero_jugador].posicion_animacion.x;
    int jug_w=jugador[numero_jugador].posicion_animacion.x+jugador[numero_jugador].posicion_animacion.w;
    int jug_y=jugador[numero_jugador].posicion_animacion.y;
    int jug_h=jugador[numero_jugador].posicion_animacion.y+jugador[numero_jugador].posicion_animacion.h;
    int bal_x=jugador[numero_jugador].posicion_bala.x;
    int bal_w=jugador[numero_jugador].posicion_bala.x+jugador[numero_jugador].posicion_bala.w;
    int bal_y=jugador[numero_jugador].posicion_bala.y;
    int bal_h=jugador[numero_jugador].posicion_bala.y+jugador[numero_jugador].posicion_bala.h;
    float x,y,cos,sin,distancia;
    double desarrollo;
    int dis_x, dis_y;

Como habrá 3 fantasmas usaremos un bucle for:

    for(i=0;i<3;i++)

A continuación, daremos posiciones iniciales al fantasma:

      if (fantasma[numero_fantasma].existe[i]==0&&fantasma[numero_fantasma].muerto[i]==0)
        {
           if(i==0)
            fantasma[numero_fantasma].aleatorio_fantasma[i]=rand()%10;
            if(i==1)
            {
            fantasma[numero_fantasma].aleatorio_fantasma[i]=rand()%10;
            if(fantasma[numero_fantasma].aleatorio_fantasma[i]==fantasma[numero_fantasma].aleatorio_fantasma[i-1])
            i=0;
            }
            if(i==2)
            {
            fantasma[numero_fantasma].aleatorio_fantasma[i]=rand()%10;
            if(fantasma[numero_fantasma].aleatorio_fantasma[i]==fantasma[numero_fantasma].aleatorio_fantasma[i-2]
            ||fantasma[numero_fantasma].aleatorio_fantasma[i]==fantasma[numero_fantasma].aleatorio_fantasma[i-1])
            i=1;
            }
            fantasma[numero_fantasma].existe[i]=1;

El if solo se ejecuta si el fantasma no existe y está muerto se le asignará una nueva posición. Para que no salgan 2 fantasmas en la misma posición se reseteará el bucle en el caso de que las posiciones inciales sean las mismas. 

Una vez terminado el if, el fantasma existe.

A continuación definimos las posiciones iniciales a través de un switch-case que funciona según el número aleatorio antes generado:

    switch(fantasma[numero_fantasma].aleatorio_fantasma[i])
        {
            case 0:
            fantasma[numero_fantasma].fas_x[i]=300;
            fantasma[numero_fantasma].fas_y[i]=127;
            break;
            case 1:
            fantasma[numero_fantasma].fas_x[i]=400;
            fantasma[numero_fantasma].fas_y[i]=128;
            break;
            case 2:
            fantasma[numero_fantasma].fas_x[i]=500;
            fantasma[numero_fantasma].fas_y[i]=129;
            break;
            case 3:
            fantasma[numero_fantasma].fas_x[i]=600;
            fantasma[numero_fantasma].fas_y[i]=130;
            break;
            case 4:
            fantasma[numero_fantasma].fas_x[i]=700;
            fantasma[numero_fantasma].fas_y[i]=131;
            break;
            case 5:
            fantasma[numero_fantasma].fas_x[i]=800;
            fantasma[numero_fantasma].fas_y[i]=132;
            break;
            case 6:
            fantasma[numero_fantasma].fas_x[i]=900;
            fantasma[numero_fantasma].fas_y[i]=133;
            break;
            case 7:
            fantasma[numero_fantasma].fas_x[i]=350;
            fantasma[numero_fantasma].fas_y[i]=134;
            break;
            case 8:
            fantasma[numero_fantasma].fas_x[i]=450;
            fantasma[numero_fantasma].fas_y[i]=135;
            break;
            case 9:
            fantasma[numero_fantasma].fas_x[i]=550;
            fantasma[numero_fantasma].fas_y[i]=136;
            break;
        }

Ahora toca calcular la distancia a la que están el jugador y el fantasma:

    distancia=sqrt(pow(jugador[numero_jugador].posicion_animacion.x-fantasma[numero_fantasma].fas_x[i],2)
                         +pow(jugador[numero_jugador].posicion_animacion.y-fantasma[numero_fantasma].fas_y[i],2));

Usando razones trigonómetricas básicas podemos definir un vector que va del fantasma a la posición del jugador:

    x=jugador[numero_jugador].posicion_animacion.x-fantasma[numero_fantasma].fas_x[i];
    y=jugador[numero_jugador].posicion_animacion.y-fantasma[numero_fantasma].fas_y[i];

    cos=x/distancia;
    sin=y/distancia;

    dis_x=2*cos;
    dis_y=2*sin;

Al multiplicar por 2 indicamos el tamaño del vector.

El siguiente paso es verificar que el fantasma interseque o no con el jugador:

    if((jug_w<fantasma[numero_fantasma].fas_x[i])||(fantasma[numero_fantasma].fas_w[i]<jug_x)
       ||(jug_h<fantasma[numero_fantasma].fas_y[i])||(fantasma[numero_fantasma].fas_h[i]<jug_y));

En el caso de que no interseque no hacemos nada. En otro caso:

     else
     {
     jugador[numero_jugador].numero_vidas--;
     vidas_restantes(jugador,0);
     fantasma[numero_fantasma].posicion_fantasma.x=-300;
     fantasma[numero_fantasma].fas_x[i]=-300;
     fantasma[numero_fantasma].muerto[i]=1;
     fantasma[numero_fantasma].existe[i]=0;
     fantasma[numero_fantasma].tiempo_muerto[i]=tiempo;
     }

Restamos una vida al jugador y lo hacemos pasar por la función *vidas_restantes* para que le reste una vida. Desplazamos el fantasma a una posición donde no se vea e indicamos que está muerto y no existe.

Después verificamos si el fantasma interseca con la bala:

    if(bal_w<fantasma[numero_fantasma].fas_x[i]||fantasma[numero_fantasma].fas_w[i]<bal_x
       ||bal_h<fantasma[numero_fantasma].fas_y[i]||fantasma[numero_fantasma].fas_h[i]<bal_y);

En caso negativo no pasa nada, en caso afirmativo se ejecuta el else:

    else
    {
    fantasma[numero_fantasma].posicion_fantasma.x=-300;
    fantasma[numero_fantasma].fas_x[i]=-300;
    jugador[numero_jugador].posicion_bala.x=-500;
    fantasma[numero_fantasma].muerto[i]=1;
    fantasma[numero_fantasma].existe[i]=0;
    fantasma[numero_fantasma].tiempo_muerto[i]=tiempo;
    } 

Se desplazan la bala y el fantasma fuera del mapa, el fantasma está muerto y deja de existir. Se le asigna un tiempo a la variable *tiempo_muerto* que determinará el tiempo que tarda el fantasma en reaparecer.

A continuación:

    if (fantasma[numero_fantasma].muerto[i]==1)
    {
        if (tiempo-fantasma[numero_fantasma].tiempo_muerto[i]>5.0)
        {
        fantasma[numero_fantasma].muerto[i]=0;
        }
        else;
    }

Si resulta que el fantasma está muerto y la diferencia entre el tiempo real y el tiempo asignado anteriormente es mayor que 5, entonces el fantasma dejará de estar muerto y listo para volver a generarse en una posición aleatoria.

Si no está muerto:

    else
    {
    fantasma[numero_fantasma].fas_x[i]+=dis_x;
    fantasma[numero_fantasma].fas_y[i]+=dis_y;
    }

El fantasma avanzará según las razones trigonométricas antes calculadas.

Finalmente se copiará el fantasma en el escenario mediante:

     SDL_RenderCopy(escenario,fantasma[numero_fantasma].fantasma,&fantasma[numero_fantasma].recortar_fantasma,
    &fantasma[numero_fantasma].posicion_fantasma);
