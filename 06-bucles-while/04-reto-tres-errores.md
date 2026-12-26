# Ejercicio 4 · Reto: tres errores

**Episodio 6B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 6 minutos

## Enunciado

Este programa debería preguntar cuántas tazas hay que servir y servirlas. Tiene **tres errores**. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
tazas = input("¿Cuántas tazas? ")
servidas = 0
while servidas < tazas
    print("Sirvo una taza")
    servidas + 1
print("Todas servidas")
```

En Entradas, escribe un `3`. Así debe quedar:

```text
¿Cuántas tazas? 3
Sirvo una taza
Sirvo una taza
Sirvo una taza
Todas servidas
```

> **Hazlo en el Python Tutor.** Uno de los errores hace que el programa no acabe nunca. El tutor lo corta solo; en Python instalado en tu computadora tendrías que pararlo tú, con **Ctrl + C**.

<details>
<summary>💡 Pista</summary>

El primer error sale nada más pulsar Ejecutar. El segundo, con el programa ya en marcha. Y el tercero no sale en rojo: la Salida se llena de líneas. Cuando pase eso, mira la pizarra y pregúntate **qué caja debería cambiar en cada vuelta**.

</details>

## Cómo pensarlo

El círculo es el de siempre: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**.

Con los bucles, hazte tres preguntas:

1. **¿Lleva los dos puntos** al final del `while`?
2. Lo que comparas, **¿son dos números**, o alguno viene de `input` sin convertir?
3. **¿Cambia algo en cada vuelta?** Si no, el bucle no acaba nunca.

## Solución

```python
# Se va a comparar con un número: hay que convertirlo con int.
tazas = int(input("¿Cuántas tazas? "))
servidas = 0

# Los dos puntos, al final de la línea.
while servidas < tazas:
    print("Sirvo una taza")
    # Hay que GUARDAR la suma en la caja; si no, nada cambia.
    servidas = servidas + 1

print("Todas servidas")
```

Salida:

```text
¿Cuántas tazas? 3
Sirvo una taza
Sirvo una taza
Sirvo una taza
Todas servidas
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · Los dos puntos (línea 3)

En el Python Tutor de 0xCAFE aparece, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 3: falta «:» al final de la línea
Revisa la línea marcada y la de justo antes.
```

El `while` lleva dos puntos, igual que el `if`. **Arreglo:** `while servidas < tazas:`.

#### Vuelta 2 · Un número contra un texto (línea 3)

Ahora el programa pregunta, pero se para al llegar al `while`:

```text
¿Cuántas tazas? 3
✕ TypeError en la línea 3: '<' not supported between instances of 'int' and 'str'
Estás mezclando tipos que no encajan, como sumar un número y un texto.
```

El mensaje dice, en inglés, que no se puede comparar un número con un texto usando `<`. Mira la pizarra: `servidas` guarda un `0`, pero `tazas` guarda un `"3"` con comillas, porque viene de `input`. **Arreglo**, en la línea 1: `tazas = int(input("¿Cuántas tazas? "))`.

#### Vuelta 3 · El bucle que no acaba (línea 5)

No sale ningún error en rojo, pero la Salida se llena de «Sirvo una taza» y al final aparece este aviso:

```text
⚠ Ojo: he llegado al límite de 1000 pasos y he cortado la traza. Prueba con menos vueltas en los bucles.
```

Es un **bucle infinito**. Mira la pizarra: después de cientos de vueltas, `servidas` sigue en `0`. La línea `servidas + 1` hace la suma, pero no guarda el resultado en ningún sitio, así que la caja no cambia y la condición da siempre `True`. **Arreglo:** `servidas = servidas + 1`.

Tres errores, tres vueltas.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `SyntaxError: expected ':'` |
| 2 | `TypeError: '<' not supported between instances of 'int' and 'str'` |
| 3 | No hay mensaje: el programa no para hasta que pulsas **Ctrl + C** |

## Fíjate

- **Calcular no es guardar.** `servidas + 1` da un resultado que se pierde; `servidas = servidas + 1` lo guarda en la caja.
- Aquí `servidas` empieza en `0` y la condición es `<`; en el ejercicio 2 empezaba en `1` y era `<=`. Las dos formas dan las mismas vueltas. Lo importante es que el principio y la condición encajen.
- Cuando un bucle no acaba, busca la línea que debería cambiar la condición: o falta, o está fuera del bucle, o no guarda nada.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe un `3` en **Entradas** y haz tú las tres vueltas. Si el código queda en solo lectura, pulsa **Editar** para poder cambiarlo.

---

[← Ejercicio 3](03-cuantas-vueltas.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-la-clave-hasta-acertar.md)
