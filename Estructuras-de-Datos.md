## Implementación de las estructuras
En Monster TECG se utilizan diferentes estructuras abstractas para cumplir las funciones del juego. Por ejemplo, se utilizó una **lista circular doblemente enlazada** para poder almacenar la mano de cartas de cada jugador, donde se pueden seleccionar las cartas a jugar. También, con respecto al deck de la mesa, se almacena como una **pila**, con cartas previamente seleccionadas aleatoriamente.
Por último, se implementó un historial donde se pude ver las jugadas pasadas, tanto de uno como del rival. Este historial se almacena en una **lista doblemente enlazada**. Además la **pila** depende de una **lista simple enlazada**. Todas la estructuras se basan en un nodo común que tiene una carta como dato asociado y la posibilidad de tener un puntero al dato siguiente y al dato anterior.

### Explicación de cada estructura

**Lista circular doblemente enlazada**

Para la implementación en código de esta estructura se utilizan ambas referencias de cada nodo, una al siguiente y otra al anterior. Además, conceptualmente el último nodo de esta lista debe tener como siguiente al primero y viceversa. La lista mantiene una referencia fija al último elemento con el fin de avanzar o retroceder desde ahí. En el ejemplo siguiente se muestra como es el proceso de inserción:

    public void addLast(Card card){
        this.largo ++;
        if (this.last == null){
            this.last = new Node(card);
            this.last.setNext(this.last);
            this.last.setPrev(this.last);
        }
        else{
            Node tmp = this.last;
            this.last = new Node(card);
            this.last.setNext(tmp.getNext());
            this.last.setPrev(tmp);
            tmp.setNext(this.last);
        }
    }

**Lista doblemente enlazada**

La lista doblemente enlazada, al igual que la estructura anterior, utiliza por cada nodo dos punteros (siguiente y anterior), pero en este caso la estructura en sus nodos límite tiene referencias a "null". La implementación de esta lista se utiliza para guardar los turnos de los jugadores, accediendo a la lista por medio de una referencia al primer nodo. A continuación se ejemplifica el proceso de inserción:

    public void addLast(Card card){
        this.largo++;
        if (this.first == null){
            this.first = new Node(card);
            this.last = this.first;
        }else{
            Node tmp = this.last;
            this.last = new Node(card);
            tmp.setNext(this.last);
            this.last.setPrev(tmp);
        }
    }

**Pila (con su lista enlazada)**

Las pilas en este caso se basan en una composición/dependencia con una lista simple enlazada. De esta forma, las operaciones de la lista asociada se "redefinen" para que la pila pueda realizar sus operaciones. De igual forma, la lista simplemente enlazada contiene únicamente una referencia por nodo (hacia el siguiente), además de que se realizan las operaciones partiendo desde el primer elemento. Se presenta a continuación la operación de eliminación de la lista simple y como esta se ve reflejada en la operación de pop en la pila.

    public void deleteFirst(){
        this.largo --;
        if (this.head != null){
            this.head = this.head.getNext();
        }
    }


    public Card pop(){
        Node actualHead = this.list.getHead();
        this.list.deleteFirst();
        return actualHead.getData();
    }