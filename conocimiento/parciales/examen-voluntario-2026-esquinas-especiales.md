---
titulo: "Examen voluntario 2026: esquinas especiales"
eyebrow: "Examen voluntario · 02/02/2026"
resumen: "Calles impares hasta encontrar 3 esquinas con más de 15 flores y 5 papeles, contando las vacías."
orden: 3
---

# Examen voluntario 2026: esquinas especiales

## Enunciado

Realice un programa que permita al robot recorrer todas las calles impares de la ciudad. En cada calle impar, se deberá avanzar hasta encontrar 3 esquinas que contengan más de 15 flores y exactamente 5 papeles. Al finalizar el recorrido completo, se deberá informar la cantidad total de esquinas vacías encontradas durante todo el trayecto.

Modularice la solución.

## Solución

Tres preguntas que tenés que contestar antes de escribir:

- **¿Cuántas calles?** Las impares, de la 1 a la 99: 50. Se recorren con `repetir 50` y una variable que salta de a 2.
- **¿Hasta dónde camina en cada calle?** Hasta contar 3 esquinas que cumplan. El enunciado no dice que seguro existan, así que también hay que frenar en la avenida 100: si no, el robot se sale de la ciudad. Por eso el `mientras` tiene dos condiciones.
- **¿Qué se cuenta y dónde?** Dos contadores con alcances distintos. Las esquinas que cumplen son **por calle** (se ponen en 0 al empezar cada una). Las vacías son **del recorrido entero**: el robot las inicializa una vez y las informa al final.

Para saber cuántas flores y papeles hay en una esquina hay que tomarlos y contarlos. Una esquina vacía es la que no tenía ni flor ni papel.

```rinfo
programa ExamenVoluntario2026
procesos
  proceso ProcesarEsquina(ES cumplen: numero; ES vacias: numero)
  variables
    flores: numero
    papeles: numero
  comenzar
    flores := 0
    papeles := 0
    mientras HayFlorEnLaEsquina
      tomarFlor
      flores := flores + 1
    mientras HayPapelEnLaEsquina
      tomarPapel
      papeles := papeles + 1
    si (flores > 15) & (papeles = 5)
      cumplen := cumplen + 1
    si (flores = 0) & (papeles = 0)
      vacias := vacias + 1
  fin
  proceso RecorrerCalle(ES vacias: numero)
  variables
    cumplen: numero
  comenzar
    cumplen := 0
    ProcesarEsquina(cumplen, vacias)
    mientras (cumplen < 3) & (PosAv < 100)
      mover
      ProcesarEsquina(cumplen, vacias)
  fin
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
    calle := 1
    repetir 50
      Pos(1, calle)
      RecorrerCalle(vacias)
      calle := calle + 2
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

- La esquina donde arranca cada calle también se procesa: por eso hay un `ProcesarEsquina` antes del `mientras` y otro después de cada `mover`.
- `cumplen` es local de `RecorrerCalle` y arranca en 0 en cada calle; `vacias` pasa como `ES` por las 50 calles sin reiniciarse.
- Los dos errores de las resoluciones de estudiantes de este examen: recorrer una sola calle (el robot nunca pasaba a la calle siguiente) y escribir los módulos sin llamarlos desde el robot, que entonces solo caminaba.

Con la ciudad de prueba cada calle impar tiene 16 flores y 5 papeles en las avenidas 3, 5 y 7, y 10 flores con 5 papeles en la 4 (no cumple: hacen falta más de 15). El robot frena en la avenida 7 de cada calle y en el camino cuenta como vacías las avenidas 1, 2 y 6: informa 150.
