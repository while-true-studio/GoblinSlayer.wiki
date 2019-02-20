# Goblin Slayer GDD
## Documento de diseño
### Resumen

- **Géneros**: Acción
- **Modos**: Un jugador
- **Público obtetivo**: A partir de 12 años 
- **Plataformas**: PC - Teclado y ratón
### 0. Descripción
*Goblin Slayer* es un videojuego de acción de tipo *Hack ‘n’ Slash*  con vista de *scroll* lateral 2D que está basado en el anime de mismo nombre *Goblin Slayer*. Está ambientado en cuevas donde los goblins residen y el objetivo es acabar con todos ellos, ya que éstos causan estragos por donde pasan.
#### 0.1 Versiones del documento
v1.0 13/02/2019 
v1.1 15/02/2019
#### 1. Menús e interfaz
#### 1.1 Menú de inicio
El menú de inicio del juego consistirá en una pantalla donde se observarán los siguientes botones:
- **Jugar**: para empezar a jugar.
- **Controles**: muestra la configuración de los controles.
- **Créditos**: muestra una pantalla con los créditos.
- **Audio**: para activar o desactivar el audio.(Estará representado con un icono).
##### 1.1.1 Pantalla controles
Muestra una imagen con los controles
##### 1.1.2 Pantalla créditos
Muestra una lista con los créditos  

Además de los botones habrá un un fondo (gráfico y musical) coherente a la temática del juego.
#### 1.2 Menú de selección de nivel
Consitirá en una pantalla con tres botones, cada uno representando uno de los niveles jugables. Al inicio solamente habrá un nivel desbloqueado (nivel 1), el resto se irán desbloqueando conforme se superen los niveles.

Pegado a botón del nivel se muestra el mejor (menor) tiempo usado en superar ese nivel.
#### 1.3 Menú de pausa
Al pulsarse el botón de pausa mientras se está jugando, el juego se congela y aparecen los siguientes botones:
- **Reanudar**: volver al juego.
- **Menú principal**: se vuelve al menú pricipal, perdiéndose todo el progreso del nivel jugado.
#### 1.4 Interfaz durante el *gameplay*
El HUD en pantalla está compuesto por los siguientes elementos
1. **Barra de vida**: indicará al vida restante del jugador
2. **Barra de maná**: indicará el maná restante del jugador
3. **Cronómetro**: indicará el tiempo trancurrido dessde que se inición el nivel
4. **Barra rabia**: indicará el nivel de rabia actual. Estará divido en tres zonas, representando el *modo de rabia* actual.
5. **Modo**: representa el *modo de combate* del jugador.
6. **Avatar**: Un icono que represente al jugador, irá cambiando en función del *modo de rabia*.
7. **Vida de *boss***: Visible cuando se está en batalla con un boss, representa la vida del *boss* principal con el que se está luchado.

<font color = "red"> //*Falta añadir foto esquema* </font>


### 2. Jugabilidad
#### 2.1 Mecánicas
##### 2.1.1 Movimiento
- **Tecla *Derecha***: movimento a la derecha.
- **Tecla *Izquierda***: movimento a la izquierda.
- **Tecla *Salto***: salto y doble salto (si está en modo mago y pulsa otra vez la tecla antes de caer)
##### 2.1.2 Características y propiedades del personaje
El personaje posee las siguieentes propiedades:
- **Vida**: repensenta los puntos de vida que posee el jugador. El jugador pierde vida cuando recibe ataques de los enemigos y la recupera utilizando *magia de agua*.
Si la vida alcanza el valor 0 el jugador pierde. (Ver 2.2.2 Perder)
- **Maná**: repensenta la cantidad de maná que posee el jugador. El maná se gasta al utilizar las *magias de fuego* y *aire*; se recupera poco a poco con el paso del tiempo o rápidamente al usar *magia de agua*.
- **Rabia**: representa el nivel de rabia del jugador. Aumentar la rabia desboquea bonus de combate. (Ver 2.1.4 Modos de rabia)
##### 2.1.3 Modos de combate
El jugador tiene dos modos que puede intercambiar libremente los cuales le dan propiedades diferentes.
- **Modo mago**: permite utilizar al jugador habilidades mágicas:  
    - **Fuego**: permite atacar a distancia lanzando una bola de fuego en la dirección en la que se apunte con el ratón. Gasta maná.
    - **Agua**: permite recuperar vida y maná. Mientras se utiliza el personaje está inmóvil e indefenso.
    - **Aire**: permite hacer un doble salto.
- **Modo guerrero**: permite combatir en combate cercano:
    - **Espada**: ataca a corta distancia en la direción en la que apunta el ratón.
    - **Escudo**: bloquea los ataques que provienen de la direción en la que apunta el ratón.
##### 2.1.4 Modos de rabia
La rabia se consigue matando unidades enemigos.
Cada unidad proporciona una cantidad fija de rabia que se suma al *contador de rabia* (representado en la *Barra de rabia*).
La rabia disminuye a un ritmo constante en función del tiempo.
Si el nivel de rabia supera ciertos umbrales se activan los siguientes modos:
- **Normal(0-40%)**: el jugador no obtiene ningún bonus.
- **Masacre(40-90%)**: el jugador obtiene un bonus en la velocidad de movimiento, velocidad de ataque y daño.
- ***Slayer*(90-100%)**: el jugador obtiene un bonus aún mayor que el anterior.
#### 2.2 Dinámicas
##### 2.2.1 Objetivo
El objetivo del juego es acabar con los enemigos finales de cada nivel en el menor tiempo posible, por lo que hay que atravesar un recorrido bélico en el que el jugador debería derrotar a todos los enemigos que se encuentre en su camino.
##### 2.2.2 Perder
Cuando el jugador se queda sin vida vuelve a la pantalla de *selección de nivel* perdiendo todo el progreso del nivel que estaba jugando.
##### 2.2.3 Ganar
Cuando el jugador consigue llegar al final del nivel y derrotar al boss y todos sus esbirros se muestra una pantalla en la que se ve el tiempo empleado en superar el nivel y el mejor tiempo, si el tiempo de la última partida es mejor que el último mejor, se actualiza; tras eso se vuelve a la pantalla de *selección de nivel*, se debloquea el siguiente nivel y se muestra el mejor tiempo actuallizado(si hace falta).
#### 2.3 Estética
El apartado gráfico se realizará mediante *tiles* y *sprites* con ambientación típica de la fantasía europea medieval.
El estilo de música será potente y rápido.
Los efectos de sonido acompañarán la estética general, siendo grotescos.
### 3. Contenido
#### 3.1 Historia
La historia se desplaza al reino de Krammer, año 578 después de la Gran Guerra la cual enfrentó varias razas tales como elfos, enanos, humanos, etc. La raza humana ha sufrido grandes pérdidas en su ejército y posesiones, por lo que pueden no resistir mucho tiempo el embate de una raza inferior que se aprovecha de la situación y está creciendo de forma exponencial, los goblins, los cuales saquean, secuestran y matan  a todo humano que se encuentran. Por ello, se empiezan a crear gremios que aceptan en sus filas a todo el que quiera aventurarse con el objetivo de retener e impedir que los goblins se adentren en la ciudad y los pueblos, además de poder un día extinguir tal amenaza. De entre todos los gremios y todos los grupos destaca un ser solitario,  habilidoso y con un gran temple, además de poseer un especial odio hacia estos seres, Goblin Slayer, el cual ha jurado acabar y extinguir esta raza tan molesta.
#### 3.2 Niveles jugables
El juego va a disponer de 3 niveles.
Los niveles seguirán un patrón muy similar, imitando una sucesión de cuevas y *habitaciones* (partes de la cueva más amplias). El terreno no será llano, pero los accidentes del terreno no supondrán ningún reto para el jugador.
Las niveles dispondrán de dos zonas direfenciables:
- *Cueva*: la mayor parte del nivel, una sucesión de cavernas y túneles en los que el jugador se enfrenta a oleadas de enemigos
- *Habitación del boss*: al final de la cueva habrá una gran habitación donde estará el boss y ocurrirá la batalla final del nivel.

Los niveles tendrán a lo largo de su recorrido distintos puntos de *trigger*, mediante los cuales se activarán unos *spawners* específicos de los enemigos, que serán puntos donde se instancien éstos. Estos puntos de *trigger* se activarán una sola vez, por lo que volver a pasar por ellos no activará de nuevo los *spawners*.
##### 3.2.1 Nivel 1

- *Cueva*: zona en la que el jugador se enfrentará a enemigos comunes.
- *Habitación del boss*: zona en la que el jugador se enfrentará a enemigos comunes y al enemigo final del nivel.

Una vez se haya completado este nivel, el enemigo final de éste será tratado en posteriores niveles como un enemigo común, por lo que podrá aparecer tanto en la zona de *Cueva* como en la zona de *Habitación del boss*. 
##### 3.2.2 Nivel 2
- *Cueva*: zona en la que el jugador se enfrentará a enemigos comunes (incluyendo el enemigo final del nivel anterior). 
- *Habitación del boss*: zona en la que el jugador se enfrentará a enemigos comunes y al enemigo final del nivel. 

Una vez se haya completado este nivel, el enemigo final de éste será tratado en posteriores niveles como un enemigo común, por lo que podrá aparecer tanto en la zona de *Cueva* como en la zona de *Habitación del boss*. 
##### 3.2.3 Nivel 3
- *Cueva*: zona en la que el jugador se enfrentará a enemigos comunes (incluyendo los enemigos finales de los niveles previos).
- *Habitación del boss*: zona en la que el jugador se enfrentará a enemigos comunes y al enemigo final del nivel. 
#### 3.3 Personajes
##### 3.3.1 Personaje principal
*Goblin Slayer* es el protagonista y recibe su nombre por su dedicación a matar goblins de manera exclusiva. Aprendió a utilizar magia y es habilidoso en el manejo de la espada y el escudo. Es inteligente, solitario y precavido. 
##### 3.3.2 Enemigos
Los goblins son criaturas salvajes, sangrientas y sin piedad que se alojan en cuevas o mazmorras. Dentro su especie existen jerarquías, siendo el rey el más fuerte y, por ello, el que gobierna su sociedad. 

Estos enemigos se pueden clasificar en dos grupos: enemigos comunes y enemigos finales.
- **Enemigos comunes**: este grupo está compuesto por: *Kamikaze*, *Arquero* e *Infantería*.
- **Enemigos finales**: este grupo está compuesto por *Chamán*, *Trasgo* y *King*.

###### 3.3.2.1 Kamikaze
Enemigo comune rápido y escurridizo. Tiene poca vida, pero su ataque puede ser letal. Persigue al jugador hasta estar a una distancia pequeña (aproximadamente un *tile* de distancia) y tras acercarse, efectuará golpes rápidos con su daga. Una vez se ha acercado al jugador será difícil huir de él, pues su agilidad le permite estar cerca de manera casi constante.

Para observar sus caracterísicas técnicas ver *3.3.4 Tabla de características*.
###### 3.3.2.2 Infantería
Es considerado como enemigo común. Gracias a su vitalidad están dispuestos a resistir los golpes de aquellos que osen enfrentar a los *goblins*. No se mueven rápido, pero tampoco son lentos, por lo que un descuido puede ser el final. Portan una maza y llevan armadura. Perseguirán al jugador hasta estar cerca de él (una distancia mínima de 2 *tiles*) y cuando estén posicionados atacarán al jugador con todas su fuerzas, pero no de forma muy rápida. 

Para observar sus caracterísicas técnicas ver *3.3.4 Tabla de características*.
###### 3.3.2.3 Arquero
Enemigo común con ataque a distancia largo (posicionado en plataformas inaccesibles por el jugador, por lo que no lo perseguirá). Unidad lenta y con poca vida, pero el daño se sus flechas y la lejanía de su posición le proporciona supervivencia ante las amenazas. 

Para observar sus caracterísicas técnicas ver *3.3.4 Tabla de características*.

###### 3.3.2.4 Chamán
Goblin experto en magia negra. Se encargán también de comandar a los *Arqueros*. Gracias a su poder protector resulta difícil para los humanos encontrar sus guaridas. Es una unidad que posee una vitalidad baja, pero compensada por su poder,pues su magia infligirá mucho daño al jugador. Cada vez que una amenaza se le acerque, el *Chamán* se alejará rápidamente para salvaguardar la distancia y proteger su vida, porque a pesar de no ser muy rápidos, su magia lo dota de agilidad para mantener al jugador lejor. Será el enemigo final del *Nivel 1*, pero tras superar éste se podrá encontrar en los niveles posteriores. 
- **Habilidades**: *Agujero negro*. (Ver 3.3.3 Habilidades enemigas)

Para observar sus caracterísicas técnicas ver *3.3.4 Tabla de características*.
###### 3.3.2.5 Trasgo
Unidad muy pesada de los goblin y *Comandante* de *Kamikazes* y de *Infantería*. Son lentos, pero son grandes y fuertes. Gracias a su armadura y su físico poseen una vitalidad alta, además de poseer una maza grande y cubierta de pinchos con la que asestan grandes golpes. Esta unidad tratará de acercarse al jugador y lo atacará cuando esté a una distacia mínima (aproximadamente 3 tiles). Será el enemigo final del *Nivel 2*, pero tras superar éste se podrá encontrar en los niveles posteriores.
- **Habilidades**: *Carga*. (Ver 3.3.3 Habilidades enemigas)

Para observar sus caracterísicas técnicas ver *3.3.4 Tabla de características*.
###### 3.3.2.6 King
Enemigo final del *Nivel 3* y del juego. Es el rey de los *goblins* y dueño de los territorios conquistados por esta raza. Es un personaje fuerte, habilidoso y rápido, con apenas debilidades. Porta un hacha con la que hace trizas a sus enemigos, junto con una armadura ligera que le proporciona movilidad y una corona que simboliza su posición jerárquica entre los *goblins*.

*King* tendrá a su disposición dos estados durante el combate: 
- *Modo invocador*: Durante este modo, *King* será capaz de llamar (invocar) goblins para que se unan al combate, los cuales se instanciarán en posiciones preestablecidas.+
- *Modo batalla*: Durante este modo podrá usar *Habilidades enemigas* y perseguirá al jugador hasta estar a una distancia mínima para atacarle (aproximadamente de 3 tiles). 
- **Habilidades**: *Carga*, *Torbellino*, *Lanzamiento goblin*. (Ver 3.3.3 Habilidades enemigas)

Para observar sus caracterísicas técnicas ver *3.3.4 Tabla de características*.
##### 3.3.3 Habilidades enemigas
Los enemigos finales pueden poseer una serie de habilidades que dificultan la resolución del nivel. La habilidades tendrán un marcador previo a su acción, lo cual avisará al jugador para contrarrestarlas. 
- **Agujero negro**: un agujero por el que el enemigo se desplazará de un lugar a otro. 
- **Carga**: un desplazamiento horizontal que infligirá daño e inmovilizará un tiempo al jugador si no lo esquiva.
    - ***Contramedida***: el jugador deberá saltar por encima del enemigo mediante la mecánica de doble salto (Ver 2.1.1 Movimiento).
- **Torbellino**: ataque giratorio que hiere al jugador si se encuentra en el radio de acción.
    - **Contramedida**: el jugador deberá alejarse del enemigo.
- **Lanzamiento goblin**: el enemigo con dicha habilidad tendrá una probabilidad de lanzar *goblins kamikazes* al jugador. Dicha porbabilidad se calculará si hay *kamikazes* cerca del enemigo con la habilidad. Estos *kamikazes* infligirán daño al jugador y morirán al impactar.
    - **Contramedida**: el jugador deberá esquivar lo mejor que pueda a los enemigos lanzados para que no impacten contra él.

##### 3.3.4 Tabla de características
La siguiente tabla mostrará las características técnicas de los enemigos según los siguientes parámetros:*Tipo*, *Movimiento*, *Vida*, *Daño*, *Ataque*, *Distancia*. 

- ***Tipo***: Indica el tipo de enemigo. 
- ***Movimiento***: Indicará la velocidad de movimiento, siendo 1 la velocidad más lenta y 4 la velocidad más alta. 
- ***Vida***: Indicará el nivel de vida, siendo 1 el nivel más bajo y 4 el nivel más alto. 
- ***Daño***: Indicará el nivel de daño que se infligirán, siendo 1 el nvel más bajo y 4 el nivel más alto. 
- ***V.Ataque***: Indicará la velocidad de ataque, siendo 1 la velocidad más lenta y 4 la velocidad más alta.
- ***Distancia***: Indica si la unidad ataca de lejos o de cerca; *Cerca* si la unidad solo puede atacar a una distancia menor o igual que 3 *tiles* y *Lejos*, si es mayor a 3 *tiles*. 

|      Tipo|  Movimiento|  Vida|  Daño|V.Ataque|    Distancia|
|---------:|:----------:|:----:|:----:|:------:|:-----------:|
|  Kamikaze|           4|     1|     1|       4|      *Cerca*|
|Infantería|           2|     2|     2|       2|      *Cerca*|
|   Arquero|           1|     1|     2|       2|      *Lejos*|
|    Chamán|           1|     2|     3|       2|      *Lejos*|
|    Trasgo|           1|     3|     4|       1|      *Cerca*|
|      King|           3|     4|     4|       3|*Cerca/Lejos*|
### 4 Referencias
- ***Goblin Slayer*** (edición manga y anime)
- Saga de videojuegos ***Metroid***
- Saga de videojuegos ***Castlevania***