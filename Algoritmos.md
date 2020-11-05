## Patrones de diseño

Para explicar el flujo del software a la hora de jugar el juego es necesario explicar los patrones de diseño que se utilizaron, ya que parte de la arquitectura de software se basa en estos con el fin de reducir el código, facilitar la creación de objetos, o bien, con el fin de unificar los puntos de acceso a partes del código que son comunes a distintas clases.

**Singleton**

Este patrón se utiliza para asegurar que las clases tengan una instancia única, de forma estática, con el fin de proveer un único punto de acceso a un recurso. En este caso, el patrón Singleton se utilizó para que todas las clases que requirieran cambiar y consultar datos sobre el jugador puedan hacerlo de forma global. De esta forma, se definió la clase "PlayerManager", la cual contiene todos los datos que van desde la vida, el maná, la mano de cartas, la baraja y métodos para operar estos datos de forma centralizada.

**Template Method**

En este patrón, se provee una única superclase abstracta para poder derivar diferentes clases con el fin de utilizarlas de forma equivalente. Este patrón se utilizó a la hora de procesar los turnos, ya que al ser tantos tipos de cartas distintos fue necesario simplificar la estructura de estas clases y la forma en la que se invocaban sus métodos.

`/**
 * Implementación de un factory method que permite heredar a otros facades
 * @author Anthony Chaves
 */
public abstract class FacadePerformer {
    protected Card card;
    
    /**
     * Muestra la carta y actualiza los turnos
     * @param card carta a procesar
     */
    public void showCard(Card card){
        this.card = card;
        PlayerManager.getInstance().setTurns(1);
        System.out.println("Tipo"+card.getType()+"Dmg"+card.getDmg());
    }
    
    /**
     * Método abstracto que realiza cambios en el jugador
     * @param dmg daño de la carta
     */
    public abstract void makeChanges(int dmg);
}`

De este método se derivan clases particulares que definen el método abstracto "makeChanges", el cual realiza los efectos de cada carta al jugador. Para explicar la forma en la que estas clases específicas acceden a los datos del jugador es necesario explicar el siguiente patrón.

**Facade Performer**

Con este patrón se procesan los datos del jugador (vida, maná, número de cartas, etc.) para ejecutar los efectos de las cartas en estos stats, por si recibe daño, o si se cura, dependiendo de las cartas utilizadas en el juego, en ese momento.


**Clase Cartas**

En esta clase se implementan las cartas con sus respectivo tipo, daño, coste e imagen a utilizar. Se crearon varios facades para cada tipo de carta, cada uno con más o menos complejidad a la hora de ser jugada. Por ejemplo:



![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Minions/Minion1.png)

Esta carta de minion tiene una única función: Al jugarse daña al rival con la cantidad indicada en la carta. Esto aplica para todas las cartas de minions, reducen el maná y dañan al enemigo.

![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/cartas/Trucos/Breaker.png)

Esta carta, a diferencia de los minions, es un truco, con una complejidad mayor. Además de asegurarse de que el coste de maná sea menor al maná disponible, también debe obtener los datos de la vida del rival y dañar o curar al enemigo (o sea, si reduce la variable de vida o si la aumenta), conforme la vida que tenga el rival en ese momento.

![](https://github.com/ChipsAchoy/Monster-TECG/blob/main/MonsterTECG/Diagrama%20de%20clases.png)