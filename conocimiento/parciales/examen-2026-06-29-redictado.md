---
titulo: "Redictado 29/06/2026: perímetro y calle 50"
eyebrow: "Examen · Primer redictado · 29/06/2026"
resumen: "Cinco preguntas de opción múltiple y un programa: buscar una esquina por el perímetro sin modificarla y contar las vacías de un tramo de la calle 50."
orden: 7
escenario_ciudad:
  - { av: 1, ca: 40, flores: 1, papeles: 1 }
  - { av: 1, ca: 70, flores: 3 }
  - { av: 60, ca: 100, flores: 1, papeles: 1 }
  - { av: 100, ca: 40, flores: 2, papeles: 1 }
  - { av: 100, ca: 20, flores: 5, papeles: 5 }
  - { av: 16, ca: 50, flores: 1 }
  - { av: 20, ca: 50, papeles: 2 }
  - { av: 27, ca: 50, flores: 1, papeles: 1 }
  - { av: 14, ca: 50, flores: 1 }
---

# Redictado 29/06/2026: perímetro y calle 50

## Enunciado

Introducción a la Informática, primer redictado. En los códigos, `HFELE` y `HPELE` son las abreviaturas de `HayFlorEnLaEsquina` y `HayPapelEnLaEsquina`.

### 1. El robot está en (50,50) mirando hacia (50,49). Debe caminar hasta encontrar una esquina sin flores, que puede no existir. Indique la opción correcta.

**A:**

```rinfo
mientras ~(~HFELE | (PosCa = 100))
  mover
```

**B:**

```rinfo
mientras (HFELE & (PosCa > 1))
  mover
```

**C:**

```rinfo
mientras ~(~HFELE & (PosCa = 1))
  mover
```

**D:**

```rinfo
mientras (HFELE & (PosCa < 100))
  mover
```

- **E:** A y D son correctas
- **F:** B y C son correctas
- **G:** B y D son correctas
- **H:** Ninguna es correcta

### 2. Dado el siguiente código, indique qué hace el robot en la ciudad configurada como se indica.

- La esquina (1,8) tiene 0 papeles y 2 flores.
- La esquina (8,8) tiene 1 papel y 2 flores.
- La esquina (8,1) tiene 0 papeles y 3 flores.
- La esquina (9,1) tiene 0 papeles y 5 flores.
- El resto de las esquinas están vacías.

El robot inicia en la esquina (1,1) orientado hacia arriba.

```rinfo
robot robot1
comenzar
  mientras ~(~HPELE & HFELE)
    repetir 8
      mover
    derecha
fin
```

- **A:** El robot se detiene en (1,1)
- **B:** El robot se detiene en (1,8)
- **C:** El robot se detiene en (8,8)
- **D:** El robot se detiene en (8,1)
- **E:** El robot se detiene en (9,1)
- **F:** El robot nunca se detiene

### 3. Indique cuál es la condición equivalente a `~(~HFELE | (HFELE & HPELE))`.

- **A:** `HFELE & ~HPELE`
- **B:** `~HFELE & ~HPELE`
- **C:** `HFELE | ~HPELE`

### 4. Indique la solución correcta. El robot debe recorrer la avenida 1 entre las calles 1 y 10.

**A:**

```rinfo
robot robot1
comenzar
  repetir 10
    mover
fin
```

**B:**

```rinfo
robot robot1
variables
  llegue: boolean
comenzar
  llegue := (PosCa = 10)
  mientras (~llegue)
    mover
    llegue := (PosCa = 10)
fin
```

**C:**

```rinfo
robot robot1
comenzar
  mientras (PosCa < 10)
    mover
fin
```

**D:**

```rinfo
robot robot1
variables
  pasos: numero
comenzar
  pasos := 0
  mientras (pasos < 10)
    mover
    pasos := pasos + 1
fin
```

- **E:** A y C son correctas
- **F:** B y C son correctas
- **G:** A y D son correctas
- **H:** Todas son correctas

### 5. Indique la opción correcta. El robot debe recorrer las avenidas impares, juntando todas las flores, hasta encontrar una que tenga exactamente 10 flores en total (seguro existe). Informar en qué avenida se detuvo.

**A:**

```rinfo
robot robot1
variables
  flo: numero
comenzar
  repetir 49
    flo := 0
    repetir 99
      mientras (HFELE)
        tomarFlor
        flo := flo + 1
      mover
    si (flo = 10)
      Informar(PosAv)
    sino
      Pos(PosAv + 2, 1)
fin
```

**B:**

```rinfo
robot robot1
variables
  flo: numero
comenzar
  flo := 0
  mientras (flo <> 10)
    repetir 99
      mientras (HFELE)
        flo := flo + 1
      mover
    si (flo <> 10)
      Pos(PosAv + 2, 1)
      flo := 0
  Informar(PosAv)
fin
```

**C:**

```rinfo
robot robot1
variables
  flo, encontrada: numero
comenzar
  flo := 0
  encontrada := F
  mientras (~encontrada)
    repetir 99
      mientras (HFELE)
        flo := flo + 1
        tomarFlor
      mover
    si (flo = 10)
      encontrada := V
    sino
      Pos(PosAv + 2, 1)
  Informar(PosAv)
fin
```

**D:**

```rinfo
robot robot1
variables
  flo, av: numero
comenzar
  av := 1
  flo := 0
  mientras (flo <> 10)
    flo := 0
    Pos(av, 1)
    repetir 100
      mientras (HFELE)
        flo := flo + 1
        tomarFlor
      si (PosCa < 100)
        mover
    av := av + 2
  Informar(PosAv)
fin
```

- **E:** A y C son correctas
- **F:** B y C son correctas
- **G:** A y D son correctas
- **H:** Ninguna es correcta

### 6. Desarrollo de programa

Programe al robot para que camine por el perímetro de la ciudad hasta encontrar una esquina con al menos 1 papel y al menos 2 flores. No modificar las esquinas. Luego debe caminar por la calle 50, desde (15,50) hasta (27,50). Al finalizar, informar la cantidad de esquinas vacías del último tramo recorrido por la calle 50.

## Solución

**Respuestas:** 1 B · 2 E · 3 A · 4 F · 5 D.

**1, opción B.** Mirar hacia (50,49) es mirar hacia abajo, así que el borde que importa es la calle 1, no la 100. Hay que seguir mientras haya flor **y** todavía se pueda bajar: `HFELE & (PosCa > 1)`. La A y la D cuidan la calle 100, que nunca va a alcanzar: si todas las esquinas de abajo tienen flor, el robot se cae. La C, por De Morgan, es `HFELE | (PosCa <> 1)`: sigue caminando aunque la esquina no tenga flores.

**2, opción E: se detiene en (9,1).** La trampa es contar las cuadras: desde (1,1), ocho `mover` llevan a (1,9), no a (1,8). El `mientras` sigue mientras la esquina **no** tenga solo flores. (1,1) vacía: sube a (1,9) y gira (mira a la derecha). (1,9) vacía: avanza a (9,9) y gira (mira hacia abajo). (9,9) vacía: baja a (9,1) y gira. (9,1) tiene solo flores: corta. (1,8), (8,8) y (8,1) son las esquinas de quien cuenta 7 cuadras en vez de 8.

**3, opción A.** De Morgan sobre el "o": `~~HFELE & ~(HFELE & HPELE)`, o sea `HFELE & ~(HFELE & HPELE)`. Se lee "tiene flor, pero no flor y papel a la vez": tiene flor y no tiene papel, `HFELE & ~HPELE`.

**4, opción F (B y C).** De la calle 1 a la 10 hay 9 cuadras, no 10. La A y la D mueven 10 veces y terminan en la calle 11. La B y la C miran la calle y frenan justo en la 10.

**5, opción D.** Una avenida tiene 100 esquinas: la D las mira todas (`repetir 100` y solo mueve si no está en la calle 100), pone `flo` en 0 por avenida y se ubica con `Pos(av, 1)`. Las otras fallan así:

- La A mira 99 esquinas (le falta la 100) y, cuando encuentra la avenida, informa y vuelve a recorrer desde la calle 100: el robot se cae de la ciudad.
- La B cuenta flores sin tomarlas: el `mientras (HFELE)` no termina nunca.
- La C declara `encontrada` como número y le asigna `F` y `V`, que son lógicos; además nunca pone `flo` en 0 al cambiar de avenida y no mira la esquina 100.

**6.** Lo que hay que sacar del enunciado antes de escribir:

- **El perímetro son 4 lados de 99 cuadras**, y el robot gira a la derecha al terminar cada uno. Como no dice que la esquina exista, el recorrido también frena al completar la vuelta (396 cuadras).
- **"Al menos 2 flores" obliga a contar**: se toman contando y se devuelven todas, así la esquina queda igual. Para el papel alcanza con preguntar si hay.
- **Para caminar por la calle 50 hay que mirar a la derecha**, pero la orientación depende de en qué lado frenó. Por eso se lleva la cuenta de los giros (`orient`: 0 arriba, 1 derecha, 2 abajo, 3 izquierda) y después se gira hasta mirar a la derecha.
- **El tramo de (15,50) a (27,50) tiene 13 esquinas y 12 cuadras**: se mira antes de cada `mover` y una vez más al final.
- **Todo va en el cuerpo del robot**, sin procesos: en Introducción a la Informática no se ven procesos ni parámetros. El conteo de flores se escribe dos veces: para la esquina de arranque y para cada esquina a la que llega.

```rinfo
programa Redictado2026Perimetro
areas
  ciudad: AreaC(1,1,100,100)
robots
  robot robot1
  variables
    orient: numero
    flo: numero
    pasos: numero
    lado: numero
    vacias: numero
  comenzar
    orient := 0
    pasos := 0
    lado := 0
    flo := 0
    mientras HayFlorEnLaEsquina
      tomarFlor
      flo := flo + 1
    repetir flo
      depositarFlor
    mientras ~(HayPapelEnLaEsquina & (flo >= 2)) & (pasos < 396)
      mover
      pasos := pasos + 1
      lado := lado + 1
      si lado = 99
        derecha
        orient := orient + 1
        si orient = 4
          orient := 0
        lado := 0
      flo := 0
      mientras HayFlorEnLaEsquina
        tomarFlor
        flo := flo + 1
      repetir flo
        depositarFlor
    mientras orient <> 1
      derecha
      orient := orient + 1
      si orient = 4
        orient := 0
    vacias := 0
    Pos(15,50)
    repetir 12
      si ~(HayFlorEnLaEsquina) & ~(HayPapelEnLaEsquina)
        vacias := vacias + 1
      mover
    si ~(HayFlorEnLaEsquina) & ~(HayPapelEnLaEsquina)
      vacias := vacias + 1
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

- `flo` vuelve a 0 en **cada** esquina y `repetir flo` devuelve exactamente lo que se tomó ahí, así ninguna esquina cambia.
- La esquina de arranque, (1,1), también se revisa: por eso hay un conteo de flores antes del `mientras`.
- `orient` vuelve a 0 al llegar a 4: si el robot da la vuelta entera, el `mientras orient <> 1` igual termina.
- `Pos` no cambia la orientación. Sin la cuenta de giros, si el robot frenó subiendo por la avenida 1 recorrería la avenida 15 en vez de la calle 50.
- Errores típicos: contar 13 movimientos en el tramo (termina en (28,50)), olvidarse de la última esquina, y tomar las flores para contarlas sin devolverlas.

Con la ciudad de prueba el robot pasa de largo por (1,40) (una sola flor), (1,70) (sin papel) y (60,100) (una sola flor), y frena en (100,40), bajando por el tercer lado: 1 papel y 2 flores, que vuelve a dejar. Gira hasta mirar a la derecha y recorre la calle 50: (16,50), (20,50) y (27,50) tienen algo, así que de las 13 esquinas informa 10 vacías. (14,50) queda fuera del tramo.
