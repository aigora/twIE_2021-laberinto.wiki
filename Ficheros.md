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