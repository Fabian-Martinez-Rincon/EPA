---
titulo: "Simulacro 2: avenida mayor a 50 y calle 20"
eyebrow: "Simulacro · Introducción a la Informática"
resumen: "Otro parcial de práctica con el formato de IAI: condiciones con comparaciones de avenida y su tabla de verdad, giros dentro de un ciclo, dos avenidas juntando papeles y un programa en la calle 20 sin modificar las esquinas."
orden: 11
escenario_ciudad:
  - { av: 3, ca: 20, flores: 1 }
  - { av: 5, ca: 20, flores: 1, papeles: 1 }
  - { av: 6, ca: 20, flores: 2 }
  - { av: 8, ca: 20, papeles: 2 }
  - { av: 9, ca: 20, flores: 1 }
---

# Simulacro 2: avenida mayor a 50 y calle 20

## Enunciado

Simulacro de Introducción a la Informática, con el formato de los parciales. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina` (y `HFELB` / `HPELB`, de `HayFlorEnLaBolsa` / `HayPapelEnLaBolsa`).

### 1. Indique la opción correcta para que el robot tome una flor si la esquina tiene flor y la avenida es mayor a 50.

**A:**

```rinfo
si HFELE & (PosAv > 50)
  tomarFlor
```

**B:**

```rinfo
si ~(~HFELE | (PosAv <= 50))
  tomarFlor
```

**C:**

```rinfo
si (HFELE | (PosAv > 50))
  tomarFlor
```

**D:**

```rinfo
si ~(HFELE & (PosAv <= 50))
  tomarFlor
```

- **E:** A y C son correctas
- **F:** A y B son correctas
- **G:** B y D son correctas
- **H:** Ninguna es correcta

### 2. Dado el siguiente código, indique qué hace el robot en la ciudad configurada como se indica.

- La esquina (1,3) tiene 0 papeles y 1 flor.
- La esquina (1,4) tiene 0 papeles y 2 flores.
- La esquina (4,4) tiene 1 papel y 0 flores.
- La esquina (7,4) tiene 0 papeles y 1 flor.
- El resto de las esquinas están vacías.

El robot inicia en la esquina (1,1) orientado hacia arriba.

```rinfo
robot robot1
comenzar
  repetir 3
    repetir 3
      mover
    si HFELE
      derecha
fin
```

- **A:** El robot se detiene en (1,10)
- **B:** El robot se detiene en (4,4)
- **C:** El robot se detiene en (7,4)
- **D:** El robot se detiene en (1,7)
- **E:** El robot se detiene en (7,1)
- **F:** El robot se cae de la ciudad

### 3. Indique cuál es la condición equivalente a `~(~HFELE | ~HPELE)`.

- **A:** `(~HFELE & ~HPELE)`
- **B:** `(HFELE | HPELE)`
- **C:** `(HFELE & HPELE)`

### 4. Indique la opción correcta. El robot debe recorrer la avenida 1 hasta encontrar una esquina que tenga flor o papel, que seguro existe.

**A:**

```rinfo
robot robot1
comenzar
  mientras ~(HFELE | HPELE)
    mover
fin
```

**B:**

```rinfo
robot robot1
comenzar
  mientras (~HFELE & ~HPELE)
    mover
fin
```

**C:**

```rinfo
robot robot1
comenzar
  mientras (~HFELE | ~HPELE)
    mover
fin
```

**D:**

```rinfo
robot robot1
comenzar
  mientras (HFELE | HPELE)
    mover
fin
```

- **E:** B y D son correctas
- **F:** A y B son correctas
- **G:** A y C son correctas
- **H:** Ninguna es correcta

### 5. Indique la opción correcta. El robot debe recorrer las avenidas 1 y 2 completas juntando todos los papeles. Al finalizar, debe informar la cantidad total de papeles juntados.

**A:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  pap := 0
  repetir 2
    repetir 99
      mientras HPELE
        tomarPapel
        pap := pap + 1
      mover
    mientras HPELE
      tomarPapel
      pap := pap + 1
    Pos(PosAv + 1, 1)
  Informar(pap)
fin
```

**B:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  repetir 2
    pap := 0
    repetir 99
      mientras HPELE
        tomarPapel
        pap := pap + 1
      mover
    mientras HPELE
      tomarPapel
      pap := pap + 1
    Pos(PosAv + 1, 1)
  Informar(pap)
fin
```

**C:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  pap := 0
  repetir 2
    repetir 99
      mientras HPELE
        tomarPapel
        pap := pap + 1
      mover
    mientras HPELE
      tomarPapel
      pap := pap + 1
    Pos(PosAv + 1, PosCa)
  Informar(pap)
fin
```

**D:**

```rinfo
robot robot1
variables
  pap: numero
comenzar
  pap := 0
  repetir 2
    repetir 99
      mientras HPELE
        tomarPapel
        pap := pap + 1
      mover
    Pos(PosAv + 1, 1)
  Informar(pap)
fin
```

- **E:** A y D son correctas
- **F:** B y C son correctas
- **G:** A y B son correctas
- **H:** Ninguna es correcta

### 6. Desarrollo de programa

Programe al robot para que recorra la calle 20, desde la avenida 1, hasta encontrar una esquina con exactamente 2 papeles, que seguro existe. Al finalizar, debe informar en qué avenida se detuvo y cuántas de las esquinas que recorrió antes de detenerse tenían flor. No modificar las esquinas.

## Solución

**Respuestas:** 1 F · 2 C · 3 C · 4 F · 5 A.

**1, opción F (A y B).** "Tiene flor y la avenida es mayor a 50" se escribe tal cual: `HFELE & (PosAv > 50)`, que es la A. La B es lo mismo por De Morgan: `~(~HFELE | (PosAv <= 50))` es `HFELE & ~(PosAv <= 50)`, y "no menor o igual a 50" es "mayor a 50". La C une con `|`: intenta tomar una flor en cualquier avenida mayor a 50, aunque la esquina no tenga, y el programa se corta con error. La D es "no (flor y avenida hasta 50)": también intenta tomar en esquinas sin flor. En la tabla de verdad la avenida se prueba en 49, 50 y 51, alrededor del 50 de la consigna.

**2, opción C: se detiene en (7,4).** El `si` se mira cada 3 cuadras, no en cada esquina:

- Primera vuelta: tres `mover` lo llevan a (1,4). Tiene flor: gira y queda mirando a la derecha.
- Segunda vuelta: tres `mover` lo llevan a (4,4). Tiene papel pero no flor: no gira.
- Tercera vuelta: tres `mover` lo llevan a (7,4). Tiene flor: gira (queda mirando hacia abajo), pero el `repetir` ya terminó.

La (1,3) está para tentar a quien cree que el robot mira todas las esquinas, y la (1,10) es la de quien no ve el giro en (1,4).

**3, opción C.** De Morgan: negar un "o" da un "y" con cada parte negada: `~~HFELE & ~~HPELE`, y las dobles negaciones se van: `HFELE & HPELE`. La A es "ni flor ni papel" (se olvida de que la negación de afuera también se aplica a los `~` de adentro) y la B deja el `|` como estaba: De Morgan siempre cambia el operador (el "o" de adentro pasa a ser "y").

**4, opción F (A y B).** "Hasta encontrar una esquina con flor o papel" es "mientras **no** tenga ninguna de las dos": `~(HFELE | HPELE)`, que es la A. Por De Morgan da `~HFELE & ~HPELE`, que es la B. Como seguro existe, no hace falta cuidar la calle 100. La C sigue mientras le falte algo, así que pasa de largo por una esquina que tiene solo flores. La D es al revés: sigue mientras la esquina tenga algo.

**5, opción A.** Una avenida tiene 100 esquinas y 99 movimientos. La A junta en las 99 primeras antes de cada `mover`, junta en la 100 después del `repetir 99`, y pasa a la avenida siguiente empezando de nuevo en la calle 1. `pap` arranca en 0 una sola vez. Las otras fallan así:

- La B pone `pap` en 0 al empezar cada avenida: informa solo los papeles de la avenida 2.
- La C pasa a (2,100) en vez de (2,1): el robot está mirando hacia arriba y en el primer `mover` se cae.
- La D nunca junta en la calle 100 de cada avenida.

**6.** Lo que hay que sacar del enunciado antes de escribir:

- **"Exactamente 2 papeles" obliga a contar**: se toman contando y se devuelven todos, así la esquina queda como estaba.
- **Para recorrer la calle hay que mirar a la derecha**: un `derecha` al principio. `Pos` no cambia la orientación.
- **Seguro existe**: no hace falta cuidar la avenida 100.
- **Las esquinas con flor se cuentan antes de cada `mover`**, así entra la avenida 1 y no entra la esquina donde se detiene, que el enunciado deja afuera.
- **Todo va en el cuerpo del robot**, sin procesos: en Introducción a la Informática no se ven procesos ni parámetros. El conteo de papeles se escribe dos veces: para la primera esquina y para cada esquina a la que llega.

```rinfo
programa Simulacro2Ingreso
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    pap: numero
    conFlor: numero
  comenzar
    derecha
    conFlor := 0
    Pos(1,20)
    pap := 0
    mientras HayPapelEnLaEsquina
      tomarPapel
      pap := pap + 1
    repetir pap
      depositarPapel
    mientras pap <> 2
      si HayFlorEnLaEsquina
        conFlor := conFlor + 1
      mover
      pap := 0
      mientras HayPapelEnLaEsquina
        tomarPapel
        pap := pap + 1
      repetir pap
        depositarPapel
    Informar(PosAv)
    Informar(conFlor)
  fin
variables
  R-info: robot1
comenzar
  AsignarArea(R-info,ciudad)
  Iniciar(R-info,1,1)
fin
```

Lo que mira quien corrige:

- `pap` vuelve a 0 en **cada** esquina y `repetir pap` devuelve exactamente lo que se tomó ahí.
- La pregunta por la flor no toca nada: para saber si hay alcanza con `HayFlorEnLaEsquina`.
- Errores típicos: cortar con `pap >= 2` (frena en una esquina con 3 papeles), no devolver los papeles, y contar la flor después de `mover` (se pierde la avenida 1 y entra la esquina donde se detiene).

Con la ciudad de prueba, el robot pasa por (3,20), (5,20) y (6,20), que tienen flor (la (5,20) tiene un solo papel, así que no corta), y frena en (8,20), con 2 papeles. Informa 8 y 3. (9,20) queda más allá.
