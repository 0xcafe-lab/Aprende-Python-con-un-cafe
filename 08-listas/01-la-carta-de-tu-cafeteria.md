# Ejercicio 1 · La carta de tu cafetería

**Episodio 8B · Ejercicio 1 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Guarda en una lista cuatro cosas que vendas en tu cafetería, las que quieras. Después, muestra cuántas hay y, debajo, todas, una en cada línea. Hazlo con un solo `print` dentro del bucle y **sin escribir el 4 a mano**: que lo cuente Python.

Este es un ejemplo; el tuyo tendrá tus productos:

```text
Hoy tenemos 4 cosas
café
té
leche
pan
```

<details>
<summary>💡 Pista</summary>

Para contar lo que hay en una lista, `len`. Y para sacarlo todo, uno a uno, el `for` de siempre, pero **sin `range`**: los valores ya están en la lista.

</details>

## Cómo pensarlo

Son tres partes:

1. **La lista:** una tira de notas en una caja que se llama `carta`.
2. **Cuántas hay:** se dice una sola vez, así que **no entra en el bucle**.
3. **Todas, una a una:** `for` recorre la tira. En cada vuelta, una nota pasa a la caja `cosa`, y la muestras.

| Vuelta | `cosa` guarda | Muestra |
|:------:|---------------|---------|
| 1 | `"café"` | `café` |
| 2 | `"té"` | `té` |
| 3 | `"leche"` | `leche` |
| 4 | `"pan"` | `pan` |

## Solución

```python
# Corchetes, y los textos entre comillas, separados por comas.
carta = ["café", "té", "leche", "pan"]

# len cuenta lo que hay en la lista. Fuera del bucle: sale una sola vez.
print("Hoy tenemos", len(carta), "cosas")

# En cada vuelta, un valor de la lista pasa a la caja cosa.
for cosa in carta:
    print(cosa)
```

Salida:

```text
Hoy tenemos 4 cosas
café
té
leche
pan
```

Si añades `"agua"` al final de la lista, sin tocar nada más:

```text
Hoy tenemos 5 cosas
café
té
leche
pan
agua
```

## Fíjate

- **Solo has tocado la lista: el resto del programa se adapta solo.** Esa es la ventaja de `len` frente a escribir el número a mano.
- El plural para la lista y el singular para cada vuelta ayudan a leer el bucle: `for pedido in pedidos`. Aquí, `carta` guarda todas las cosas y `cosa`, solo la de esta vuelta.
- Si olvidas una coma entre dos textos, Python no avisa: los pega. `["café" "té"]` es una lista con un solo valor, `"cafété"`.

## Pruébalo

Escribe tu carta en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y ve línea a línea con **Ejecutar** y **Adelante**. Mira en la pizarra cómo cada valor de la lista pasa a la caja `cosa`. Después pulsa **Editar**, añade un producto y vuelve a ejecutar.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-la-cuenta.md)
