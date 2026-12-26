# Ejercicio 1 · Tu ficha cafetera

**Episodio 3B · Ejercicio 1 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Crea cuatro variables, una de cada tipo:

- `nombre`: tu nombre.
- `tazas`: cuántas tazas de café tomas al día. Si no tomas, pon un `0`.
- `precio`: lo que cuesta una, con decimales.
- `con_leche`: si la tomas con leche, `True` o `False`.

Después, muestra las cuatro con `print`.

Así debe quedar (con tus datos en lugar de estos):

```text
Ana
2
1.25
True
```

<details>
<summary>💡 Pista</summary>

Cada tipo se escribe a su manera. El texto, entre comillas. Los números, sin comillas, y los decimales con **punto**, no con coma. Y `True` o `False`, sin comillas y con la primera letra en mayúscula.

</details>

## Cómo pensarlo

Antes de escribir, piensa de qué tipo es cada dato:

| Dato | ¿Cómo es? | Tipo | Se escribe |
|------|-----------|:----:|:----------:|
| Tu nombre | Es un texto | `str` | `"Ana"` |
| Las tazas | Se cuentan de una en una | `int` | `2` |
| El precio | No es redondo, lleva decimales | `float` | `1.25` |
| ¿Con leche? | Es una pregunta de sí o no | `bool` | `True` |

Cuatro cajas, cuatro tipos.

## Solución

```python
# Un texto (str): entre comillas.
nombre = "Ana"

# Un número entero (int): sin comillas.
tazas = 2

# Un número con decimales (float): con punto, no con coma.
precio = 1.25

# Verdadero o falso (bool): sin comillas y con mayúscula.
con_leche = True

# Un print para cada caja.
print(nombre)
print(tazas)
print(precio)
print(con_leche)
```

Salida:

```text
Ana
2
1.25
True
```

## Fíjate

- En la salida, el texto sale **sin comillas**. Las comillas solo le sirven a Python para saber dónde empieza y dónde acaba el texto.
- `con_leche` son dos palabras, unidas con un guion bajo, como en el episodio 2.
- En la pizarra del Python Tutor cada tipo tiene su color: los textos en verde, los números en azul, y `True` y `False` en naranja.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y luego **Final**. Para poner tus datos, pulsa **Editar**.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-preguntale-a-python.md)
