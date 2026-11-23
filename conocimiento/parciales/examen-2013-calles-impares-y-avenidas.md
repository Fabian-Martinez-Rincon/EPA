---
titulo: "Examen 2013: calles impares y tres avenidas"
eyebrow: "Examen · 2013"
resumen: "Recorrer las calles impares hasta juntar 10 flores y después tres avenidas contando papeles."
orden: 2
---

# Examen 2013: calles impares y tres avenidas

## Enunciado

Escriba un algoritmo para que el robot recorra las calles impares de la ciudad. Cada calle debe recorrerse hasta juntar al menos 10 flores. Una vez que ha recorrido todas las calles debe recorrer la avenida 10, la avenida 11 y la avenida 12 juntando todos los papeles. Al finalizar de recorrer las tres avenidas debe informar la cantidad total de papeles juntados.

**Nota:** se debe usar modularización (como mínimo un módulo para las calles y otro para las avenidas). Seguro que cada calle tiene al menos 10 flores.

## Solución

Dos recorridos distintos, y cada uno pide una estructura distinta:

- **Calles impares**: son 50 (de la 1 a la 99), así que van con `repetir 50` y una variable que salta de a 2. Dentro de la calle no sabés cuántas cuadras vas a caminar: `mientras` no llegues a 10 flores. Como seguro las hay, no hace falta mirar el borde.
- **Avenidas 10, 11 y 12**: son enteras, 100 esquinas cada una, así que van con `repetir`. El total de papeles se acumula entre las tres, por eso el robot inicializa el contador una sola vez y el módulo lo recibe como `ES`.
- Ojo con la orientación: después de `derecha` el robot mira al este para las calles. Para subir por las avenidas tiene que volver a mirar al norte, y como R-info solo gira a la derecha son tres `derecha` más.

```rinfo
programa Examen2013CallesImpares
procesos
  proceso JuntarFlores(ES flores: numero)
  comenzar
    mientras HayFlorEnLaEsquina
      tomarFlor
      flores := flores + 1
  fin
  proceso RecorrerCalle
  variables
    flores: numero
  comenzar
    flores := 0
    JuntarFlores(flores)
    mientras flores < 10
      mover
      JuntarFlores(flores)
  fin
  proceso JuntarPapeles(ES papeles: numero)
  comenzar
    mientras HayPapelEnLaEsquina
      tomarPapel
      papeles := papeles + 1
  fin
  proceso RecorrerAvenida(ES papeles: numero)
  comenzar
    repetir 99
      JuntarPapeles(papeles)
      mover
    JuntarPapeles(papeles)
  fin
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    calle: numero
    av: numero
    papeles: numero
  comenzar
    derecha
    calle := 1
    repetir 50
      Pos(1, calle)
      RecorrerCalle
      calle := calle + 2
    repetir 3
      derecha
    papeles := 0
    av := 10
    repetir 3
      Pos(av, 1)
      RecorrerAvenida(papeles)
      av := av + 1
    Informar(papeles)
  fin
variables
  R-info: robot1
comenzar
  AsignarArea(R-info,ciudad)
  Iniciar(R-info,1,1)
fin
```

Lo que mira quien corrige:

- `flores` se pone en 0 **dentro** del módulo de la calle: es por calle, no en total. Si lo inicializás una sola vez afuera, a partir de la segunda calle el robot ya tiene 10 y no camina.
- `RecorrerAvenida` junta en la esquina de salida, mueve 99 veces y junta también en la última: son 100 esquinas. Con `repetir 100` y el `mover` adentro, el último `mover` se sale de la ciudad.
- `papeles` se inicializa una vez, antes de las tres avenidas, y se informa una vez, al final.

Con la ciudad de prueba cada calle impar tiene 6 flores en la avenida 2 y 5 en la 4, así que el robot camina hasta la avenida 4 y junta 11. En las avenidas hay 3 + 2 + 4 papeles: informa 9.
