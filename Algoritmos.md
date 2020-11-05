## Patrones de diseño


**Singleton**

Este patrón se utiliza para asegurar que las clases tengan una instancia única. Este patrón fue implementado en la parte de interfaces del proyecto, siendo el menú y el tablero de juego. Todas las interfaces se manejan con Singleton.

**Factory Method**

En este patrón, se provee una única superclase para poder obtener diferentes subclases con sus atributos y objetos iguales. Este método se utilizó en el siguiente patrón, para poder crear las diferentes cartas, ya que hay varias que son iguales pero con diferentes stats, por ejemplo las cartas de minions.

**Facade Performer**

Con este patrón se procesan los datos del jugador (vida, maná, número de cartas, etc.) para ejecutar los efectos de las cartas en estos stats, por si recibe daño, o si se cura, dependiendo de las cartas utilizadas en el juego, en ese momento.


**Clase Cartas**

En esta clase se implementan las cartas con sus respectivo tipo, daño, coste e imagen a utilizar. Se crearon varios facades para cada tipo de carta, cada uno con más o menos complejidad a la hora de ser jugada. Por ejemplo:



![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Minions/Minion1.png)

Esta carta de minion tiene una única función: Al jugarse daña al rival con la cantidad indicada en la carta. Esto aplica para todas las cartas de minions, reducen el maná y dañan al enemigo.

![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/Breaker.png)

Esta carta, a diferencia de los minions, es un truco, con una complejidad mayor. Además de asegurarse de que el coste de maná sea menor al maná disponible, también debe obtener los datos de la vida del rival y dañar o curar al enemigo (o sea, si reduce la variable de vida o si la aumenta), conforme la vida que tenga el rival en ese momento.

![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/Diagrama%20de%20clases.png)