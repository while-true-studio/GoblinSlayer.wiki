# Índice de Componentes

A continuación se listan todos los componentes del proyecto. Esta página servirá mayormente para futuras referencias.  
<!--------------------------------------------------------------->
## Attackable
### Resumen

Este componente implica que el gameObject que lo posee puede recibir daño.

### Dependencias

- [Health](#health)
- [IDead](#idead)

### API
#### Atributos
None
#### Métodos
- OnAttack: Es dañado para inflingir daño al GameObject que lo posee.  
  ```cs
    public void OnAttack(int damage);
    ```
  - **Parámetros**:
    - **int** damage`: La cantidad de daño que el objeto debe recibir.
  - **Return**: `void`
<!--------------------------------------------------------------->
## CameraBehabiour
### Resumen
Makes the *Camera* with is attached follow a target.  

### Dependencias
None
### API
#### Atributos
- **Transform** target: the target that the *Camera* must follow.
#### Métodos
None
<!--------------------------------------------------------------->
## IDead
### Resumen
Interfaz que describe que el objeto puede morir.  
**Nota**: Las clases hijas deben implementar el comportamiendo para la muerte.

### Dependencias
None

### API
- OnDead: Método que implementará el omportamiento cuando un objeto debe *morir*
  ```cs
  public void OnDead();
  ```
  
<!------------DEPRECATED------------------------------------>
<!--
## EnemyMovement
### Resumen

### Dependencias

### API
->
<!------------DEPRECATED------------------------------------>

## GameManager

### Resumen
Se encarga de controlar el estado del juego
### Dependencias
None
### API
//TODO
<!--------------------------------------------------------------->
## GoblinDead
Implementación de [IDead](idead).  
### Resumen
Este componente implementa el comportamiendo de un *Goblin* al *morir*.  
El comportamiento consiste en:
- Añade la cantidad de Rabia adecuada al contador de Rabia
- Mostar la animación de muerte del *Goblin*
- Eliminar el GameObject
### Dependencias
//TODO
### API
Implementa `IDead.OnDead()`
<!--------------------------------------------------------------->
## Health

### Resumen
Este componente se encarga de la gestión de la vida del GameObject.
### Dependencias
None
### API
#### Atributos
- **int** maxHealth: La cantidad máxima de vida.
- **bool** Alive`: `true` si el GameObject *está vivo* `false` en caso contrario.
#### Métodos
- LoseHealth: Aplica daño y actualiza el estado del GameObject (vivo/muerto)
    ```cs
    public void LoseHealth(int amount);
    ```
  - **Parámetros**: 
      - **int** amount: La cantidad de vida que debe perder el jugador
- RestoreHP: Recupera vida del GameObject.
  ```cs
  public void RestoreHP(int amount);
  ```
  - **Parámetros**
    - **int** amount: La cantidad de vida que se debe regenerar.
- GetHP: devuelve la cantidad de vida restante del GameObject
  ```cs
  public int GetHP();
  ```
  - **Returns**: `int` La cantidad de vida que le queda el GameObject.
<!------------------------------------------------------------>
## IA
//TODO

### Resumen

### Dependencias

### API

<!------------------------------------------------------------>
## Jumper

### Resumen
Hace saltar al GameObject que lo posee.
### Dependencias
- [RigidBody2D](https://docs.unity3d.com/es/current/Manual/class-Rigidbody2D.html)

### API
#### Atributos
- **float** jumpForce: la fuerza con la que el GameObject debe saltar.
#### Métodos
- Jump: Hace saltar al GameObject.
  ```cs
  public void Jump();
  ```

<!------------------------------------------------------------>
## Mana

### Resumen
Este componente se encarga de la gestion del *maná* del GameObject que lo posee.
Características adicionales:
- Regenera maná de forma constante con el tiempo
- Solamente gasta maná si el coste de maná es menor o igual a la cantidad de maná del que dispone.
### Dependencias
None
### API
#### Atributos
- **float** maxMana: indica la cantidad máxima de maná.
- **float** currentMana: indica la contidad actual de maná.
- **float** autoManaRegenRate: la cantidad de mana que regenera por segundo.
#### Métodos
- UseMana: usa, si puede, la cantidad de maná indicada
  ```cs
  public bool UseMana(float spellCost);
  ```
  - **Parámetros**:
    - **float** spellCost: la cantidad de maná que se pretende gastar.
  - **Returns**: `bool`, `true` si se ha podido gastar la cantidad de maná indicado, `false` en caso contrario.
<!------------------------------------------------------------>
## MeleeAttacker

### Resumen
Este componente permite al poseedor atacar a *melee*

### Dependencias
None
### API
#### Atributos
- **float** range: El máximo alcance del ataque.
- **int** damage`: La cantidad de daño que inflije a un [Attackable](#attackable).
#### Métodos
- MakeAttack: Ataca a todos los [Attackable](#attackalbe) que encuenta entre el objeto poseedor de este componente en el rango `range` en la direción dada.
  ```cs
  public void MakeAttack(Vector2 normalVector);
  ```
  - **Parámetros**:
    - **Vector2** normalVector: el vector director(normalizado) del ataque.

<!------------------------------------------------------------>
## PlayerController

### Resumen
Este componente se encarga de gestionar el input para controlar al `Player`

### Dependencias
- [Walker](#walker)
- [Jumeper](#jumper)
### API
#### Atributos
- **KeyCode** leftKey: la tecla para moverse a la izquierda.
- **KeyCode** rightKey: la tecla para moverse a la derecha.
- **KeyCode** jumpKey: la tecla para saltar.
- **KeyCode** switchModeKey: la tecla para cambiar de modo(guerrero/mago).
- **KeyCode** attackKey: la tecla para atacar.
- **KeyCode** defendKey: la tecla para defender
- **KeyCode** menuKey: la tecla para abrir el menu.
#### Métodos
None
<!------------------------------------------------------------>
## PlayerDead
Implementación de [IDead](idead).
### Resumen
Implementa el comportamiento del jugador al morir. Este comportamiento consiste en:
- Reiniciar el nivel.
### Dependencias
None
### API
#### Atributos
None
#### Métodos
Implementa `IDead.OnDead()`.
<!------------------------------------------------------------>
## Projectile

### Resumen
Define el comportamiento de un proyectil, el cual cosiste en:
- Establecer la dirección del proyectil.
- Disparar el proyectil en esa dirección en función de los atributos del mismo.
- Cuando colisiona, destruir el GameObject y si con quién colisiona es un [Attackable](#attackable), le inflinje daño en función de los atributos que posea.
### Dependencias
- [RigidBody2D](https://docs.unity3d.com/es/current/Manual/class-Rigidbody2D.html)

### API
#### Atributos
- **float** projectileSpeed: la velocidad con la que se debe disparar el proyectil.
- **int** damage: La cantidad de daño que inflinge el proyectil al colisionar con un [Attackable](#attackable)
#### Métodos
- SetDirection: establece la direción en la que se debe disparar el proyectil
  ```cs
  public void SetDirection(Vector2 direction);
  ```
  - **Parámetros**:
    - **Vector2** direction: Vector que determina la direción del disparo. *Nota*: Debe estar normalizado.
- ShootYourSelf: Dispara el proyectil dueño de este componente.
  ```cs
  public void ShootYourSelf();
  ```
## Rage

### Resumen

### Dependencias

### API

## Shield

### Resumen

### Dependencias

### API

## Shooter

### Resumen

### Dependencias

### API

## SkillHealing

### Resumen

### Dependencias

### API

## Walker

### Resumen

### Dependencias

### API
