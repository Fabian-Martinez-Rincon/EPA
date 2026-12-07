---
titulo: "Examen 25/02/2026, tema 1: condiciones y recorridos"
eyebrow: "Examen · 25/02/2026"
resumen: "Cinco preguntas de opción múltiple: condiciones con De Morgan, seguir un código, cortar un recorrido y contar esquinas vacías por calle."
orden: 5
escenario_ciudad:
  - { av: 1, ca: 100, flores: 2, papeles: 3 }
  - { av: 1, ca: 99, papeles: 1 }
  - { av: 1, ca: 98, flores: 2 }
  - { av: 1, ca: 50, flores: 2 }
  - { av: 50, ca: 98, flores: 2 }
---

# Examen 25/02/2026, tema 1: condiciones y recorridos

## Enunciado

Introducción a la Informática, Ingreso 2025, tema 1. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina` (y `HFELB` / `HPELB`, de `HayFlorEnLaBolsa` / `HayPapelEnLaBolsa`).

### 1. Indique la opción correcta para que el robot incremente la variable `cont` si la esquina en la que se encuentra no está vacía y la calle es menor a 50.

**A:**

```rinfo
si ~(~HFELE | ~HPELE) | (PosCa < 51)
  cont := cont + 1
```

**B:**

```rinfo
si ~(~HFELE & ~HPELE) & (PosCa < 50)
  cont := cont + 1
```

**C:**

```rinfo
si (HFELE | HPELE) & (PosCa < 50)
  cont := cont + 1
```

**D:**

```rinfo
si (~HFELE | ~HPELE) & (PosCa < 50)
  cont := cont + 1
```

- **E:** B y C son correctas
- **F:** A y C son correctas
- **G:** B y D son correctas
- **H:** A y B son correctas

### 2. Dado el siguiente código, indique qué hace el robot en la ciudad configurada como se indica.

- La esquina (1,100) tiene 3 papeles y 2 flores.
- La esquina (1,99) tiene 1 papel y 0 flores.
- La esquina (1,98) tiene 0 papeles y 2 flores.
- La esquina (1,50) tiene 0 papeles y 2 flores.
- La esquina (50,98) tiene 0 papeles y 2 flores.
- El resto de las esquinas están vacías.

```rinfo
robot robot1
comenzar
  Pos(1,100)
  repetir 2
    derecha
  repetir 2
    mover
  si (~HPELE)
    repetir 3
      derecha
  mientras (~HPELE & HFELE)
    mover
fin
```

- **A:** El robot se detiene en (1,100)
- **B:** El robot se detiene en (1,99)
- **C:** El robot se detiene en (1,98)
- **D:** El robot se detiene en (2,98)
- **E:** El robot se detiene en (3,98)
- **F:** El robot se cae de la ciudad

### 3. Indique cuál es la condición equivalente a `~(HFELB | ~HPELB)`.

- **A:** `(~HFELB | HPELB)`
- **B:** `~(~HFELB & HPELB)`
- **C:** `(~HFELB & HPELB)`

### 4. Indique la opción correcta. El robot debe recorrer la avenida 1 hasta encontrar una esquina con flor o sin papel, que puede no existir.

**A:**

```rinfo
robot robot1
comenzar
  mientras (HFELE | ~HPELE) & (PosCa < 100)
    mover
fin
```

**B:**

```rinfo
robot robot1
comenzar
  mientras ~(HFELE | ~HPELE) & (PosCa < 100)
    mover
fin
```

**C:**

```rinfo
robot robot1
comenzar
  mientras (~HFELE & HPELE) & (PosCa < 100)
    mover
fin
```

- **D:** A y B son correctas
- **E:** B y C son correctas
- **F:** Ninguna es correcta

### 5. Indique la opción correcta. El robot debe recorrer las 4 primeras calles impares. Al finalizar cada calle debe informar la cantidad de esquinas vacías. Al finalizar el recorrido completo, informar el total de esquinas vacías.

**A:**

```rinfo
robot robot1
variables
  canTot: numero
  canCa: numero
comenzar
  canTot := 0
  canCa := 0
  repetir 4
    repetir 99
      si (~HPELE & ~HFELE)
        canCa := canCa + 1
      mover
    Informar(canCa)
    canTot := canTot + 1
    Pos(1, PosCa + 2)
  Informar(canTot)
fin
```

**B:**

```rinfo
robot robot1
variables
  canTot: numero
  canCa: numero
comenzar
  canTot: numero
  canCa: numero
  comenzar
    derecha
    canCa := 0
    repetir 4
      canTot := 0
      repetir 99
        si (HPELE & HFELE)
          canCa := canCa + 1
        mover
      Informar(canCa)
      canTot := canTot + canCa
      Pos(1, PosCa + 2)
    Informar(canTot)
fin
```

**C:**

```rinfo
robot robot1
variables
  canTot: numero
  canCa: numero
comenzar
  derecha
  canTot := 0
  repetir 4
    canCa := 0
    repetir 99
      si (~HPELE & ~HFELE)
        canCa := canCa + 1
      mover
    si (~HPELE & ~HFELE)
      canCa := canCa + 1
    Informar(canCa)
    canTot := canTot + canCa
    Pos(1, PosCa + 2)
  Informar(canTot)
fin
```

**D:**

```rinfo
robot robot1
variables
  canTot: numero
  canCa: numero
comenzar
  derecha
  canTot := 0
  repetir 4
    canCa := 0
    repetir 99
      si (~HPELE & ~HFELE)
        canCa := canCa + 1
      mover
    Informar(canCa)
    canTot := canTot + canCa
    Pos(1, PosCa + 2)
  Informar(canTot)
fin
```

- **E:** A y B son correctas
- **F:** B y C son correctas
- **G:** (la opción quedó cortada en la foto del examen)

## Solución

**Respuestas:** 1 E · 2 D · 3 C · 4 E · 5 C.

**1, opción E (B y C).** "No está vacía" es "tiene flor o papel": `HFELE | HPELE`, y se une con `&` a la calle, porque se piden las dos cosas. La C lo escribe directo. La B es lo mismo por De Morgan: `~(~HFELE & ~HPELE)` es `HFELE | HPELE`. La A une con `|` (y además pregunta por las dos cosas a la vez y toma la calle 50 como menor), así que cuenta cualquier esquina por debajo de la calle 51 aunque esté vacía. La D pide "le falta flor o le falta papel", que es verdadero en una esquina vacía.

**2, opción D: se detiene en (2,98).** Hay que seguir la orientación paso a paso, que es donde está la trampa:

- `Pos(1,100)` no cambia la orientación: el robot sigue mirando hacia arriba.
- Dos `derecha`: queda mirando hacia abajo. Dos `mover`: baja a (1,98).
- En (1,98) no hay papel, así que entra al `si`. Tres `derecha` desde abajo: izquierda, arriba, derecha. Queda mirando hacia la derecha (al este), no hacia abajo.
- El `mientras` va después del `si` (se ejecuta entre o no entre al `si`) y pide sin papel y con flor. (1,98) cumple: mueve a (2,98). (2,98) está vacía: no tiene flor, y corta.

La E, (3,98), es el error de mover una vez de más. La (1,50) y la (50,98) están para tentar a quien cree que el robot sigue bajando o que va a buscar la próxima flor. En la solución, el programa de abajo es este mismo código con dos `Informar` agregados al final para ver dónde quedó el robot. Corrélo en el emulador: informa 2 y 98.

**3, opción C.** De Morgan: negar un "o" da un "y" con cada parte negada: `~HFELB & ~~HPELB`, y la doble negación se va: `~HFELB & HPELB`. La B es justo la negación de la C.

**4, opción E (B y C).** "Hasta encontrar una esquina con flor o sin papel" se escribe "mientras **no** (flor o sin papel)": `~(HFELE | ~HPELE)`, que es la B. Por De Morgan es `~HFELE & HPELE` ("sin flor y con papel"), que es la C. Como la esquina puede no existir, las dos frenan además en la calle 100 con `PosCa < 100`, y así el robot no se cae. La A sigue **mientras** la esquina cumple, que es al revés: frena en la primera esquina sin flor y con papel.

**5, opción C.** Cada calle tiene 100 esquinas y 99 movimientos: hay que mirar las 100. La C mira y mueve 99 veces (esquinas 1 a 99) y después mira la 100. La D se olvida de la última esquina de cada calle. La A no gira a la derecha (recorre una avenida, no una calle), no reinicia `canCa` por calle y suma 1 al total en vez de sumar las vacías de la calle. La B ni siquiera compila: repite la declaración de las variables y abre un segundo `comenzar` adentro del cuerpo. Además cuenta las esquinas que tienen las dos cosas, no las vacías, y pone el total en 0 en cada vuelta. En la C, `canCa` arranca en 0 en cada calle y `canTot` una sola vez, antes de las 4.

```rinfo
programa Examen2026Tema1Pregunta2
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  comenzar
    Pos(1,100)
    repetir 2
      derecha
    repetir 2
      mover
    si ~(HayPapelEnLaEsquina)
      repetir 3
        derecha
    mientras ~(HayPapelEnLaEsquina) & HayFlorEnLaEsquina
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
