# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: Paula Rivas González

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ✔ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ✔ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ✔ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ✔ |

## Capturas

### Nivel 2
![Nivel 2 OK.png](capturas/Nivel%202%20OK.png)

### Nivel 3
![Nivel 3 OK.png](capturas/Nivel%203%20OK.png)

### Nivel 4
![Nivel 4 OK.png](capturas/Nivel%204%20OK.png)

## Respuestas a «Para pensar»

### Nivel 1
1. Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?

    No falla siempre, Al comentar el `Util.dormir(5)` y ejecutarlo 10 veces 7 ejecuciones dieron OK todo y 3 solo un Error. Esto no significa que el programa sea correcto. Al haver quitado el sleep solo hemos reducido la condiciona de carrera pero sigue estando hay 


2. Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?

    No se ha arreglado nada. Esto es porque en Java a nivel bytecode tanto libres-- y libres = libres - 1 se traducen en la misma instrucciones por lo que tienen el mismo resultado.

### Nivel 2
3. `entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?

    Lo que pasa es que entre que salimos de entrar() y que se vuelva a adquirir en getLibres(), otro hilo podría entrar o salir del parking y como resultado ya no estaría correspondiendo el número de plazas libres con el momento en el que entro


4. Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?

    Lo que puede fallar ahora sería que la caja cuadrada tenemos dentro de salir() tenemos Until.dormir(10) por lo que entre leer recaudo y escribir, varios coches salen a la vez por lo que se pisan pagos igual al Nivel 1.
   
    Segunda comprobación que puede fallar es que al cerrar queden 3 plazas libres esto es porque al ejecutar libres++ sin que este sincronizada con se pueden perder incrementos de otros coches entrando y al final quedan menos o mas plaza libres de las 3 reales. 

    Tercera comprobación Nunca hubo más coches que plazas esto es porque si un coche ejecuta dentro-- sin protecion si otro ejecuta el contrario el contador dentro puede estar desfasado.

### Nivel 3
5. Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?
    
    Si no utilizamos el true los coches no entran en un estricto orden en el que llegaron. Al realizar varias pruebas se puede ver que un coche recien llegado coge una plaza liverada antes que otro que lleva un tiempo esperando. Esto lo que puede producir es inanición si tenemos muchos coches llegando continuamente.

6. Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?
 
    Solo dejaria de funcionar si ocurre una excepción mientras el coche está dentro del parking. Ese hilo dejaría de devolver su permiso al semáforo por lo que el parking perdería una plaza permanentemente hasta agotarlas todas. 

7. ¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?

   - **new Semaphore(2):** Lo que pasa es podria pasar a pagar a dos conductores a la vez al mismo cajereo automático, aunque la recaudación final seguiría cuadrando porque los métodos de caja están sincronizados.

   - **new Semaphore(0):** Cuando le damos a run este llega un momento que se bloquea y se queda pillado esto es porque en el semáforo no tiene permisos disponibles por lo quq el primer coche que intente hacer cajero.acquire() se queda bloqueado para siempre esperando un permiso que nadie libera dejando lo pillado.

### Nivel 4
8. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?

    - **ESPERA PLAZA:** Un coche que estera plaza se encuentra en estado WAIT(WAITING) porque ha llamado a wait() dentro de entrar() y esta dormido en la cola del monitor sin limite de tiempo hasta que otro hilo llame.
    - **APARCADO:** Un coche aparcado esta en estado TWAIT(TIMED_WAITING) porque esta ejecutando Until.dormir(Util.azar(200, 500)) que es una espera temporar que cuando termina esta despierta por si solo sin la necesidad de notificación.

9. Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?

    Aquí funciona porque todos están sujetos a la misma condición y cualquiera puede usar el permiso liberado. Por ello dejaria de funcionar en el momento en el que existan multiples condiciones distintas sobre el mismo monitor, como un productor-consumidor: si un consumidor vacía un hueco y llama a `notify()`, podría despertar por azar a otro consumidor en lugar de a un productor, dejando el programa bloqueado.

10. Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.

    Lo que me falla es  `Nunca hubo más coches que plazas (máximo 7/3)`. la secuencia de la ejecuación es la siguiente:
    1. `Coche-1`, `Coche-2` y `Coche-3` entran priemero y ocupa las 3 plazas libres.
    2. Los otros 5 coches entran en `entrar()`, comprueban `if (libres == 0)` y se quedan dormidos con `wait()` por loq eue estan en WAIT.
    3. En el instante `0,22s`, el `Coche-3` termina y ejecuta `salir()`: dejando una plaza libre por lo que llama a notifyAll(), despertando a los otros 5 coches que estaban en WAIT.
    4. `Coche-4` coge el cerrojo primero, y sale del `if` sin mirar si hay sitio, por lo que reta y entra ocupando la plaza libre.
    5. Justo despues le siguen los otros coches y al usar `if` y no `while` ninguno comprueba si hay plazas libres y ligen ejecutando `libres--` y entran todos a la vez esto en lo que provoca que haya 7 coches dentro de 3 plazas.   

## Uso de IA

He utilizado la guia.
