# Sesión número 10 de Mecatrónica (Viernes 23 de octubre de 2026)
El día de hoy, tuvimos una clase únicamente teórica.Pues ya vamos a empezar a realizar nuestro proyecto final, el cual consiste en que nuestro coche RC, se mueva completamente solo. Y para lograr esto, Oliver empezo a darnos las bases del control PID.

### Control PID
¿Que es un control PID? Pues un control PID, es como un piloto automático que se encarga de de corregir un valor hasta llegar al valor deseado. Significa "Proportional Integral Derivate", y cada sigla se encarga de algo. PAra entender como funciona, hay que imaginar que, para llegar al punto deseado, hay un mamrgen de error, el cual se debe de corregir.

### Proportional
La proporcional se encarga de intnetar corregir el error proporcionalemmnte. ¿Que quiere decir esto? Que si el errror es fuerte, la accion a tomar tammbien lo es. Si tengo una velocidad de 20, y tengo que llegar a 90, entonces acelerara de manera brusca. SIn emmbargo, al tener que responder tan bruscamente al error, eso termina causando que como tal, nunca llegue a la meta que tiene, pues estara constantemente pasandose de esta, y corrigiendo nuevamente con una acción brusca. 
### Integral
Se encarga de ir sumando el error poco a poco. POdría decirse que es la memoria del PID. Constantemente estara buscando la manera de borrar el error acumulado hasta que este desaparezca finalmente.
### Derivativa
Por último, esta al derivativa, la cual verifica que tan rapido cambia el error. Si cambia demasiaod brusco, este se encarga de "frenar". Si cammbia bastante lento, entonces se encarga de que no te pases de la meta ya estbalecida.

Combinando estos 3, es como se crea un control PID. Nosotors dentro del carrito RC, estaremos utilizando 2 controles PID, uno para que el coche llegue al balón, y otro para que el coche lleve el balon a la portería. Todo esto mediante una camara que funcionara como sensor, basandose en lo visto en la sesión numero 7.

Tecnícammente eso fue todo por la sesión del día de hoy. Tambien vimos ejes rotatorios, los cuales, sirven para ubicar en donde estará el eje de rotación del vehículo dependiendo de la ubicación de las ruedas de este. Actualmente no logro encontrar las fotos que nos compartió olvier, por lo que creoo que tendre que dejarlo para otra entrada.