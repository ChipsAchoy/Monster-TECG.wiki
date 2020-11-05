# Documentación del proyecto Monster TECG

## Aspectos generales

Monster TECG es un juego de cartas desarrollado utilizando Java y con una interfaz diseñada utilizando Java Swing. Este se basa en cartas con distintos atributos, habilidades, daños y costes de maná que dotan al usuario de una gran variedad de estrategias para ganarle a su rival. Además, posee un modo de multijugador local basado en la comunicación por sockets, los cuales envían paquetes JSON que contienen los turnos de los jugadores. 

La jugabilidad se da por medio de la implementación de distintas estructuras de datos abstractas que permiten definir la baraja del jugador (utilizando una pila), la mano de cartas (utilizando una lista circular doblemente enlazada) y la lista de turnos (con una lista doblemente enlazado) realizados por ambos jugadores. Los tipos de cartas y sus habilidades se detallan a continuación:



En las otras páginas de esta Wiki se encuentran los detalles de implementación de los patrones de diseño, datos abstractos, algoritmos y demás estrategias utilizadas para programar este juego.