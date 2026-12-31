# Ejercicio extra · Escribe tu propia carta

**Episodio 9B · Ejercicio extra · opcional** · Tiempo orientativo: 6 minutos

## Enunciado

Para quien quiera más. Empieza con un **diccionario vacío**. Pregunta dos veces qué vendes y a qué precio, y guarda cada pareja. Al final, muestra el diccionario. Los precios tienen que ser números, no textos, y pueden llevar decimales.

Así debe quedar con café, a 2, y té, a 1.5:

```text
¿Qué vendes? café
¿Precio? 2
¿Qué vendes? té
¿Precio? 1.5
{'café': 2.0, 'té': 1.5}
```

<details>
<summary>💡 Pista</summary>

Un diccionario vacío son unas llaves sin nada dentro: `{}`. Para repetir dos veces, un `for` con `range`. Y para que el precio sea un número con decimales, `float` alrededor del `input`.

</details>

## Cómo pensarlo

1. **Antes del bucle:** el diccionario vacío, una sola vez.
2. **En cada vuelta:** dos preguntas, el nombre y el precio.
3. **Y guardar la pareja:** el nombre hace de clave y el precio, de valor.

| Vuelta | `nombre` | `precio` | `precios` después de guardar |
|:------:|----------|:--------:|------------------------------|
| — | — | — | vacío |
| 1 | `"café"` | `2.0` | café 2.0 |
| 2 | `"té"` | `1.5` | café 2.0, té 1.5 |

## Solución

```python
# Llaves sin nada dentro: un diccionario vacío.
precios = {}

# Dos vueltas, una por producto.
for vuelta in range(2):
    nombre = input("¿Qué vendes? ")
    # float convierte el texto en un número con decimales.
    precio = float(input("¿Precio? "))
    # Sin comillas: las dos son cajas. nombre es la clave; precio, el valor.
    precios[nombre] = precio

print(precios)
```

Entradas:

```text
café
2
té
1.5
```

Salida:

```text
¿Qué vendes? café
¿Precio? 2
¿Qué vendes? té
¿Precio? 1.5
{'café': 2.0, 'té': 1.5}
```

## Fíjate

- **La línea más importante es `precios[nombre] = precio`.** Con ella, la carta se escribe sola con lo que respondan.
- El café sale con `2.0` porque `float` siempre da un número con decimales.
- Los decimales se escriben con punto. Con `1,5`, `float` da un `ValueError`.
- Si escribes `café` las dos veces, solo queda una pareja, con el último precio: **una clave no puede estar repetida**.
- Si pones `precios = {}` dentro del bucle, el diccionario se vacía en cada vuelta y solo queda el último producto.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe las cuatro respuestas en **Entradas**, una por línea, y pulsa **Ejecutar** y **Reproducir**. Mira cómo el cuadro **DICCIONARIO** empieza vacío y se va llenando.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
