---
titulo: "Examen 2013: avenida 8 y rectángulo"
eyebrow: "Examen · 2013"
resumen: "Recorrer la avenida 8 hasta una esquina vacía y dibujar un rectángulo con lo juntado."
orden: 1
escenario_ciudad:
  - { av: 8, ca: 1, flores: 2, papeles: 1 }
  - { av: 8, ca: 2, flores: 1 }
  - { av: 8, ca: 3, papeles: 2 }
  - { av: 8, ca: 4, flores: 2, papeles: 1 }
---

# Examen 2013: avenida 8 y rectángulo

## Enunciado

Escriba un algoritmo para que el robot recorra la avenida 8 juntando todas las flores y todos los papeles hasta encontrar una esquina vacía. Luego debe recorrer un rectángulo que comience en (1,1), donde el alto del rectángulo es igual a la cantidad de flores juntadas en la avenida 8 y el ancho o base es igual a la cantidad de papeles juntados en la avenida 8.

**Ejemplo:** si cuando el robot termina de recorrer la avenida 8 (porque encontró la esquina vacía) juntó 5 flores y 4 papeles, debe posicionarse en (1,1) y hacer un rectángulo donde el alto es 5 y el ancho es 4.

**Nota:** se debe usar modularización (como mínimo un módulo para la avenida 8 y otro para el rectángulo). La esquina vacía de la avenida 8 seguro existe. El total de flores y de papeles de la avenida 8 es menor o igual a 99.

## Solución

Antes de escribir, sacá del enunciado lo que cambia el código:

- **La avenida se recorre con `mientras`**: no sabés cuántas cuadras hay hasta la esquina vacía. Se sigue mientras haya flor **o** papel, y como la esquina vacía seguro existe no hace falta mirar el borde.
- **`Avenida8` produce los dos contadores**, así que van como `ES`. **`Rectangulo` solo los usa**, así que van como `E`.
- El "menor o igual a 99" garantiza que el rectángulo no se sale de la ciudad.

```rinfo
programa Examen2013Avenida8
procesos
  proceso Avenida8(ES flores: numero; ES papeles: numero)
  comenzar
    flores := 0
    papeles := 0
    Pos(8,1)
    mientras HayFlorEnLaEsquina | HayPapelEnLaEsquina
      mientras HayFlorEnLaEsquina
        tomarFlor
        flores := flores + 1
      mientras HayPapelEnLaEsquina
        tomarPapel
        papeles := papeles + 1
      mover
  fin
  proceso Rectangulo(E alto: numero; E ancho: numero)
  comenzar
    repetir 2
      repetir alto
        mover
      derecha
      repetir ancho
        mover
      derecha
  fin
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    f: numero
    p: numero
  comenzar
    Avenida8(f, p)
    Pos(1,1)
    Rectangulo(f, p)
  fin
variables
  R-info: robot1
comenzar
  AsignarArea(R-info,ciudad)
  Iniciar(R-info,1,1)
fin
```

Lo que mira quien corrige:

- En cada esquina primero junta todo y **después** mueve. Al llegar a la esquina vacía la condición da falso y el robot ya no se mueve.
- `Pos` no cambia hacia dónde mira el robot: sigue mirando al norte, así que el rectángulo arranca subiendo (alto primero, como pide el enunciado).
- Si no juntó nada, `repetir 0` no mueve al robot y no hay error.

Con la ciudad de prueba junta 5 flores y 4 papeles en las cuatro primeras esquinas y frena en (8,5), que está vacía: es el ejemplo del enunciado.
