---
titulo: "Simulacro 1: condiciones y avenida 10"
eyebrow: "Simulacro · Introducción a la Informática"
resumen: "Un parcial de práctica con el formato de IAI: tres preguntas de condiciones con su tabla de verdad, un código para seguir, un recorrido de calle y un programa en la avenida 10."
orden: 10
escenario_ciudad:
  - { av: 10, ca: 3, papeles: 1 }
  - { av: 10, ca: 5, flores: 1, papeles: 1 }
  - { av: 10, ca: 8, flores: 2 }
  - { av: 10, ca: 12, flores: 1 }
---

# Simulacro 1: condiciones y avenida 10

## Enunciado

Simulacro de Introducción a la Informática, con el formato de los parciales. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina` (y `HFELB` / `HPELB`, de `HayFlorEnLaBolsa` / `HayPapelEnLaBolsa`).

### 1. Indique la opción correcta para incrementar el contador `cont` si la esquina tiene papel pero no tiene flor.

**A:**

```rinfo
si (HPELE & ~HFELE)
  cont := cont + 1
```

**B:**

```rinfo
si ~(~HPELE | HFELE)
  cont := cont + 1
```

**C:**

```rinfo
si ~(HPELE | ~HFELE)
  cont := cont + 1
```

**D:**

```rinfo
si (HPELE | ~HFELE)
  cont := cont + 1
```

- **E:** A y B son correctas
- **F:** A y C son correctas
- **G:** B y D son correctas
- **H:** Ninguna es correcta

### 2. Dado el siguiente código, indique qué hace el robot en la ciudad configurada como se indica.

- La esquina (1,4) tiene 0 papeles y 2 flores.
- La esquina (1,5) tiene 1 papel y 1 flor.
- La esquina (4,5) tiene 2 papeles y 0 flores.
- La esquina (5,5) tiene 1 papel y 0 flores.
- El resto de las esquinas están vacías.

El robot inicia en la esquina (1,1) orientado hacia arriba.

```rinfo
robot robot1
comenzar
  mientras ~HPELE
    mover
  derecha
  repetir 3
    mover
  si (HPELE & ~HFELE)
    mover
fin
```

- **A:** El robot se detiene en (1,4)
- **B:** El robot se detiene en (1,5)
- **C:** El robot se detiene en (4,5)
- **D:** El robot se detiene en (5,5)
- **E:** El robot se detiene en (6,5)
- **F:** El robot se cae de la ciudad

### 3. Indique cuál es la condición equivalente a `~(HFELE & ~HPELE)`.

- **A:** `(~HFELE | HPELE)`
- **B:** `(~HFELE & HPELE)`
- **C:** `~(~HFELE | HPELE)`

### 4. Indique la opción correcta. El robot debe recorrer la avenida 1 hasta encontrar una esquina vacía, que puede no existir.

**A:**

```rinfo
robot robot1
comenzar
  mientras (HFELE | HPELE) & (PosCa < 100)
    mover
fin
```

**B:**

```rinfo
robot robot1
comenzar
  mientras ~(~HFELE & ~HPELE) & (PosCa < 100)
    mover
fin
```

**C:**

```rinfo
robot robot1
comenzar
  mientras (HFELE & HPELE) & (PosCa < 100)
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

- **E:** A y B son correctas
- **F:** A y D son correctas
- **G:** B y C son correctas
- **H:** Ninguna es correcta

### 5. Indique la opción correcta. El robot debe recorrer la calle 1 contando las esquinas que tienen flor. Al terminar, debe informar la cantidad.

**A:**

```rinfo
robot robot1
variables
  cant: numero
comenzar
  derecha
  cant := 0
  repetir 99
    si HFELE
      cant := cant + 1
    mover
  si HFELE
    cant := cant + 1
  Informar(cant)
fin
```

**B:**

```rinfo
robot robot1
variables
  cant: numero
comenzar
  derecha
  cant := 0
  repetir 100
    si HFELE
      cant := cant + 1
    mover
  Informar(cant)
fin
```

**C:**

```rinfo
robot robot1
variables
  cant: numero
comenzar
  derecha
  repetir 99
    cant := 0
    si HFELE
      cant := cant + 1
    mover
  Informar(cant)
fin
```

**D:**

```rinfo
robot robot1
variables
  cant: numero
comenzar
  derecha
  cant := 0
  repetir 100
    si HFELE
      cant := cant + 1
    si (PosAv < 100)
      mover
  Informar(cant)
fin
```

- **E:** A y D son correctas
- **F:** B y C son correctas
- **G:** A y C son correctas
- **H:** Ninguna es correcta

### 6. Desarrollo de programa

Programe al robot para que recorra la avenida 10 hasta encontrar una esquina con flor y sin papel, que puede no existir. Durante el recorrido debe contar las esquinas vacías. Al finalizar, debe informar la cantidad de esquinas vacías y la calle en la que se detuvo. No modificar las esquinas.

## Solución

**Respuestas:** 1 E · 2 D · 3 A · 4 E · 5 E.

**1, opción E (A y B).** "Tiene papel pero no tiene flor" se escribe tal cual: `HPELE & ~HFELE`, que es la A. La B es lo mismo por De Morgan: `~(~HPELE | HFELE)` es `~~HPELE & ~HFELE`, y la doble negación se va. La C, por De Morgan, es `~HPELE & HFELE`: justo al revés (flor y no papel). La D une con `|`, así que cuenta también una esquina vacía. La tabla de verdad lo muestra: la A y la B coinciden con lo pedido en las cuatro combinaciones.

**2, opción D: se detiene en (5,5).** Hay que seguir el código paso a paso:

- El `mientras ~HPELE` sigue mientras **no** haya papel. (1,4) tiene flores pero no papel, así que el robot pasa de largo. (1,5) tiene papel: ahí corta.
- `derecha` lo deja mirando a la derecha, y tres `mover` lo llevan a (4,5).
- (4,5) tiene papel y no tiene flor: el `si` se cumple y mueve una vez más, a (5,5).

La (1,4) es la trampa de quien cree que el `mientras` corta en la primera esquina con algo, y la (4,5) la de quien se olvida del último `si`.

**3, opción A.** De Morgan: negar un "y" da un "o" con cada parte negada: `~HFELE | ~~HPELE`, y la doble negación se va: `~HFELE | HPELE`. La C es justo la negación de la A, y la B une con `&`: en una esquina vacía la original es verdadera y la B es falsa.

**4, opción E (A y B).** "Hasta encontrar una esquina vacía" es "mientras haya flor o papel": `HFELE | HPELE`, que es la A. Por De Morgan, `~(~HFELE & ~HPELE)` es lo mismo, y es la B. Como la esquina puede no existir, las dos frenan además en la calle 100. La C sigue solo mientras haya flor **y** papel: frena en la primera esquina a la que le falte algo. La D tiene la condición bien pero no cuida la calle 100: si no hay ninguna esquina vacía, el robot se cae. En la tabla de verdad se ve en las filas de la calle 100, donde la D sigue siendo verdadera.

**5, opción E (A y D).** La calle 1 tiene 100 esquinas y 99 movimientos. La A mira y mueve 99 veces (esquinas 1 a 99) y después mira la 100. La D mira las 100 y solo mueve si todavía no está en la avenida 100. La B mueve 100 veces: en la última intenta pasar a la avenida 101 y se cae. La C pone `cant` en 0 en cada vuelta, así que informa solo lo de una esquina (y además no mira la última).

**6.** Lo que hay que sacar del enunciado antes de escribir:

- **"Flor y sin papel"** es `HayFlorEnLaEsquina & ~(HayPapelEnLaEsquina)`. El robot sigue mientras **no** se cumpla eso.
- **Puede no existir**: el `mientras` también frena en la calle 100.
- **Para saber si una esquina está vacía alcanzan las dos preguntas**, sin tomar nada, así que las esquinas no cambian.
- **Hay que mirar la última esquina después del `mientras`.** Si el robot frenó porque la encontró, esa esquina tiene flor y no suma. Si frenó en la calle 100 sin encontrarla, la 100 todavía no se miró.
- **Todo va en el cuerpo del robot**, sin procesos: en Introducción a la Informática no se ven procesos ni parámetros.

```rinfo
programa Simulacro1Ingreso
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    vacias: numero
  comenzar
    vacias := 0
    Pos(10,1)
    mientras ~(HayFlorEnLaEsquina & ~(HayPapelEnLaEsquina)) & (PosCa < 100)
      si ~(HayFlorEnLaEsquina) & ~(HayPapelEnLaEsquina)
        vacias := vacias + 1
      mover
    si ~(HayFlorEnLaEsquina) & ~(HayPapelEnLaEsquina)
      vacias := vacias + 1
    Informar(vacias)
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

- `vacias` se pone en 0 una sola vez, antes de recorrer.
- La pregunta por la esquina va **antes** del `mover`, así (10,1) también se mira.
- Errores típicos: escribir la condición de corte con `|` (frena en cualquier esquina con flor o sin papel), olvidarse de `PosCa < 100`, y tomar flores o papeles para "ver" la esquina.

Con la ciudad de prueba, (10,3) tiene solo un papel y (10,5) tiene flor y papel, así que ninguna corta ni es vacía. El robot frena en (10,8), que tiene flores y no tiene papel. Las vacías son las calles 1, 2, 4, 6 y 7: informa 5 y 8. (10,12) queda más allá y no se mira.
