---
titulo: "Nivelación 28/11/2025: calle 50 y avenida 30"
eyebrow: "Examen · Curso previo de nivelación · 28/11/2025"
resumen: "Cinco preguntas de opción múltiple y un programa: contar en la calle 50 las esquinas sin papeles y con exactamente 3 flores, y si son más de 15, buscar en la avenida 30 una esquina con solo papeles."
orden: 4.5
escenario_ciudad:
  - { av: 2, ca: 50, flores: 3 }
  - { av: 3, ca: 50, flores: 3 }
  - { av: 4, ca: 50, flores: 3 }
  - { av: 5, ca: 50, flores: 3 }
  - { av: 6, ca: 50, flores: 3 }
  - { av: 7, ca: 50, flores: 3 }
  - { av: 8, ca: 50, flores: 3 }
  - { av: 9, ca: 50, flores: 3 }
  - { av: 10, ca: 50, flores: 3 }
  - { av: 11, ca: 50, flores: 3 }
  - { av: 12, ca: 50, flores: 3 }
  - { av: 13, ca: 50, flores: 3 }
  - { av: 14, ca: 50, flores: 3 }
  - { av: 15, ca: 50, flores: 3 }
  - { av: 16, ca: 50, flores: 3 }
  - { av: 17, ca: 50, flores: 3 }
  - { av: 20, ca: 50, flores: 3, papeles: 1 }
  - { av: 21, ca: 50, flores: 4 }
  - { av: 30, ca: 10, flores: 1, papeles: 2 }
  - { av: 30, ca: 20, papeles: 2 }
---

# Nivelación 28/11/2025: calle 50 y avenida 30

## Enunciado

Introducción a la Informática, curso previo de nivelación. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina` (y `HFELB` / `HPELB`, de `HayFlorEnLaBolsa` / `HayPapelEnLaBolsa`).

### 1. Indique la opción correcta para incrementar un contador si la esquina tiene flor y tiene papel.

**A:**

```rinfo
si ~(HFELE | HPELE)
  cont := cont + 1
```

**B:**

```rinfo
si (HFELE & HPELE)
  cont := cont + 1
```

**C:**

```rinfo
si ~(~HFELE | ~HPELE)
  cont := cont + 1
```

**D:**

```rinfo
si ~(HFELE & HPELE)
  cont := cont + 1
```

- **E:** B y D son correctas
- **F:** A y C son correctas
- **G:** B y C son correctas
- **H:** A y B son correctas

### 2. Dado el siguiente código, indique qué hace el robot en la ciudad configurada como se indica.

- La esquina (1,98) tiene 3 papeles y 2 flores.
- La esquina (1,99) tiene 1 papel y 0 flores.
- La esquina (1,100) tiene 0 papeles y 2 flores.
- El resto de las esquinas están vacías.

El robot inicia en la esquina (1,1) orientado hacia arriba.

```rinfo
robot robot1
comenzar
  mientras ~(HPELE & HFELE)
    mover
  repetir 2
    mover
fin
```

- **A:** El robot se detiene en (1,1)
- **B:** El robot se detiene en (1,97)
- **C:** El robot se detiene en (1,98)
- **D:** El robot se detiene en (1,99)
- **E:** El robot se detiene en (1,100)
- **F:** El robot se cae de la ciudad

### 3. Indique cuál es la condición equivalente a `~(HFELB | HPELB)`.

- **A:** `(~HFELB & ~HPELB)`
- **B:** `~(~HFELB & ~HPELB)`
- **C:** `~~(HFELB | HPELB)`

### 4. Indique la opción correcta. El robot debe recorrer la avenida 1 hasta encontrar una esquina sin flor y con papel, que seguro existe.

**A:**

```rinfo
robot robot1
comenzar
  mientras (~HFELE & HPELE)
    mover
fin
```

**B:**

```rinfo
robot robot1
comenzar
  mientras (HFELE | ~HPELE)
    mover
fin
```

**C:**

```rinfo
robot robot1
comenzar
  mientras ~(~HFELE & HPELE)
    mover
fin
```

**D:**

```rinfo
robot robot1
comenzar
  mientras ~(~HFELE | HPELE)
    mover
fin
```

- **E:** A y B son correctas
- **F:** A y D son correctas
- **G:** B y C son correctas
- **H:** Ninguna es correcta

### 5. Indique la opción correcta. El robot debe recorrer las primeras 5 calles impares juntando todos los papeles. Finalmente debe informar la cantidad total de papeles recogidos.

**A:**

```rinfo
robot robot1
variables
  papTot: numero
comenzar
  papTot := 0
  repetir 5
    derecha
    repetir 49
      mientras (HPELE)
        papTot := papTot + 1
        tomarPapel
      mover
    mientras (HPELE)
      papTot := papTot + 1
      tomarPapel
    mover
    Pos(PosAv + 2, 1)
  Informar(papTot)
fin
```

**B:**

```rinfo
robot robot1
variables
  papTot: numero
comenzar
  papTot := 0
  derecha
  repetir 5
    repetir 100
      mientras (HPELE)
        papTot := papTot + 1
        tomarPapel
      si (PosAv < 100)
        mover
    Pos(PosAv + 2, 1)
  Informar(papTot)
fin
```

**C:**

```rinfo
robot robot1
variables
  papTot: numero
comenzar
  papTot := 0
  derecha
  repetir 5
    mientras (HPELE)
      papTot := papTot + 1
      tomarPapel
    repetir 99
      mover
      mientras (HPELE)
        papTot := papTot + 1
        tomarPapel
    Pos(PosAv + 2, 1)
  Informar(papTot)
fin
```

**D:**

```rinfo
robot robot1
variables
  papTot: numero
comenzar
  papTot: numero
  comenzar
    derecha
    repetir 5
      papTot := 0
      repetir 99
        mientras (HPELE)
          papTot := papTot + 1
          tomarPapel
        mover
      mientras (HPELE)
        papTot := papTot + 1
        tomarPapel
      mover
      Pos(PosAv + 1, 1)
    Informar(papTot)
fin
```

- **E:** A y C son correctas
- **F:** B y C son correctas
- **G:** A y D son correctas
- **H:** Ninguna es correcta

### 6. Desarrollo de programa

Realice un programa para que el robot recorra la calle 50, cuente e informe la cantidad de esquinas sin papeles y con exactamente 3 flores. Luego, si las esquinas contadas son más de 15, debe recorrer la avenida 30 hasta encontrar una esquina que contenga solo papeles (puede no existir). Finalmente debe informar la esquina en donde se detuvo.

## Solución

**Respuestas:** 1 G · 2 E · 3 A · 4 G · 5 H.

**1, opción G (B y C).** "Tiene flor y tiene papel" se escribe tal cual: `HFELE & HPELE`, que es la B. La C es lo mismo por De Morgan: `~(~HFELE | ~HPELE)` es `~~HFELE & ~~HPELE`, y las dobles negaciones se van. La A, por De Morgan, es `~HFELE & ~HPELE`: cuenta las esquinas vacías. La D es la negación de la B: cuenta todas las esquinas a las que les falta algo.

**2, opción E: se detiene en (1,100).** El `mientras` sigue mientras la esquina **no** tenga papel y flor a la vez. Desde (1,1) sube por esquinas vacías hasta (1,98), que tiene las dos cosas, y ahí corta. Después vienen dos `mover` sin preguntar nada: (1,99) y (1,100). No se cae, porque la calle 100 todavía es parte de la ciudad. La C, (1,98), es la de quien se olvida del `repetir 2`, y la (1,99) es la trampa de quien cree que el `mientras` corta en la primera esquina con algo.

**3, opción A.** De Morgan: negar un "o" da un "y" con cada parte negada: `~HFELB & ~HPELB`. Se lee "no tiene flor ni papel en la bolsa". La B, por De Morgan, es `HFELB | HPELB`, justo lo contrario. La C es una doble negación: vuelve a ser `HFELB | HPELB`.

**4, opción G (B y C).** "Hasta encontrar una esquina sin flor y con papel" es "mientras **no** sea así": `~(~HFELE & HPELE)`, que es la C. Por De Morgan da `HFELE | ~HPELE` ("tiene flor o no tiene papel"), que es la B. Como la esquina seguro existe, no hace falta cuidar la calle 100. La A sigue mientras la esquina **cumple**, que es al revés. La D, por De Morgan, es `HFELE & ~HPELE`: sigue solo mientras haya flor y no haya papel, así que frena en la primera esquina vacía.

**5, opción H (ninguna).** Las cuatro fallan:

- La A gira a la derecha **adentro** del `repetir 5`, así que en cada calle cambia de dirección (la segunda la recorre hacia abajo y se cae). Además mueve 49 veces y no 99, y cambia de avenida en vez de calle.
- La B y la C recorren bien una calle (la B mira las 100 esquinas con el `si (PosAv < 100)`, la C mira la primera y después mueve y mira 99 veces), pero al terminarla hacen `Pos(PosAv + 2, 1)`. El robot está en la avenida 100, así que intenta ir a la avenida 102: se sale de la ciudad. Para pasar a la siguiente calle impar hacía falta `Pos(1, PosCa + 2)`.
- La D ni siquiera compila: repite la declaración de `papTot` y abre un segundo `comenzar` adentro del cuerpo. Además pone `papTot` en 0 en cada calle (informa solo la última), mueve una vez de más al final de la calle y suma 1 a la avenida.

**6.** Lo que hay que sacar del enunciado antes de escribir:

- **Para saber si hay exactamente 3 flores hay que contarlas**, y para contarlas hay que tomarlas. El enunciado no prohíbe modificar las esquinas, pero conviene devolverlas: la avenida 30 cruza la calle 50 en (30,50), y una esquina tocada podría cambiar lo que se ve después.
- **La calle 50 tiene 100 esquinas**: se mira antes de cada uno de los 99 `mover` y una vez más al final.
- **"Más de 15" es `> 15`**, no `>= 15`.
- **Para la avenida 30 hay que mirar hacia arriba.** `Pos` no cambia la orientación, y después de la calle el robot mira a la derecha: hacen falta tres `derecha`. Como la esquina buscada puede no existir, el `mientras` también frena en la calle 100.
- **"Solo papeles" es papel y no flor.**
- **La esquina donde se detuvo** se informa con `PosAv` y `PosCa`. Si las contadas no son más de 15, el robot no recorre la avenida 30 y se detiene donde terminó la calle 50, (100,50): también se informa esa.
- **Todo va en el cuerpo del robot**, sin procesos: en Introducción a la Informática no se ven procesos ni parámetros. El conteo de la esquina se escribe dos veces: adentro del `repetir 99` y para la última esquina.

```rinfo
programa Nivelacion2025Calle50
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    cant: numero
    flo: numero
  comenzar
    derecha
    cant := 0
    Pos(1,50)
    repetir 99
      flo := 0
      mientras HayFlorEnLaEsquina
        tomarFlor
        flo := flo + 1
      repetir flo
        depositarFlor
      si ~(HayPapelEnLaEsquina) & (flo = 3)
        cant := cant + 1
      mover
    flo := 0
    mientras HayFlorEnLaEsquina
      tomarFlor
      flo := flo + 1
    repetir flo
      depositarFlor
    si ~(HayPapelEnLaEsquina) & (flo = 3)
      cant := cant + 1
    Informar(cant)
    si cant > 15
      repetir 3
        derecha
      Pos(30,1)
      mientras ~(HayPapelEnLaEsquina & ~(HayFlorEnLaEsquina)) & (PosCa < 100)
        mover
    Informar(PosAv)
    Informar(PosCa)
  fin
variables
  R-info: robot1
comenzar
  AsignarArea(R-info,ciudad)
  Iniciar(R-info,1,1)
fin
```

Lo que mira quien corrige:

- `flo` vuelve a 0 en **cada** esquina y `repetir flo` devuelve exactamente lo que se tomó: la esquina queda como estaba.
- La condición junta las dos cosas con `&`: sin papel **y** exactamente 3 flores. Una esquina con 3 flores y un papel no cuenta.
- Errores típicos: mirar solo 99 esquinas de la calle, no volver `flo` a 0 (sumaría las flores de toda la calle), usar `>= 15`, olvidarse de girar antes de la avenida 30 (el robot la recorrería hacia la derecha, sobre la calle 1), y no cuidar la calle 100 en una búsqueda que puede no tener éxito.

Con la ciudad de prueba hay 16 esquinas de la calle 50 con exactamente 3 flores y ningún papel (avenidas 2 a 17). (20,50) tiene además un papel y (21,50) tiene 4 flores, así que no cuentan. El robot informa 16, que es más de 15, y recorre la avenida 30: pasa de largo por (30,10), que tiene una flor, y frena en (30,20), que tiene solo papeles. Informa 30 y 20.
