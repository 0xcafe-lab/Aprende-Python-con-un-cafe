# Ejercicio 4 · Reto: tres errores

**Episodio 5B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 6 minutos

## Enunciado

Este programa debería preguntar si quieres leche y cuántas tazas, decir qué café es y regalar una tostada a partir de tres tazas. Tiene **tres errores**: dos del episodio 5 y uno que ya conoces del 4. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
leche = input("¿Con leche? ")
tazas = input("¿Cuántas tazas? ")
if leche = "sí":
    print("Café con leche")
else:
    print("Café solo")
if tazas >= 3
    print("¡Tostada gratis!")
```

Entradas, una por línea:

```text
sí
3
```

Debajo de las dos preguntas, así debe quedar:

```text
Café con leche
¡Tostada gratis!
```

<details>
<summary>💡 Pista</summary>

Dos errores salen nada más pulsar Ejecutar, sin dar ni un paso. El tercero sale con el programa ya en marcha. Arréglalos de uno en uno: lee el mensaje, mira la línea marcada y vuelve a ejecutar.

</details>

## Cómo pensarlo

El círculo es el de siempre: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**.

Con los `if`, hazte tres preguntas:

1. **¿Hay dos iguales** donde se pregunta?
2. **¿Lleva los dos puntos** al final?
3. Lo que comparas con un número, **¿es un número de verdad**, o viene de `input` sin convertir?

## Solución

```python
leche = input("¿Con leche? ")

# Se va a comparar con un número: hay que convertirlo con int.
tazas = int(input("¿Cuántas tazas? "))

# Dos iguales, porque aquí se pregunta.
if leche == "sí":
    print("Café con leche")
else:
    print("Café solo")

# Los dos puntos, al final de la línea.
if tazas >= 3:
    print("¡Tostada gratis!")
```

Salida:

```text
¿Con leche? sí
¿Cuántas tazas? 3
Café con leche
¡Tostada gratis!
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · Un solo igual (línea 3)

En el Python Tutor de 0xCAFE aparece, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 3: sintaxis no válida
Revisa la línea marcada y la de justo antes.
```

El mensaje no dice qué falla, así que hay que mirar la línea: `if leche = "sí":`. Un igual **guarda**; dos iguales **preguntan**. **Arreglo:** `if leche == "sí":`.

#### Vuelta 2 · Los dos puntos (línea 7)

```text
✕ Error de sintaxis en la línea 7: falta «:» al final de la línea
Revisa la línea marcada y la de justo antes.
```

Esta vez el tutor lo dice claro. **Arreglo:** `if tazas >= 3:`.

#### Vuelta 3 · Un texto contra un número (línea 7)

Ahora el programa sí empieza: pregunta y muestra «Café con leche». Pero se para:

```text
¿Con leche? sí
¿Cuántas tazas? 3
Café con leche
✕ TypeError en la línea 7: '>=' not supported between instances of 'str' and 'int'
Estás mezclando tipos que no encajan, como sumar un número y un texto.
```

El mensaje dice, en inglés, que no se puede comparar un texto con un número usando `>=`. Mira la pizarra: `tazas` guarda un `"3"` con comillas, porque viene de `input`. **Arreglo**, en la línea 2: `tazas = int(input("¿Cuántas tazas? "))`.

Tres errores, tres vueltas.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto: un bloque que empieza por `Traceback` (o por `File`, en los de sintaxis). Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?` |
| 2 | `SyntaxError: expected ':'` |
| 3 | `TypeError: '>=' not supported between instances of 'str' and 'int'` |

## Fíjate

- Los errores de **sintaxis** salen antes que los demás, aunque estén en la línea 7: Python lee todo el programa antes de ejecutar nada.
- El segundo `if` no tiene `else`, y está bien así: si hay menos de tres tazas, no se muestra nada más.
- `sí` lleva tilde. Si en Entradas escribes `si`, sale «Café solo», porque son textos distintos.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe `sí` y `3` en **Entradas**, una por línea, y haz tú las tres vueltas. Cuando funcione, prueba con `no` y `2`.

---

[← Ejercicio 3](03-por-que-camino-va.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-par-o-impar.md)
