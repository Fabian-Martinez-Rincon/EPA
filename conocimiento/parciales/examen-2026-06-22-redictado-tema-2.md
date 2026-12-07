---
titulo: "Redictado 22/06/2026, tema 2: escalera y avenida 26"
eyebrow: "Examen · Primer redictado · 22/06/2026"
resumen: "Cinco preguntas de opción múltiple y un programa: escalera de 6 escalones contando esquinas con solo papeles, y después la avenida 26."
orden: 6
escenario_ciudad:
  - { av: 1, ca: 3, papeles: 2 }
  - { av: 3, ca: 5, flores: 1, papeles: 1 }
  - { av: 5, ca: 7, papeles: 4 }
  - { av: 10, ca: 9, papeles: 2 }
  - { av: 25, ca: 25, papeles: 1 }
  - { av: 26, ca: 10, papeles: 1 }
  - { av: 26, ca: 20, flores: 1, papeles: 3 }
  - { av: 26, ca: 30, papeles: 2 }
  - { av: 26, ca: 40, papeles: 5 }
---

# Redictado 22/06/2026, tema 2: escalera y avenida 26

## Enunciado

Introducción a la Informática, primer redictado, tema 2. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina`; `HFELB` y `HPELB`, de `HayFlorEnLaBolsa` y `HayPapelEnLaBolsa`.

### 1. Indique la opción correcta para que el robot intente dejar una flor si la esquina no tiene ninguna.

**A:**

```rinfo
si (~HFELE & ~(~HFELB))
  depositarFlor
```

**B:**

```rinfo
si ~(HFELE | ~HFELB)
  depositarFlor
```

**C:**

```rinfo
si ~(HFELE & ~HFELB)
  depositarFlor
```

**D:**

```rinfo
si (~HFELE | HFELB)
  depositarFlor
```

- **E:** A y C son correctas
- **F:** B y D son correctas
- **G:** A y B son correctas
- **H:** C y D son correctas

### 2. Dado el siguiente código, indique qué hace el robot en la ciudad configurada como se indica.

- La esquina (1,3) tiene 3 papeles y 2 flores.
- La esquina (1,4) tiene 2 papeles y 4 flores.
- La esquina (1,7) tiene 0 papeles y 3 flores.
- La esquina (1,10) tiene 1 papel y 0 flores.
- El resto de las esquinas están vacías.

El robot inicia en la esquina (1,1) orientado hacia arriba.

```rinfo
robot robot1
comenzar
  mientras ~(HFELE & ~HPELE)
    repetir 3
      mover
fin
```

- **A:** El robot se detiene en (1,1)
- **B:** El robot se detiene en (1,3)
- **C:** El robot se detiene en (1,4)
- **D:** El robot se detiene en (1,7)
- **E:** El robot se detiene en (1,10)
- **F:** El robot se cae de la ciudad

### 3. Indique cuál es la condición equivalente a `(HFELB | ~(PosCa < 100))`.

- **A:** `(~(~HFELB) | (PosCa = 100))`
- **B:** `~(~HFELB & (PosCa > 100))`
- **C:** `~(~HFELB | (PosCa < 100))`

### 4. Indique la solución correcta más adecuada. El robot debe recorrer la avenida 1 buscando una esquina que tenga solamente flores (seguro existe). Al finalizar, debe informar en qué calle la encontró.

**A:**

```rinfo
robot robot1
comenzar
  mientras (PosCa <= 100)
    si (HFELE & ~HPELE)
      Informar(PosCa)
    sino
      mover
fin
```

**B:**

```rinfo
robot robot1
variables
  encontrada: boolean
comenzar
  encontrada := (HFELE & ~HPELE)
  mientras (~encontrada)
    mover
  Informar(PosCa)
fin
```

**C:**

```rinfo
robot robot1
comenzar
  repetir 99
    si (HFELE & ~HPELE)
      Informar(PosCa)
    sino
      mover
fin
```

**D:**

```rinfo
robot robot1
comenzar
  mientras ((HFELE & HPELE) | ~HFELE)
    mover
  Informar(PosCa)
fin
```

- **E:** A y B son correctas
- **F:** A y C son correctas
- **G:** B y D son correctas
- **H:** Ninguna es correcta

### 5. Indique la opción correcta. El robot debe recorrer el perímetro de la ciudad informando la cantidad de papeles de cada lado. No debe modificar las esquinas.

**A:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  repetir 4
    pap := 0
    repetir 99
      mientras (HPELE)
        tomarPapel
        pap := pap + 1
      repetir pap
        depositarPapel
      mover
    Informar(pap)
    derecha
fin
```

**B:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  repetir 4
    pap := 0
    repetir 99
      mientras (HPELE)
        tomarPapel
        pap := pap + 1
        depositarPapel
      mover
    Informar(pap)
    derecha
fin
```

**C:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  repetir 4
    pap := 0
    repetir 99
      mientras (HPELE)
        tomarPapel
        pap := pap + 1
      mientras (HPELB)
        depositarPapel
      mover
    Informar(pap)
    derecha
fin
```

**D:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  repetir 4
    mientras (PosCa < 100) & (PosAv < 100)
      pap := 0
      mientras (HPELE)
        tomarPapel
        pap := pap + 1
      repetir pap
        depositarPapel
      mover
    Informar(pap)
    derecha
fin
```

- **E:** Ninguna es correcta
- **F:** B y C son correctas
- **G:** A y D son correctas
- **H:** A y C son correctas

### 6. Desarrollo de programa

Programe al robot para que recorra una escalera de 6 escalones de 4x4 cuadras iniciada en (1,1). Al finalizar la escalera, debe informar la cantidad de esquinas que tenían solamente papeles en ese recorrido. Luego debe recorrer la avenida 26 hasta encontrar una esquina que tenga al menos 2 papeles y ninguna flor. No modificar las esquinas.

## Solución

**Respuestas:** 1 G · 2 D · 3 A · 4 D · 5 C.

**1, opción G (A y B).** Para dejar una flor hacen falta dos cosas: que la esquina no tenga (`~HFELE`) y tener una en la bolsa (`HFELB`), unidas con `&`. La A lo escribe así, con una doble negación que se va: `~(~HFELB)` es `HFELB`. La B es lo mismo por De Morgan: `~(HFELE | ~HFELB)` es `~HFELE & HFELB`. La C, por De Morgan, es `~HFELE | HFELB`, y la D es exactamente eso: con `|` el robot intenta dejar una flor en una esquina que ya tiene flores (si tiene en la bolsa) o sin tener ninguna en la bolsa (si la esquina está vacía), y ahí el programa se corta con error.

**2, opción D: se detiene en (1,7).** El `mientras` sigue mientras la esquina **no** tenga solo flores. (1,1) está vacía: entra y mueve 3, a (1,4). (1,4) tiene flores y papeles: no es "solo flores", entra y mueve 3, a (1,7). (1,7) tiene solo flores: corta. La condición se mira cada 3 cuadras, así que (1,3) nunca se revisa: está para tentar a quien cree que mira todas las esquinas.

**3, opción A.** `~(PosCa < 100)` es `PosCa >= 100`, y como la calle no pasa de 100, dentro de la ciudad es lo mismo que `PosCa = 100`. La doble negación de la A se va (`~(~HFELB)` es `HFELB`), así que la A dice `HFELB | (PosCa = 100)`: la misma condición. La B, por De Morgan, es `HFELB | (PosCa <= 100)`, que dentro de la ciudad es siempre verdadera. La C, por De Morgan, es `HFELB & (PosCa >= 100)`: pide las dos cosas a la vez.

**4, opción D.** La D sigue caminando mientras la esquina tenga las dos cosas o no tenga flor, o sea mientras **no** tenga solo flores: por De Morgan, `(HFELE & HPELE) | ~HFELE` es `~(HFELE & ~HPELE)`. Frena justo en la buscada e informa la calle una vez. Como seguro existe, no hace falta cuidar la calle 100. Las otras fallan así: la A, al encontrar la esquina, informa y no mueve, así que la condición sigue igual y el robot informa para siempre. La B calcula `encontrada` una sola vez, antes del `mientras`, y nunca la actualiza: si (1,1) no es la buscada, el robot camina hasta caerse. La C informa la misma calle en cada vuelta que le queda al `repetir 99`, no una sola vez.

**5, opción C.** Para no modificar la esquina hay que devolver exactamente lo que se tomó en **esa** esquina. La C junta contando y después vacía la bolsa (`HPELB` es "hay papel en la bolsa"): devuelve todo lo de esa esquina, y `pap` sigue sumando por lado. La A deposita `pap`, que es el acumulado del lado: desde la segunda esquina con papeles intenta dejar más de los que tiene en la bolsa. La B toma y devuelve el mismo papel adentro del `mientras`: la esquina siempre tiene papel y el ciclo no termina. La D pone `pap` en 0 en cada esquina (informa solo la última) y en el segundo lado ya está en la calle 100, así que el `mientras` no entra. Cada lado mira 99 esquinas: la esquina 100 de un lado es la primera del siguiente, así que se cuentan todas una vez.

**6.** Lo que hay que sacar del enunciado antes de escribir:

- **Un escalón de 4x4** es subir 4 cuadras, girar a la derecha, avanzar 4 y volver a mirar hacia arriba (tres `derecha`). Seis escalones desde (1,1) terminan en (25,25).
- **Hay que mirar todas las esquinas de la escalera**: antes de cada `mover`, y la última, (25,25), al terminar. "Solo papeles" es papel y no flor; para saberlo alcanzan las dos preguntas, sin tocar nada.
- **En la avenida 26 hace falta contar papeles**: "al menos 2" no se sabe sin tomarlos. Se toman contando y se devuelven todos, así la esquina queda como estaba. Como no dice que la esquina seguro exista, el `mientras` también frena en la calle 100.
- **Al llegar a (25,25) el robot mira hacia arriba** (el último escalón termina girando), y `Pos(26,1)` no cambia la orientación: sube por la avenida 26 sin girar.
- **Todo va en el cuerpo del robot**, sin procesos: en Introducción a la Informática no se ven procesos ni parámetros. Por eso la pregunta por la esquina se escribe dos veces en cada escalón y el conteo de papeles, dos veces en la avenida.

```rinfo
programa Redictado2026Tema2
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    cant: numero
    pap: numero
  comenzar
    cant := 0
    repetir 6
      repetir 4
        si HayPapelEnLaEsquina & ~(HayFlorEnLaEsquina)
          cant := cant + 1
        mover
      derecha
      repetir 4
        si HayPapelEnLaEsquina & ~(HayFlorEnLaEsquina)
          cant := cant + 1
        mover
      repetir 3
        derecha
    si HayPapelEnLaEsquina & ~(HayFlorEnLaEsquina)
      cant := cant + 1
    Informar(cant)
    Pos(26,1)
    pap := 0
    mientras HayPapelEnLaEsquina
      tomarPapel
      pap := pap + 1
    repetir pap
      depositarPapel
    mientras ~((pap >= 2) & ~(HayFlorEnLaEsquina)) & (PosCa < 100)
      mover
      pap := 0
      mientras HayPapelEnLaEsquina
        tomarPapel
        pap := pap + 1
      repetir pap
        depositarPapel
  fin
variables
  R-info: robot1
comenzar
  AsignarArea(R-info,ciudad)
  Iniciar(R-info,1,1)
fin
```

Lo que mira quien corrige:

- La pregunta por la esquina va **antes** de cada `mover` y una vez más al final: si se mira después de mover, (1,1) queda afuera; si no se mira al final, se pierde (25,25).
- En la avenida, `pap` vuelve a 0 en **cada** esquina antes de contar, y `repetir pap` devuelve justo lo que se tomó en esa esquina. La primera esquina, (26,1), se cuenta antes del `mientras`.
- Errores típicos: contar esquinas con papel sin mirar las flores (no es "solamente papeles"), tomar los papeles de la escalera para contarlos y no devolverlos, no volver `pap` a 0 (sumaría los papeles de todas las esquinas) y olvidarse de `PosCa < 100` en la avenida 26.

Con la ciudad de prueba hay solo papeles en (1,3), (5,7) y (25,25): el robot informa 3. (3,5) tiene también una flor y (10,9) queda fuera de la escalera. En la avenida 26 pasa de largo por la calle 10 (un solo papel) y por la 20 (tiene flor), y frena en (26,30), con 2 papeles. Todas las esquinas quedan como estaban.
