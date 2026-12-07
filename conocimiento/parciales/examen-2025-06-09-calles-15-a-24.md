---
titulo: "Examen 09/06/2025: lógica y calles 15 a 24"
eyebrow: "Examen · 09/06/2025"
resumen: "Cinco preguntas de opción múltiple sobre condiciones y recorridos, y un programa que cuenta esquinas vacías en 10 calles."
orden: 4
---

# Examen 09/06/2025: lógica y calles 15 a 24

## Enunciado

Introducción a la Informática, Ingreso 2025. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina` (y `HFELB` / `HPELB`, de `HayFlorEnLaBolsa` / `HayPapelEnLaBolsa`).

### 1. Indique la opción correcta para incrementar un contador si la esquina tiene flor o no tiene papel.

**A:**

```rinfo
si ~(HFELE & HPELE)
  cont := cont + 1
```

**B:**

```rinfo
si (~HFELE & HPELE)
  cont := cont + 1
```

**C:**

```rinfo
si (HFELE | ~HPELE)
  cont := cont + 1
```

**D:**

```rinfo
si ~(HFELE | ~HPELE)
  cont := cont + 1
```

- **E:** B y C son correctas
- **F:** A y C son correctas
- **G:** B y D son correctas
- **H:** A y B son correctas

### 2. Dado el siguiente código, indique qué hace el robot en la ciudad configurada como se indica.

- La esquina (1,2) tiene 3 papeles y 2 flores.
- La esquina (1,5) tiene 1 papel y 0 flores.
- La esquina (1,7) tiene 1 papel y 2 flores.
- El resto de las esquinas están vacías.

El robot inicia en la esquina (1,1) orientado hacia arriba.

```rinfo
robot robot1
comenzar
  mientras (HFELE | HPELE)
    repetir 2
      mover
fin
```

- **A:** El robot se detiene en (1,1)
- **B:** El robot se detiene en (1,2)
- **C:** El robot se detiene en (1,5)
- **D:** El robot se detiene en (1,6)
- **E:** El robot se detiene en (1,7)
- **F:** El robot se cae de la ciudad

### 3. Indique cuál es la condición equivalente a `~(~HFELB & ~HPELB)`.

- **A:** `~(HFELB | HPELB)`
- **B:** `(HFELB | HPELB)`
- **C:** `~(~HFELB | ~HPELB)`

### 4. Indique la opción correcta. El robot debe recorrer la avenida 1 hasta encontrar una esquina vacía que seguro existe. Durante el recorrido debe juntar todas las flores que encuentre.

**A:**

```rinfo
robot robot1
comenzar
  mientras ~(HFELE & HPELE)
    mientras (HFELE)
      tomarFlor
    mover
fin
```

**B:**

```rinfo
robot robot1
comenzar
  mientras (HFELE | HPELE)
    mover
    mientras (HFELE)
      tomarFlor
fin
```

**C:**

```rinfo
robot robot1
comenzar
  mientras (HFELE | HPELE)
    mientras (HFELE)
      tomarFlor
    mover
fin
```

**D:**

```rinfo
robot robot1
comenzar
  mientras ~(HFELE | HPELE)
    mover
    mientras (HFELE)
      tomarFlor
fin
```

- **E:** A y B son correctas
- **F:** A y C son correctas
- **G:** B y C son correctas
- **H:** Ninguna es correcta

### 5. Indique la opción correcta. El robot debe recorrer las primeras 3 avenidas pares juntando todos los papeles. Al finalizar las 3 avenidas debe informar la cantidad total de papeles recogidos.

**A:**

```rinfo
robot robot1
variables
  papTot: numero
comenzar
  Pos(2,1)
  repetir 3
    repetir 99
      papTot := 0
      mientras (HPELE)
        papTot := papTot + 1
        tomarPapel
      mover
    papTot := 0
    mientras (HPELE)
      papTot := papTot + 1
      tomarPapel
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
  Pos(2,1)
  papTot := 0
  repetir 3
    repetir 99
      mientras (HPELE)
        papTot := papTot + 1
        tomarPapel
      mover
    mientras (HPELE)
      papTot := papTot + 1
      tomarPapel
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
  Pos(2,1)
  papTot := 0
  repetir 3
    mientras (HPELE)
      papTot := papTot + 1
      tomarPapel
    repetir 99
      mientras (HPELE)
        papTot := papTot + 1
        tomarPapel
      mover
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
  Pos(2,1)
  papTot := 0
  repetir 3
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

- **E:** A y C son correctas
- **F:** B y C son correctas
- **G:** B y D son correctas
- **H:** Ninguna es correcta

### 6. Desarrollo de programa

Realice un programa para que el robot recorra 10 calles, comenzando en la calle 15, luego la calle 16, etc. Cada calle debe recorrerse hasta encontrar una esquina que contenga solo papeles o una esquina que contenga solo flores (seguro existe). Al finalizar debe informar la cantidad de esquinas vacías que encontró en el recorrido. No debe modificarse el contenido de las esquinas.

## Solución

**Respuestas:** 1 C · 2 A · 3 B · 4 C · 5 G.

**1, opción C.** "Tiene flor o no tiene papel" se escribe tal cual: `HFELE | ~HPELE`. La A, por De Morgan, es `~HFELE | ~HPELE` ("le falta algo"): con flor y papel da falso y tendría que contar. La B pide "sin flor y con papel", justo al revés. La D, por De Morgan, es `~HFELE & HPELE`, o sea lo mismo que la B. Por eso la G ("B y D") es una trampa: son iguales entre sí, pero las dos están mal.

**2, opción A.** La condición se mira en (1,1), que está vacía, así que el `mientras` no entra ni una vez y el robot no se mueve. Las esquinas cargadas de más arriba están para despistar: el robot nunca llega a mirarlas.

**3, opción B.** De Morgan: negar un "y" es un "o" con cada parte negada, `~~HFELB | ~~HPELB`, y la doble negación se va: `HFELB | HPELB`. Se lee "tiene flor o papel en la bolsa", que es justo lo contrario de "no tiene ninguna de las dos".

**4, opción C.** "Hasta encontrar una esquina vacía" es "mientras haya flor o papel": `HFELE | HPELE`. Eso descarta la A (sigue mientras no haya las dos cosas) y la D (sigue *mientras esté vacía*). La B tiene la condición bien pero el orden mal, con dos fallas: no junta las flores de (1,1), y como la condición se vuelve a mirar *después* de tomar las flores, una esquina que solo tenía flores queda vacía y el robot frena ahí, antes de la esquina vacía de verdad. La C mira la esquina antes de tocarla, junta y recién después mueve.

**5, opción G (B y D).** Una avenida tiene 100 esquinas y 99 movimientos: hay que juntar en las 100. La B junta en la esquina, mueve, 99 veces (esquinas 1 a 99) y después junta en la 100. La D junta en la 1 y después mueve y junta 99 veces (esquinas 2 a 100). La C junta dos veces en la esquina 1, mueve hasta la 100 y nunca junta ahí. La A pone el contador en 0 adentro de los ciclos, así que informa solo lo de la última esquina. En las dos correctas `papTot` se pone en 0 una sola vez, antes de las 3 avenidas.

**6.** Lo que hay que sacar del enunciado antes de escribir:

- **Las calles son 15 a 24**: `repetir 10` con una variable que empieza en 15 y sube de a 1. Cada calle se arranca en la avenida 1, mirando a la derecha.
- **Hasta dónde camina**: hasta una esquina con solo flores (`flor y no papel`) o con solo papeles (`papel y no flor`). El `mientras` sigue mientras **no** se cumpla eso. Como seguro existe, no hace falta cuidar la avenida 100.
- **No se modifica la esquina**: no se toma nada. Para saber si está vacía alcanzan las dos preguntas, sin contar flores ni papeles.
- **Las vacías son del recorrido entero**: el contador se pone en 0 una sola vez, antes de las 10 calles, y se informa una sola vez al final.
- **Todo va en el cuerpo del robot**, sin procesos: en Introducción a la Informática no se ven procesos ni parámetros.

```rinfo
programa Examen2025CallesQuinceAVeinticuatro
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    calle: numero
    vacias: numero
  comenzar
    derecha
    vacias := 0
    calle := 15
    repetir 10
      Pos(1, calle)
      mientras ~((HayFlorEnLaEsquina & ~(HayPapelEnLaEsquina)) | (HayPapelEnLaEsquina & ~(HayFlorEnLaEsquina)))
        si ~(HayFlorEnLaEsquina) & ~(HayPapelEnLaEsquina)
          vacias := vacias + 1
        mover
      calle := calle + 1
    Informar(vacias)
  fin
variables
  R-info: robot1
comenzar
  AsignarArea(R-info,ciudad)
  Iniciar(R-info,1,1)
fin
```

Lo que mira quien corrige:

- Una esquina con flores **y** papeles no corta el recorrido (no es "solo" ninguna de las dos) y tampoco es vacía: se pasa de largo sin contarla.
- La esquina donde frena nunca está vacía, así que contar antes de `mover` adentro del `mientras` cubre todas las esquinas que hay que mirar, incluida la avenida 1.
- `vacias` se pone en 0 una vez, antes del `repetir 10`, no adentro: si se reiniciara por calle, se informaría solo lo de la calle 24.
- Errores típicos: tomar las flores o papeles para "ver" la esquina (el enunciado lo prohíbe), y escribir la condición de corte como `HayFlorEnLaEsquina | HayPapelEnLaEsquina`, que también frena en una esquina con las dos cosas.

Con la ciudad de prueba, en las calles 15 a 23 la avenida 2 tiene una flor y un papel (no corta ni cuenta) y la avenida 5 tiene solo flores o solo papeles (corta): las vacías de cada una son las avenidas 1, 3 y 4. La calle 24 ya tiene solo papeles en la avenida 1 y no suma ninguna. El robot informa 27.
