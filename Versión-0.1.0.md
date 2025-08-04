# Versión 0.1.0 - Hitlist

## Decisiones de diseño

- Para esta versión temprana del proyecto se eligió que el personaje jugable sea Sabrina Carpenter.
  Esta decisión fue tomada a dedo por los programadores, priorizando simplemente contar con un personaje funcional para poder implementar y probar el sistema de movimiento e integrar animaciones y colisiones sin preocuparse por la variedad de personajes.
  En versiones futuras se incluirán más personajes para enfocarse en el diseño general del juego.

- Se comenzó el proyecto con la idea de utilizar la librería de LibGDX Box2D, para generar las colisiones del mapa creado en Tiled y del personaje. Al desarrollar la actual versión del juego la implementación de Box2D era más compleja de lo que se esperaba, por lo que se decidió utilizar una caja de colisión utilizando la clase Rectangle de LibGDX.

Actualmente, las colisiones se manejan con zonas con Rectangle en las que el personaje colisiona con los bloques.

Se planea implementar Box2D en futuras versiones para generar las colisiones del mapa y del personaje.

- En esta versión del juego se decidió que la cámara debía estar centrada en el mapa.

Se planea que en las siguientes versiones del "Hitlist" la cámara se aleje o acerque dependiendo de cual sea la distancia entre los personajes, agregándole inmersión y dinamismo al juego.

- En esta versión del juego en el HUD aparecen las tres vidas que tiene el personaje, esto todavía no es funcional ya que en proximas versiones si uno de los personajes cae al vacío perderá una vida y reaparecerá otra vez en el terreno para seguir combatiendo.

- Actualmente, en esta versión temprana, los personajes no pueden atacar y no hay armas implementadas. Sin embargo, se planifica el desarrollo de un sistema de combate que incluirá armas distintivas para cada personaje, con ataques diferentes para cada uno de estos. Dando así una mayor variedad, profundidad y diferenciación entre cada uno de los personajes.
