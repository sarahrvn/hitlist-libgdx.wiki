# Propuesta del Juego - Hitlist

## 1. Introducción

### 1.1 Objetivo

El objetivo del proyecto es desarrollar un videojuego en red PvP en 2D para PC, inspirado en el estilo y las mecánicas del juego “Brawlhalla”. En el mismo, los jugadores tienen la posibilidad de elegir a su peleador entre una amplia variedad de personajes, los cuales tendrán armas y dinámicas a su disposición para poder vencer a sus oponentes en sus combates.

Este videojuego será programado en Java, utilizando la versión 8 update 441, e integrará el framework LibGdx en su versión 1.13.1.

El propósito de este trabajo es adquirir habilidades de investigación y aprendizaje autónomo, utilizando todo lo aprendido en la materia para desarrollar un videojuego completo, como también explorando y aprehendiendo información externa. A través de este proyecto, además, se espera poder investigar y dominar el uso de LibGdx, una herramienta clave para el desarrollo de juegos en Java.

Al finalizar el proyecto, se espera haber alcanzado todos los objetivos planteados, logrando un videojuego funcional, atractivo y jugable en red. Este desarrollo permitirá poner en práctica los conocimientos adquiridos en la materia sobre programación, desarrollo en red y diseño de videojuegos, promoviendo tanto la creatividad como el crecimiento técnico del equipo.

![Imagen](https://github.com/user-attachments/assets/49176ac7-d055-4863-840d-3bccf046b9c6)

**Figura 1.** Imagen del juego Brawlhalla

***Gameplay del juego Brawlhalla:*** [Video](https://www.youtube.com/watch?v=ip7y9M7hbS8)



### 1.2 Alcance

El alcance del proyecto abarca el desarrollo de un videojuego en red utilizando las tecnologías mencionadas. El juego permitirá a los jugadores combatir en solitario o de forma cooperativa en red (hasta un máximo de 4 jugadores), con la posibilidad de elegir entre distintos modos de juego, mapas y personajes.

La perspectiva será lateral (side view), lo que implica que la acción se desarrollará en una pantalla semi-fija, con leves desplazamientos de cámara que seguirán los movimientos de los personajes, procurando mostrar siempre la mayor parte del área de combate.

El alcance se divide en dos niveles:


**Alcance Deseable:**

El proyecto, en su versión ideal, incluirá **4 modalidades de juego**:

- **Entrenamiento:** el jugador podrá enfrentarse en modo offline a oponentes controlados por el juego (bots). Esta modalidad está pensada para que el usuario pueda mejorar sus habilidades, probar personajes y familiarizarse con las mecánicas sin depender de otros jugadores.

- **Amistoso:** los participantes lucharán entre sí por diversión, sin recompensas, con el objetivo de demostrar quién es el mejor. Máximo 4 luchadores, pudiendo jugar todos contra todos o en equipos.

- **Competitivo:** los jugadores competirán, ya sea en solitario o en pareja, para subir de rango y alcanzar posiciones destacadas. Este modo incluirá un sistema de recompensas basado en el rendimiento. Se podrá elegir entre los modos 1v1 y 2v2, donde los rangos serán independientes entre sí, es decir, no serán trasladables de un modo al otro.

- **Minijuegos:** se incorporarán modalidades creativas, distintas a la jugabilidad estándar. Un ejemplo de esto podría ser una variante donde, a falta de armas, los jugadores se vean limitados a luchar mediante el uso de sus propias extremidades y la manipulación de un solo tipo de artilugio (ej: bombas).

Los jugadores tendrán a su disposición una considerable cantidad de mapas y personajes a elegir, con la opción de conseguir elementos customizables y personajes extra, haciendo que la experiencia del usuario sea más personalizada. Cada personaje tendrá, a su vez, dos posibles armas asignadas por defecto para utilizar en combate.


**Alcance Mínimo:**

En caso de no lograrse la implementación completa del alcance deseado, se garantizará como mínimo el desarrollo del **modo amistoso entre 2 jugadores en red**, con una **variedad limitada de armas, mapas y personajes, sin tienda**. Como base, se incluirán al menos **4 alternativas de cada uno** de estos elementos, asegurando así una experiencia jugable funcional y con diversidad básica. Además, se hará que cada uno de los personajes tenga asignado solamente un arma por defecto.



## 2. Temas a investigar

A lo largo del desarrollo del proyecto, será necesario investigar y profundizar una serie de temas técnicos y artísticos para poder llevar a cabo el videojuego de forma integral. Algunos de estos temas pueden ser:


**Bibliotecas y Frameworks Específicos para Desarrollo de Juegos**
- **LibGdx:** Investigar el funcionamiento del framework LibGDX, incluyendo su arquitectura interna y las herramientas que proporciona para la creación de gráficos en 2D, manejo de eventos, audio, etc.

**Herramientas de Desarrollo y Plataformas de Despliegue**
- Explorar distintos tipos de software que faciliten el diseño e implementación del juego, prestando especial atención a la creación de escenarios 2D, sus elementos visuales y la forma de integrarlos con LibGDX.

**Assets Gráficos**
- **Gráficos y Sprites:** Investigar recursos y técnicas para crear o adquirir sprites, tilesets y demás elementos visuales que se adapten al estilo del juego. Esto incluye personajes, artilugios, escenarios, efectos visuales y elementos de interfaz.
- **Animaciones:** Aprender a crear y gestionar animaciones fluidas para personajes, ataques, transiciones y elementos interactivos dentro del juego.

**Música y Efectos Sonoros**
- **Bancos de sonido:** Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.

**Gestión del Proyecto**
- **Control de Versiones:** Aprender a utilizar herramientas como Git para gestionar el código fuente de forma eficiente, facilitando el trabajo colaborativo, el seguimiento de cambios y la posibilidad de analizar el avance del proyecto a lo largo del tiempo.



## 3. Descripción de la propuesta

**Concepto del Juego**

El juego se llama "**Hitlist**". Nos adentramos en los conflictos que vienen con la fama, donde los jugadores toman como propio el ego de ser una celebridad y buscan competir con aquellos que se interpongan en su camino al estrellato. En esta realidad paralela, los famosos se desquitan en peleas cronometradas o con intentos limitados, definiendo de manera poco artística quién es el mejor.


**Vista y Aspecto Gráfico**

"**Hitlist**" se presentará con una vista lateral (side view), permitiendo que los jugadores tengan una visión clara y completa del área de combate mediante leves movimientos en la cámara que acompañan la vista. Este diseño asegura que los competidores siempre tengan el control total de la acción sin distracciones, enfocándose directamente en la jugabilidad.

Por otro lado, los gráficos serán en 2D con un estilo caricaturesco, estilizado y colorido, acompañado de animaciones fluidas que refuerzan la personalidad visual del juego


**Personajes:**

En los camerinos, antes de salir a combate, los jugadores contarán con una selección de personajes, cada uno con características únicas en cuanto a diseño, armas principales y estadísticas. Todos los personajes tendrán habilidades de movimiento estándar (correr, saltar, esquivar) y estadísticas predeterminadas para cada uno (fuerza, defensa, velocidad) que se mostrarán debajo de cada personaje antes de ser seleccionados (en el caso de querer iniciar una partida) o en la tienda (al querer comprarlo).


**Mecánicas del Juego**

Los competidores buscarán ganar los combates utilizando técnicas propias, aprovechando las debilidades de sus contrincantes y usando a su favor sus habilidades. Se podrá golpear con las extremidades del personaje, como también con las herramientas brindadas durante el juego (armas, artilugios, etc.).

Cuanto más debilitado esté un jugador por los golpes de su oponente, más fácil será empujarlo hacia los bordes del mapa. Al tocar cualquiera de los extremos, el participante pierde una vida. El ganador de la pelea será el último en pie o quien, al terminarse el tiempo, tenga mayor cantidad de vidas. En situación de empate, habrá muerte súbita.


**Multijugador**

Se podrá cooperar o competir con otros jugadores en línea.

En el caso de realizar peleas en equipo, los compañeros de un mismo grupo deberán tener cuidado de no golpearse los unos a los otros, es decir, hay fuego amigo.

(Para más detalle, ver el apartado de *Alcance*)


**Controles del Juego**

- **Movimiento:**
Las teclas *A*, *D* y *S* para mover al jugador hacia la izquierda, derecha y abajo respectivamente.

- **Salto:**
La tecla *W* o *Espacio* para saltar hacia arriba.

- **Golpe normal:**
Mouse botón *izquierdo*.

- **Golpe fuerte:**
Mouse botón *derecho*.

- Esquivar:
La tecla *Shift* para esquivar golpes provenientes de otro jugador.

- Menú de Pausa:
La tecla *ESC* abre un menú que permite abandonar el combate para volver a la pantalla principal, otorgándole así la victoria al oponente. No se podrá pausar la pelea.


**Elementos del Juego**

**|Mapas**

- Luego de seleccionar los personajes, se mostrará un menú de mapas a elegir. Los mismos podrán contar con
plataformas fijas, movibles, sin colisión, y demás. Si un jugador llega a los límites del mapa en cualquiera de
sus extremos, pierde una vida.

**|Objetos**

- **Armas:** Aparecerá en el suelo un elemento en representación a un arma. Al recogerlo, el arma otorgada al
jugador dependerá del personaje elegido antes de iniciar la pelea, como también influirá en el daño que
causará la misma. Posibles opciones: espadas, martillos, cañones, pistolas, etc. En el caso de tener dos armas
principales, se sorteará de forma aleatoria cuál será la brindada al jugador. La animación de estas variará
según corresponda.
- **Artilugios:** Aparecerán en el suelo y, a diferencia de las armas, serán iguales para todos y cada una tendrá un
daño asignado. Servirán como ayuda adicional durante la pelea. Un ejemplo de los mismos puede ser una
bomba. La animación de estas variará según corresponda.

**|Sistema de vidas**

- En partida, de forma general, los jugadores tendrán cada uno 3 vidas. Se determinará a futuro si se
implementará un sistema en el cual los usuarios estén habilitados a modificar a su gusto esta limitación.
Gráficamente, tanto la debilitación como las vidas restantes de cada jugador estarán visibles en el lado superior
derecho de la pantalla, debajo del ícono del personaje correspondiente.



## 4. Aportes

Si bien “**Hitlist**” toma como inspiración a juegos como el “Brawlhalla” en su dinámica general de combates en 2D, el proyecto se propone a ofrecer una experiencia distinta y con identidad propia.

Una de las diferencias más evidentes radica en la temática: mientras uno se basa en un universo de guerreros mitológicos y personajes de fantasía, Hitlist se sumerge en un universo paralelo donde la fama, el ego y el espectáculo se mezclan con el combate. La ambientación y narrativa implícita del juego hace que la personalidad del mismo sea completamente original.

En términos de jugabilidad, se incorporan elementos que no están presentes en el juego que lo inspira. Por ejemplo, al imponer el **fuego amigo** en las partidas por equipos, los jugadores se ven obligados a tener un mayor nivel de coordinación táctica para poder ganar.

Por último, Hitlist conecta de forma directa con distintos sectores del entretenimiento, ya que los personajes están basados en celebridades del cine, la música y otros medios. Esto no solo le aporta una característica destacable y reconocible, sino que también convierte al juego en un punto de encuentro para jugadores interesados en la cultura de las artes en general.




