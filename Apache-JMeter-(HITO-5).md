La primera prueba consiste en la creación de 1000 entradas (20 segundos). La segunda en la eliminación de 1000 entradas, controladas por un contador (1 segundo). La tercera prueba consiste en el ingreso de 1000 usuarios a la revisión de los formularios antiguos (1 segundo).

La primera prueba fue la más pesada, que aumento en mayor medida el response time, por lo tanto, fue la que elegimos para mostrar su gráfico.
Link: https://github.com/EstebanCastilloTello/proyectoApprende/blob/main/loadtests/ResponseTimePruebaPost.png
La prueba fue corrida 4 veces para generar un gráfico con más información.

¡Las pruebas fueron un éxito!, solo aumentando el response time en algunos casos, siendo que las buscamos con tiempos pequeños y cantidades de usuarios grandes.
Creemos que esto ocurrió así debido a la buena optimización que hay en el backend, que a gran cantidad de peticiones funciona de manera correcta, y cuando se ve superado, sigue trabajando pero a un ritmo un poco más lento.

