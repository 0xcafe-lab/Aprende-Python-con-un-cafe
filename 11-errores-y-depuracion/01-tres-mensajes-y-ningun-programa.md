# Ejercicio 1 · Tres mensajes y ningún programa

**Episodio 11B · Ejercicio 1 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Alguien te envía estos tres errores y se le olvida enviarte el código. No pasa nada: un mensaje ya cuenta mucho.

**Mensaje A**

```text
✕ TypeError en la línea 2: unsupported operand type(s) for +: 'int' and 'str'
```

**Mensaje B**

```text
✕ IndexError en la línea 2: list index out of range
```

**Mensaje C**

```text
✕ ValueError en la línea 1: invalid literal for int() with base 10: 'dos'
```

Para cada uno, apunta en un papel tres cosas: **qué** ha pasado, **dónde** y **qué mirarías primero**. Todavía no arregles nada. Solo lee.

<details>
<summary>💡 Pista</summary>

Empieza por el nombre del error, que te dice de qué clase es. Después busca en el detalle palabras que ya conoces, como `int` o `list`. Y si ves algo **entre comillas**, míralo bien: ahí suele estar la respuesta.

</details>

## Cómo pensarlo

| Mensaje | Qué | Dónde | Detalle | Qué mirar primero |
|:-------:|-----|:-----:|---------|-------------------|
| A | `TypeError`: un lío de tipos | línea 2 | Una suma de un número entero (`int`) y un texto (`str`) | Si algún número lleva comillas |
| B | `IndexError`: una posición que no existe | línea 2 | Pide una posición que se sale de la lista | El número que va entre corchetes |
| C | `ValueError`: un valor que no vale | línea 1 | `int` no puede convertir el texto `'dos'` | Qué ha respondido alguien |

Tres sospechas, y todavía no has visto ni una línea de código.

## Solución

Y ahora, los programas.

### Programa A · Un número entre comillas

```python
total = 2
total = total + "1"
print("Total:", total)
```

El `"1"` lleva comillas: es un texto. **Arreglo**, en la línea 2: quitarle las comillas.

```python
total = 2
# Sin comillas: ahora es un número.
total = total + 1
print("Total:", total)
```

Salida:

```text
Total: 3
```

### Programa B · Una posición de más

```python
pedidos = ["café", "té"]
print("Segundo:", pedidos[2])
```

Hay dos pedidos, y el programa pide la posición `2`. Pero se empieza a contar en cero, así que el segundo está en la `1`. **Arreglo**, en la línea 2:

```python
pedidos = ["café", "té"]
# El primero es el 0; el segundo, el 1.
print("Segundo:", pedidos[1])
```

Salida:

```text
Segundo: té
```

### Programa C · El fallo no está en el código

```python
panes = int(input("¿Cuántos panes? "))
print("Panes:", panes)
```

¿Dónde está el fallo? En el programa, en ninguna parte. Está en la caja **Entradas**: alguien ha respondido `dos`, con letras. **Arreglo:** el código no cambia; en Entradas, un `2` en cifra.

Salida:

```text
¿Cuántos panes? 2
Panes: 2
```

## Fíjate

- **Un mensaje se lee entero, en tres partes:** qué, dónde y detalle.
- En el mensaje C, el dato que falla está al final, entre comillas: `'dos'`.
- No todos los errores se arreglan en el código. A veces, lo que está mal es la respuesta.

## Pruébalo

Copia los tres programas en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), de uno en uno, y provoca tú los tres errores. En el C, escribe `dos` en **Entradas**. Después arréglalos y vuelve a ejecutar.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-la-linea-inocente.md)
