En este apartado se hablará de la gestión de ficheros en el programa.

Al finalizar el programa (se termina el bucle principal) la siguiente línea de código nos envía a la función *fichero()*:

    SDL_RenderClear(escenario);//Limpia lo que haya en el escenario
        copiar_atributos(jugador,0,escenario); //Pega en el escenario las caracteristicas de cada jugador tras acabar el bucle
        copiar_atributos(jugador,1,escenario);
        SDL_RenderPresent(escenario);//Presenta el render sobre la venana principal

    }//Fin del bucle principal y por tanto de la partida

    fichero(jugador,0);

Se le introducen 2 argumentos: el vector de estructuras del jugador y la posición en el vector. Internamente la función se presenta de la siguiente forma:


```
    void fichero (variables_jugador jugador[], int numero_jugador)
    {
        FILE *datos_partida;
        int i;

    datos_partida=fopen("Nombre partida.txt","w");

    if (datos_partida==NULL)
    {
        printf("Error al guardar el juego");
    }

    else
    {
        for (i=0; i<=1;i++)
        fprintf(datos_partida,"%i %i %i %i %i %i %i %i %i %i %i %i %i %i %i %i %i %i ",
                jugador[i].posicion_animacion.x,jugador[i].posicion_animacion.y,jugador[i].posicion_animacion.w,jugador[i].posicion_animacion.h,
                jugador[i].recortar_animacion.x,jugador[i].recortar_animacion.y,jugador[i].recortar_animacion.w,jugador[i].recortar_animacion.h,
                jugador[i].posicion_vidas.x,jugador[i].posicion_vidas.y,jugador[i].posicion_vidas.w,jugador[i].posicion_vidas.h,
                jugador[i].recortar_vidas.x,jugador[i].recortar_vidas.y,jugador[i].recortar_vidas.w,jugador[i].recortar_vidas.h,
                jugador[i].numero_vidas,jugador[i].contador_bala);

        fprintf(datos_partida,"\n");

        for (i=0;i<=1;i++)
        {
        fprintf(datos_partida,"Numero de jugador %i\n\n",i);

        fprintf(datos_partida,"Numero de vidas: %i\n",jugador[i].numero_vidas);
        fprintf(datos_partida,"Balas usadas: %i\n",jugador[i].contador_bala);

        fprintf(datos_partida,"Recargando, intersecan, balas existe: %i %i %i\n",jugador[i].recargando,jugador[i].intersecan,jugador[i].bala_existe);

        fprintf(datos_partida,"Posicion bala: x:%i y:%i w:%i h:%i\n",jugador[i].posicion_bala.x,jugador[i].posicion_bala.y,jugador[i].posicion_bala.w,jugador[i].posicion_bala.h);

        fprintf(datos_partida,"Posicion animacion: x:%i y:%i w:%i h:%i\n",jugador[i].posicion_animacion.x,jugador[i].posicion_animacion.y,jugador[i].posicion_animacion.w,jugador[i].posicion_animacion.h);
        fprintf(datos_partida,"Recortar animacion: x:%i y:%i w:%i h:%i\n",jugador[i].recortar_animacion.x,jugador[i].recortar_animacion.y,jugador[i].recortar_animacion.w,jugador[i].recortar_animacion.h);

        fprintf(datos_partida,"Posicion municion: x:%i y:%i w:%i h:%i\n",jugador[i].posicion_municion.x,jugador[i].posicion_municion.y,jugador[i].posicion_municion.w,jugador[i].posicion_municion.h);
        fprintf(datos_partida,"Recortar municion: x:%i y:%i w:%i h:%i\n",jugador[i].recortar_municion.x,jugador[i].recortar_municion.y,jugador[i].recortar_municion.w,jugador[i].recortar_municion.h);

        fprintf(datos_partida,"Posicion vidas: x:%i y:%i w:%i h:%i\n",jugador[i].posicion_vidas.x,jugador[i].posicion_vidas.y,jugador[i].posicion_vidas.w,jugador[i].posicion_vidas.h);
        fprintf(datos_partida,"Recortar vidas: x:%i y:%i w:%i h:%i\n",jugador[i].recortar_vidas.x,jugador[i].recortar_vidas.y,jugador[i].recortar_vidas.w,jugador[i].recortar_vidas.h);

        fprintf(datos_partida,"\n\n");
        }
    }

    fclose(datos_partida);
}
```

Como podemos ver se trata de una función simple que únicamente abre un fichero en modo escritura ("w") y rellena los datos de la partida. Estos datos se corresponden con las posiciones de los jugadores, el número de balas gastadas, el número de vidas restantes...

En la primera línea del fichero se escriben los datos que nos van a servir posteriormente para cargar la partida.

En las líneas posteriores se escriben todos los datos de la partida de una forma ordenada. Si tras acabar el juego el usuario desea ver las estadísticas de la partida, serán estos datos los que se presentarán en la consola.


### Cargando la partida...

Al abrir el programa se le preguntará al usuario por pantalla si desea iniciar una nueva partida o prefiere cargar una anterior.

En el caso de que elija cargar una partida anterior será la función *cargar_partida* la que se implemente:

```
    void cargar_partida(variables_jugador jugador[], int numero_jugador, _Bool cargar, SDL_Renderer *escenario)
    {
    FILE *puntero_datos;
    int aux;
    int i=0,j=0;

    if (cargar)
    {
    puntero_datos=fopen("Nombre partida.txt","r");
    for (i=0;i<2;i++)
    fscanf(puntero_datos,"%i %i %i %i %i %i %i %i %i %i %i %i %i %i %i %i %i %i ",
            &jugador[i].posicion_animacion.x,&jugador[i].posicion_animacion.y,&jugador[i].posicion_animacion.w,&jugador[i].posicion_animacion.h,
            &jugador[i].recortar_animacion.x,&jugador[i].recortar_animacion.y,&jugador[i].recortar_animacion.w,&jugador[i].recortar_animacion.h,
            &jugador[i].posicion_vidas.x,&jugador[i].posicion_vidas.y,&jugador[i].posicion_vidas.w,&jugador[i].posicion_vidas.h,
            &jugador[i].recortar_vidas.x,&jugador[i].recortar_vidas.y,&jugador[i].recortar_vidas.w,&jugador[i].recortar_vidas.h,
            &jugador[i].numero_vidas,&jugador[i].contador_bala);

    fclose(puntero_datos);
    }
}
```

De nuevo se trata de una función muy simple que se basa únicamente en *fscanf*.

Se abre el fichero que hemos creado anteriormente en modo lectura ("r") y lee la primera línea del mismo, en la que se encontraban los datos más relevantes de la partida anterior.

La función leerá los valores del fichero y se los asignará a las posiciones de los jugadores, número de vidas, balas usadas...

No asigna valores a variables que indican si el jugador se encontraba recargando o si había una bala en el terreno de juego, entre otras, debido a su prescindibilidad.

Esta función no asigna el color que tenía el jugador en la partida anterior, por lo tanto habrá que hacer una comprobación antes de inicar el bucle:

    if (cargar) //Al cargar la partida el color de los jugadores se resetea; es necesario comprobar el numero de vidas restantes
    {
    for (int i=0;i<2;i++)
    {
        if (jugador[i].numero_vidas==3)
            SDL_SetTextureColorMod(jugador[i].animacion,255,255,255);
        else if (jugador[i].numero_vidas==2)
            SDL_SetTextureColorMod(jugador[i].animacion,0,255,0);
        else
            SDL_SetTextureColorMod(jugador[i].animacion,255,0,0);
    }

Si se ha seleccionado la opción de cargar partida, la función accederá al número de vidas restantes de los jugadores y les asignará un color a los mismos en función del valor obtenido.

###Cargar diferentes partidas

Previamente hemos definido cómo cargar una partida mediante el uso de los ficheros. En este apartado se definirá cómo cargar partidas específicas.

Para lograr cargar una partida con un nombre concreto, lo primero será crear un fichero con dicho nombre. Basta con introducir en la función *fichero()* un nuevo argumento , que será una cadena de caracteres:

    void fichero (variables_jugador jugador[], int numero_jugador, char nombre_partida[]);

Y en la definición de la función sustituir el nombre del fichero por la cadena de caracteres:

    FILE *datos_partida;
    int i;

    datos_partida=fopen(nombre_partida,"w");

La cadena de caracteres será pedida en el menú principal al usuario mediante *scanf* al principio del juego.

De esta forma el programa creará ficheros con datos correspondientes a diferentes nombres de partidas. Para cargar una de estas partidas concretas es tan simple como introducir la cadena de caracteres *nombre_partida* como argumento en la función *cargar_partida()*:

    void cargar_partida(variables_jugador jugador[], int numero_jugador, _Bool cargar, SDL_Renderer *escenario, char nombre_partida[])
    {
    FILE *puntero_datos;
    int i=0;

    if (cargar)
    {
    puntero_datos=fopen(nombre_partida,"r");

Ya está cargada la partida en cuestión!!

...sin embargo, todavía faltan un par de detalles. Para acceder a la partida basta con cargar la partida con el nombre desde el menú principal. Los problemas vienen con la opción *Nueva partida*. Si se creasen varias partidas con el mismo nombre, el ordenador se volvería loco para saber a cuál acceder. De alguna forma necesitamos llevar un registro de las partidas que se van jugando.

De nuevo recurriremos a los ficheros. Definimos un fichero *registro_partidas* y al principio de todo el programa lo abrimos en modo añadir. Luego lo cerramos:

    FILE *registro_partidas;

    registro_partidas=fopen("Registro de las partidas.txt","a");
    fclose(registro_partidas);

Está operación de abrir y cerrar parece inútil, pero no lo es. Como veremos, posteriormente es necesario abrir este mismo fichero en modo read. Si el fichero no existiese, el programa dejaría de acceder y no sería posible continuar con el programa.

En cierto modo la operación anterior se asegura de que el fichero existe, en caso negativo lo crea.

>Nota: no tiene sentido realizar esta operación en modo write porque borraría todo lo que hubiese escrito anteriormente.

A continuación, nos vamos a la opción *Nueva partida*:

                            printf("Nombre de la partida: ");
                            scanf(" %[^\n]",nombre_partida);
                            strcat(nombre_partida,".txt");

                            registro_partidas=fopen("Registro de las partidas.txt","r");

                            while (feof(registro_partidas)==0)
                            {
                                fscanf(registro_partidas,"%[^\n]\n",comprobacion_nombre);

                                if(strcmp(nombre_partida,comprobacion_nombre)==0)
                                {
                                        printf("Ya existe una partida con ese nombre\n");
                                        printf("1-<Usar otro nombre>\n2-<Cargar partida>\n");
                                        scanf("%i",&elegir[3]);

                                        if (elegir[3]==1)
                                        {
                                            printf("Nombre de la partida: ");
                                            scanf(" %[^\n]",nombre_partida);
                                            strcat(nombre_partida,".txt");
                                            fseek(registro_partidas,0,SEEK_SET);
                                        }
                                }
                            }
                            if (elegir[3]==2)
                                multijugador(1,nombre_partida);

                            else
                            {
                            fclose(registro_partidas);
                            registro_partidas = fopen("Registro de las partidas.txt","a");
                            fprintf(registro_partidas,"%s\n",nombre_partida);
                            fclose(registro_partidas);

                            printf("Nombre usuario 1: ");
                            scanf(" %[^\n]",usuario1);
                            printf("\nNmbre usuario 2: ");
                            scanf(" %[^\n]",usuario2);

                            printf("Iniciando partida...\n");
                            multijugador(0,nombre_partida);
                            }


Se introduce el nombre de la partida con *scanf* y le concatenamos mediante *strcat* la extensión (.txt) en este caso. A continuación abrimos el fichero antes creado en modo read:

                            printf("Nombre de la partida: ");
                            scanf(" %[^\n]",nombre_partida);
                            strcat(nombre_partida,".txt");

                            registro_partidas=fopen("Registro de las partidas.txt","r");


Iniciamos un bucle while que finalizará cuando se alcance el final del fichero:

      while (feof(registro_partidas)==0)

La primera operación e el bucle es leer la primera línea del fichero y asignársela a una cadena de de caracteres (*comprobación_nombre*):

      fscanf(registro_partidas,"%[^\n]\n",comprobacion_nombre);

Comparamos la cadena *comprobacion_nombre* con el nombre de la partida introducido:

      if(strcmp(nombre_partida,comprobacion_nombre)==0)

En el caso de ser iguales se ejecuta el if:


                                        printf("Ya existe una partida con ese nombre\n");
                                        printf("1-<Usar otro nombre>\n2-<Cargar partida>\n");
                                        scanf("%i",&elegir[3]);

                                        if (elegir[3]==1)
                                        {
                                            printf("Nombre de la partida: ");
                                            scanf(" %[^\n]",nombre_partida);
                                            strcat(nombre_partida,".txt");
                                            fseek(registro_partidas,0,SEEK_SET);
                                        }
                         
Saltan 2 *printf* que i¡nos indican que el nombre de la partida ya existe, y nos ofrece la opción de cargar la partida con dicho nombre o de usar otro nombre. 

En el caso de que elijamos la opción de usar otro nombre, nos pedirá que le introduzcamos el nuevo nombre y nos sitúa al principio del fichero para iniciar la comprobación. De nuevo, la función recorrerá el fichero comparando línea a línea lo que haya en el fichero con el nuevo nombre.

En el caso de que elijamos cargar partida, se terminaría de ejecutar el bucle (no hay peligro de que encuentre 2 veces el mismo nombre, aunque se podría usar un *fseek* para llegar al final) y cargaría la partida como hemos visto antes:

    if (elegir[3]==2)
        multijugador(1,nombre_partida);

En este caso no se grabará ningún nombre en el fichero *Registro de las partidas.txt* porque ya estaba grabado de antes. 

Si se hubiera creado una partida nueva se ejecutaría el else:

                           else
                            {
                            fclose(registro_partidas);
                            registro_partidas = fopen("Registro de las partidas.txt","a");
                            fprintf(registro_partidas,"%s\n",nombre_partida);
                            fclose(registro_partidas);

                            printf("Nombre usuario 1: ");
                            scanf(" %[^\n]",usuario1);
                            printf("\nNmbre usuario 2: ");
                            scanf(" %[^\n]",usuario2);

                            printf("Iniciando partida...\n");
                            multijugador(0,nombre_partida);
                            }

Cierra el modo read del fichero y lo vuelve a abrir, esta vez en modo add. Graba el nombre de la nueva partida y un salto de línea. Luego nos pide nombres de usuario e inicia la partida.