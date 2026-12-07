---
titulo: "Ingreso 2025, tema 2: condiciones y cuadrado de lado 10"
eyebrow: "Examen · Ingreso 2025 · tema 2"
resumen: "Cinco preguntas de opción múltiple: avanzar sin caerse, seguir un código que termina fuera de la ciudad, De Morgan, cortar un recorrido y contar esquinas vacías en un cuadrado."
orden: 5.5
escenario_ciudad:
  - { av: 1, ca: 5, flores: 2 }
  - { av: 5, ca: 11, papeles: 1 }
  - { av: 11, ca: 6, flores: 1, papeles: 3 }
---

# Ingreso 2025, tema 2: condiciones y cuadrado de lado 10

## Enunciado

Introducción a la Informática, Ingreso 2025, tema 2. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina` (y `HFELB` / `HPELB`, de `HayFlorEnLaBolsa` / `HayPapelEnLaBolsa`).

### 1. Indique la opción correcta para que el robot avance si la esquina no tiene flor o no tiene papel. El robot no debe caerse de la ciudad. Tenga en cuenta que el robot se encuentra orientado hacia arriba.

**A:**

```rinfo
si ~(HFELE | HPELE) | (PosCa < 100)
  mover
```

**B:**

```rinfo
si (~HFELE & ~HPELE) & (PosCa < 100)
  mover
```

**C:**

```rinfo
si ~(HFELE & HPELE) & (PosCa < 100)
  mover
```

**D:**

```rinfo
si (~HFELE | ~HPELE) & (PosCa < 100)
  mover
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
    derecha
  mientras (~HPELE & HFELE)
    mover
fin
```

- **A:** El robot se detiene en (1,100)
- **B:** El robot se detiene en (2,98)
- **C:** El robot se detiene en (1,98)
- **D:** El robot se detiene en (1,99)
- **E:** El robot se detiene en (51,98)
- **F:** El robot se cae de la ciudad

### 3. Indique cuál es la condición equivalente a `~(~HFELB & ~HPELB)`.

- **A:** `(~HFELB | HPELB)`
- **B:** `~(~HFELB | HPELB)`
- **C:** `(HFELB | ~HPELB)`

### 4. Indique la opción correcta. El robot debe recorrer la avenida 1 hasta encontrar una esquina con flor y sin papel, que puede no existir.

**A:**

```rinfo
robot robot1
comenzar
  mientras ~(HFELE & ~HPELE) & (PosCa < 99)
    mover
fin
```

**B:**

```rinfo
robot robot1
comenzar
  mientras (~HFELE | HPELE) & (PosCa < 100)
    mover
fin
```

**C:**

```rinfo
robot robot1
comenzar
  mientras ~(HFELE & ~HPELE) & (PosCa < 100)
    mover
fin
```

- **D:** A y C son correctas
- **E:** B y C son correctas
- **F:** Ninguna es correcta

### 5. Indique la opción correcta. El robot debe realizar un cuadrado de lado 10. Al finalizar cada lado debe informar la cantidad de esquinas vacías. Al finalizar el recorrido completo, informar el total de esquinas vacías.

**A:**

```rinfo
robot robot1
variables
  canTot: numero
  canLa: numero
comenzar
  canTot := 0
  canLa := 0
  repetir 4
    repetir 10
      si (~HPELE & ~HFELE)
        canLa := canLa + 1
      mover
    Informar(canLa)
    canTot := canTot + 1
    derecha
  Informar(canTot)
fin
```

**B:**

```rinfo
robot robot1
variables
  canTot: numero
  canLa: numero
comenzar
  canTot := 0
  repetir 4
    canLa := 0
    repetir 10
      si (~HPELE & ~HFELE)
        canLa := canLa + 1
      mover
    Informar(canLa)
    canTot := canTot + canLa
    derecha
  Informar(canTot)
fin
```

**C:**

```rinfo
robot robot1
variables
  canTot: numero
  canLa: numero
comenzar
  canLa := 0
  repetir 4
    canTot := 0
    repetir 10
      si (HPELE & HFELE)
        canLa := canLa + 1
      mover
    Informar(canLa)
    canTot := canTot + canLa
    derecha
  Informar(canTot)
fin
```

**D:**

```rinfo
robot robot1
variables
  canTot: numero
  canLa: numero
comenzar
  canTot := 0
  repetir 4
    canLa := 0
    repetir 10
      si (~HPELE & ~HFELE)
        canLa := canLa + 1
        canTot := canTot + 1
      mover
    Informar(canLa)
    derecha
  Informar(canTot)
fin
```

- **E:** A y B son correctas
- **F:** B y C son correctas
- **G:** C y D son correctas
- **H:** Ninguna es correcta

## Solución

**Respuestas:** 1 C/D · 2 F · 3 C · 4 E · 5 B/D.

Ojo: en las preguntas 1, 3 y 5 la respuesta correcta no aparece entre las combinaciones tal como quedaron transcriptas. Cada explicación dice cuál es la correcta de verdad.

**1, opción C o D.** "No tiene flor o no tiene papel" se escribe tal cual: `~HFELE | ~HPELE`, que es la D. La C es lo mismo por De Morgan: `~(HFELE & HPELE)` es `~HFELE | ~HPELE`. Las dos se unen con `&` a `PosCa < 100`, que es lo que evita que el robot, mirando hacia arriba, se caiga desde la calle 100. La respuesta sería "C y D son correctas", pero esa combinación no está entre la E y la H transcriptas (son las mismas del tema 1, así que probablemente la transcripción las copió). La A une con `|` y además pide la esquina vacía: en la calle 100, con una esquina vacía, mueve y se cae. La B pide "sin flor **y** sin papel": una esquina con solo flores no cumple y el robot no avanza.

**2, opción F: el robot se cae de la ciudad.** Hay que seguir la orientación paso a paso:

- `Pos(1,100)` no cambia la orientación: el robot sigue mirando hacia arriba.
- Dos `derecha`: queda mirando hacia abajo. Dos `mover`: baja a (1,98).
- En (1,98) no hay papel, así que entra al `si` y gira **una** vez: desde abajo, `derecha` lo deja mirando hacia la izquierda.
- El `mientras` pide sin papel y con flor. (1,98) cumple, así que intenta mover hacia la izquierda desde la avenida 1: no hay avenida 0 y el robot se cae.

La diferencia con el tema 1 es justamente el giro: ahí eran tres `derecha` (mirando a la derecha) y frenaba en (2,98). La (2,98) es la trampa de quien copia el razonamiento del otro tema, y la (51,98) la de quien cree que el robot va a buscar la flor de (50,98).

**3, opción C.** Por De Morgan, `~(~HFELB & ~HPELB)` es `~~HFELB | ~~HPELB`, y las dobles negaciones se van: `HFELB | HPELB` ("tiene flor o papel en la bolsa"). Tal como quedó transcripta, ninguna de las tres opciones es eso: a la A le sobra la negación de `HFELB`, a la C le sobra la de `HPELB`, y la B, por De Morgan, es `HFELB & ~HPELB`. Lo más probable es que el examen pregunte por `~(~HFELB & HPELB)`: su equivalente es `HFELB | ~HPELB`, que es la C. Lo que hay que llevarse es la regla: negar un "y" da un "o" con cada parte negada.

**4, opción E (B y C).** "Hasta encontrar una esquina con flor y sin papel" es "mientras **no** sea así": `~(HFELE & ~HPELE)`, que es la C. Por De Morgan da `~HFELE | HPELE`, que es la B. Como la esquina puede no existir, las dos frenan además en la calle 100 con `PosCa < 100`. La A frena en la calle 99: si la esquina buscada es la (1,100), nunca la mira.

**5, opción B o D.** Un cuadrado de lado 10 son 4 lados de 10 cuadras: en cada uno se mira la esquina antes de cada `mover`, y la última esquina de un lado es la primera del siguiente, así que se miran las 40 una sola vez. La B pone `canLa` en 0 al empezar cada lado, informa y suma lo del lado al total. La D hace lo mismo de otra forma: suma 1 a los dos contadores en cada esquina vacía. Las dos informan lo mismo, así que la respuesta sería "B y D son correctas", que no está entre la E y la H. La A no reinicia `canLa` (cada lado informa lo acumulado) y suma 1 al total en vez de lo del lado. La C cuenta las esquinas que tienen las dos cosas, no las vacías, y pone el total en 0 en cada lado.

Para comprobar la 5, este es el programa de la B con una ciudad de prueba: una esquina con flores en el primer lado, (1,5), una con papel en el segundo, (5,11), y una con las dos cosas en el tercero, (11,6). Informa 9, 9, 9, 10 y en total 37.

```rinfo
programa Ingreso2025Tema2Pregunta5
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    canTot: numero
    canLa: numero
  comenzar
    canTot := 0
    repetir 4
      canLa := 0
      repetir 10
        si ~(HayPapelEnLaEsquina) & ~(HayFlorEnLaEsquina)
          canLa := canLa + 1
        mover
      Informar(canLa)
      canTot := canTot + canLa
      derecha
    Informar(canTot)
  fin
variables
  R-info: robot1
comenzar
  AsignarArea(R-info,ciudad)
  Iniciar(R-info,1,1)
fin
```
