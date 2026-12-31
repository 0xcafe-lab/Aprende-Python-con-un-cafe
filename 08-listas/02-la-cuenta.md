# Ejercicio 2 · La cuenta

**Episodio 8B · Ejercicio 2 de 4** · Tiempo orientativo: 5 minutos

## Enunciado

Una mesa ha tomado tres cosas, y sus precios ya están en una lista:

```python
precios = [1.25, 2.5, 1.75]
```

Súmalos con un `for` y muestra el total. El programa tiene que servir también para una cuenta de veinte precios, **sin cambiar el bucle**.

Así debe quedar:

```text
Total: 5.5
```

<details>
<summary>💡 Pista</summary>

¿Recuerdas la cafetería que sumaba las tres mesas, en el episodio 7? Necesitas una caja que **empieza en cero, antes del bucle**, y que crece en cada vuelta.

</details>

## Cómo pensarlo

Haz la cuenta como en un papel. Hay dos cajas: `total`, que recuerda lo que llevas, y `precio`, que cambia en cada vuelta.

| Vuelta | `precio` | `total` después de sumar |
|:------:|:--------:|:------------------------:|
| — | todavía no existe | `0` |
| 1 | `1.25` | `1.25` |
| 2 | `2.5` | `3.75` |
| 3 | `1.75` | `5.5` |

El total se muestra **fuera del bucle**, cuando ya no queda nada por sumar.

## Solución

```python
precios = [1.25, 2.5, 1.75]

# La caja que recuerda lo que llevas empieza en cero, antes del bucle.
total = 0

# En cada vuelta, el precio que toca se suma a lo que ya había.
for precio in precios:
    total = total + precio

# Sin sangría: el total se muestra una sola vez, al acabar.
print("Total:", total)
```

Salida:

```text
Total: 5.5
```

## Fíjate

- **Los decimales van con punto.** En una lista, la coma separa valores: `[1,25, 2,5, 1,75]` tiene seis números, y el total sería `109`, sin ningún error.
- Si pones `total = 0` dentro del bucle, la caja se vacía en cada vuelta y solo queda el último precio: `1.75`.
- Si el `print` lleva sangría, sale una línea por cada precio en lugar de un solo total.
- Da igual que haya tres precios o veinte: el bucle no cambia.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y pulsa **Ejecutar** y **Reproducir**, sin perder de vista la caja `total`. Después añade más precios a la lista y vuelve a ejecutar.

---

[← Ejercicio 1](01-la-carta-de-tu-cafeteria.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-que-queda-en-la-lista.md)
