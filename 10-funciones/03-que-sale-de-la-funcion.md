# Ejercicio 3 · ¿Qué sale de la función?

**Episodio 10B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. La función se llama `doble` y tiene dentro un `print` y un `return`. Abajo la llamamos dos veces y, al final, hay otro `print`. Apunta en un papel, **sin ejecutarlo**, qué se ve en la salida, línea a línea y en orden.

```python
def doble(n):
    print("Entra", n)
    return n * 2

a = doble(3)
b = doble(a)
print(a, b)
```

<details>
<summary>💡 Pista</summary>

`def` solo guarda la función, así que empieza por `a = doble(3)`. En cada llamada, dibuja un recuadro con su caja `n`. Y separa dos cosas: **lo que enseña y lo que devuelve**.

</details>

## Cómo pensarlo

| Línea | `n` guarda | Enseña | Devuelve |
|-------|:----------:|--------|----------|
| `a = doble(3)` | `3` | `Entra 3` | `6`, que va a la caja `a` |
| `b = doble(a)` | `6` | `Entra 6` | `12`, que va a la caja `b` |
| `print(a, b)` | — | `6 12` | — |

El `6` y el `12` que devuelve la función no se ven en la salida en ese momento: van cada uno a su caja. Solo aparecen cuando el último `print` muestra las dos cajas, en la misma línea.

## Solución

```python
def doble(n):
    print("Entra", n)    # esto se ve en la salida
    return n * 2         # esto no se ve: vuelve a quien llamó

a = doble(3)             # enseña «Entra 3» y guarda un 6
b = doble(a)             # entra lo que hay en a: un 6
print(a, b)              # las dos cajas, en la misma línea
```

Salida:

```text
Entra 3
Entra 6
6 12
```

## Fíjate

- **Son tres líneas.** Si apuntaste cinco, seguramente contaste también lo que devuelve cada llamada. Pero `return` no enseña nada.
- En `doble(a)` no entra la letra `a`: entra lo que hay en la caja, un `6`.
- Cada llamada tiene su propia caja `n`. La segunda no sabe nada de la primera.
- **Enseñar no es devolver.** Cuando dudes, dibuja el recuadro.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y ve línea a línea con **Adelante**. Fíjate en la fila **devuelve** de cada recuadro y en la caja a la que llega ese valor.

---

[← Ejercicio 2](02-la-cuenta.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
