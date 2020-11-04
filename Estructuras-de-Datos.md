## ¿En qué consiste la implementación del juego?
En Monster TECG se utilizan diferentes implementos para cumplir las funciones del juego. Por ejemplo, se utilizó una **lista circular doblemente enlazada** para poder almacenar la mano de cartas de cada jugador, donde se pueden seleccionar las cartas a jugar. También, con respecto al deck de la mesa, se almacena como una **pila**, con cartas previamente seleccionadas aleatoriamente.
Por último, se implementó un historial donde se pude ver las jugadas pasadas, tanto de uno como del rival. Este historial se almacena en una **lista doble enlazada**, utilizada para que la **pila** pueda accesar y utilizarla.

### Ejemplos de programación
**Lista circular doblemente enlazada**

`this.last = new Node(card);`

`this.last.setNext(this.last);`

`this.last.setPrev(this.last);`

Aquí se agrega un elemento al final de la lista, en este caso, se agrega una carta nueva al mazo del jugador, al momento de tomar una carta.

**Lista doblemente enlazada**

` public void printL(){`

        `Node tmp = this.head;`
        `while (tmp != null){`
            `System.out.print("<"+tmp.getData().getType()+">");`
           ` tmp = tmp.getNext();
        }`
`}`

Con este código se consigue ver el contenido en la lista, con sus respectivos datos.