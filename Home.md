# Documentación del proyecto Monster TECG

## Aspectos generales

Monster TECG es un juego de cartas desarrollado utilizando Java y con una interfaz diseñada utilizando Java Swing. Este se basa en cartas con distintos atributos, habilidades, daños y costes de maná que dotan al usuario de una gran variedad de estrategias para ganarle a su rival. Además, posee un modo de multijugador local basado en la comunicación por sockets, los cuales envían paquetes JSON que contienen los turnos de los jugadores. 

La jugabilidad se da por medio de la implementación de distintas estructuras de datos abstractas que permiten definir la baraja del jugador (utilizando una pila), la mano de cartas (utilizando una lista circular doblemente enlazada) y la lista de turnos (con una lista doblemente enlazado) realizados por ambos jugadores. Los tipos de cartas y sus habilidades se detallan a continuación:

## Cartas

En Monster TECG, existen 3 tipos de cartas: Minions, Hechizos y Trucos, cada uno con una rareza determinada (Común, Raro, Épico y Legendario). Cada carta tiene habilidades únicas, siendo las Legendarias y las Épicas las más poderosas.

### **Minions**

Estas cartas hacen un daño especificado por un coste de maná. Entre más alta la rareza, más daño y coste tendrá la carta.

![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Minions/Minion1.png) 
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Minions/Minion2.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Minions/Minion3.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Minions/Minion4.png)

### **Hechizos**

Estas cartas tienen como objetivo infligir un efecto en el jugador contrario o en sí mismo, como un salto de turno o curación, respectivamente.

![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Hechizos/Wind.png) 
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Hechizos/Fireball.png) 
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Hechizos/Freeze.png) 
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Hechizos/Electrocute.png) 
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Hechizos/Heal.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Hechizos/Crazy.png)

### **Trucos**

Estas cartas son las más poderosas del juego, ya que tienen la posibilidad de darle vuelta a una partida o bien acabar con el oponente en 2 turnos. La mayoría de estas cartas tienen un condicional de la vida o el maná del rival, lo cual agrega un poco de estrategia de si jugarlas ahora o después.

![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/Mix.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/Breaker.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/Bleed.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/Magic.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/Delete.png)
![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/ManaCounter.png)

En las otras páginas de esta Wiki se encuentran los detalles de implementación de los patrones de diseño, datos abstractos, algoritmos y demás estrategias utilizadas para programar este juego. El manejo del proyecto utilizando Azure DevOps se puede observar en: https://dev.azure.com/ChipsAchoy/Monster%20TECG