Tamaño del tile: 16x16 pixeles.
Porque los assets que tengo son de 16x16 pixeles.
No se controlará a ningun personaje directamente, el control será la camara.

## Controles
- `WASD`: mover la camara
- `Espacio` o `0`: pausar el tiempo
- `1`, `2`, `3`: controlar la velocidad del tiempo


# Objetivo del Juego
El objetivo del juego es vender los recursos con lo que se consigue monedas.
Las monedas pagan a los trabajadores.

Para vender los recursos hay varias formas:
- Venderlos en el (Punto de Venta) pero a un precio bastante menor. Dan experiencia tambien pero poca.
- Tener un Contrato activo, da mas dinero que si se vendieran los recursos por el punto de venta y la experiencia que dan sea mayor. 
- (Coming soon) Se podran montar tiendas donde vendran gente a comprar productos

-------------------

# Elementos del Juego

## Fuentes de Recursos
Las (Fuentes de Recursos) son elementos en el mapa donde se extraen los recursos (madera, piedra)
En el mapa habran (Fuentes de Recursos):
- Bosque
- Cantera
Para recoger recursos de una fuente de recursos hay que construir un (Productor) encima, por ejemplo un "campamento de talado de arboles" para extraer madera de un Bosque.


## Productores

Son edificios que producen recursos: ya sean por extraccion de una Fuente de Recursos como puede ser un Bosque o una Cantera, o por cuidado de cultivos o de animales.

### Campos de cultivo
Se podra cultivar campos en cualquier sitio
pero habra mapa de fertilidad del suelo.
Los campos de cultivo seran de 3x3 tiles.
Los campos de cultivo los cuidan los `Farmers`.
Al poner el cultivo en el suelo, luego hay que elegir que cultivo se va a plantar. Los Farmer plantan las semillas, el precio de las semillas es descontado de las monedas al plantarse.
Los Farmers riegan los cultivos.
Los campos de cultivos son (Productores) que se construyen encima del suelo. (No puede construirse encima del agua por ejemplo).
Los Farmer cosechan pero dejan la cosecha en el campo hasta que es retirada a base de transportadores.
El transportador puede coger la cosecha desde cualquier casilla del campo a la que llegue.
El campo tiene un tope de cosecha almacenada. Si se llena, no se puede volver a plantar y el campo queda en pausa hasta que se retire cosecha.


## Fabricas
Estructuras que permiten construir nuevos recursos a partir de recursos que llegan por la entrada. Tendran una salida por la que sale el recurso fabricado.
En la Fabrica tendras que elegir que receta seguir, 
pueden tener varias entradas si la receta requiere de varios recursos de entrada, y en principio una unica salida.
(Opcionalmente puede haber salidas de residuos u salidas opcionales)
Tendran celdas de entrada (donde llegan las cintas transportadoras) y celdas de salida (de donde salen las cintas).


## Edificios o Estructuras

Se pueden crear automatismos para que la granja funcione sola:

### Cintas transportadoras

Transportan recursos en la direccion indicada
Son un obstaculo para los trabajadores, igual que los edificios.

### Transportadores

Cogen recursos de una estructura (campo de cultivo, campamento de talado de arboles, etc...) y lo ponen en otra (como una cinta transportdora, cofre, en el suelo, etc...).
Tienen una celda de origen donde recogen el recurso, y una celda destino donde dejarlo.
Puede haber:
- Transportadores normales
- Transportadores con filtro: se selecciona un recurso, y solo coge ese recurso del origen.


### Cofres

- Cofres (almacenes de recursos)
- Punto de venta: todo los recursos que caen aqui seran vendidos automaticamente
- Cofre de Contrato: todo los recursos que caen aqui sirven para satisfacer un contrato.
- Cofre de Tienda: Almacen solo para reponer la tienda


## Materiales de construccion
La madera y la piedra se usaran como materiales de construccion.


----------------


## Contratos
Digamos que son como las Quests del juego. 
Indican que tipo de recurso quieren y cuanta cantidad.
Dan Experiencia al finalizar el contrato.
Pueden tener una duracion limitada o ilimitada. 
Si no se cumple el contrato no se gana experiencia ni dinero.


## Arbol de tecnologias
Es un arbol donde se ira desbloqueando en cada nodo: nuevas clases de trabajadores, o maquinaria o estructuras.
Se ira completando cada nodo con la experiencia recibida. 
Si no se elige nada por parte del jugador, al completarse un nodo se elige el siguiente de manera automatica.


## Paso del tiempo
Habra dias con horas y minutos, y estaciones.
El tiempo se puede pausar y cambiar de velocidad (ver Controles).


-------------

## Trabajadores
Tienen un salario mensual.
Tienen un horario
Cuando se acaba su horario se marchan, y vuelven al dia siguiente a la hora de inicio.
Caminan por el mapa. Las cintas transportadoras y los edificios son obstaculos para ellos.
No estan asignados a un sitio en concreto: siguen las ordenes que reciben en una cola de ordenes relacionadas con los cultivos.

### Clases

- `Farmers`: Son trabajadores que cuidan cultivos
- `Lumberjacks`: Para cortar madera
- `Quarrymen`: Para coger piedra


-------------

# Prototipo
Cadena basica (orientativa):
Campo -> trigo -> Molino -> harina -> Panaderia -> pan

La madera y la piedra no se tendran en cuenta en el prototipo.
