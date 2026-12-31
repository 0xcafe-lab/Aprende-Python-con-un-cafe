# Ejercicio extra · Tacha lo que sirves

**Episodio 8B · Ejercicio extra · opcional** · Tiempo orientativo: 6 minutos

## Enunciado

Para quien quiera más, algo nuevo: `in` también sirve para **preguntar** si algo está en una lista. `"té" in pedidos` da `True` si está y `False` si no.

La lista de pedidos empieza con café, tostada y té. Pregunta qué has servido. Si está apuntado, quítalo de la lista y muestra lo que queda. Si no está, responde «Eso no está apuntado».

Así debe quedar si la respuesta es `tostada`:

```text
¿Qué has servido? tostada
Quedan: ['café', 'té']
```

Y así con `chocolate`:

```text
¿Qué has servido? chocolate
Eso no está apuntado
```

<details>
<summary>💡 Pista</summary>

Guarda la respuesta en una caja. Después, un `if` con `in`, y un `else`. Y el `remove`, **solo en el camino del sí**.

</details>

## Cómo pensarlo

Si usas `remove` con algo que no está en la lista, Python se para con un `ValueError`. Por eso conviene **preguntar antes de quitar**:

| Respuesta | ¿`servido in pedidos`? | Qué pasa | Cómo queda la lista |
|-----------|:----------------------:|----------|---------------------|
| `tostada` | `True` | La quita y muestra lo que queda | café, té |
| `chocolate` | `False` | «Eso no está apuntado» | café, tostada, té |

## Solución

```python
pedidos = ["café", "tostada", "té"]
servido = input("¿Qué has servido? ")

# in hace una pregunta de sí o no: ¿está en la lista?
if servido in pedidos:
    # Aquí ya sabemos que está: se puede quitar sin miedo.
    pedidos.remove(servido)
    print("Quedan:", pedidos)
else:
    print("Eso no está apuntado")
```

Salida con `tostada`:

```text
¿Qué has servido? tostada
Quedan: ['café', 'té']
```

Salida con `chocolate`:

```text
¿Qué has servido? chocolate
Eso no está apuntado
```

## Fíjate

- **Es la misma palabra del `for`, pero hace otra cosa.** En `for cosa in carta` recorre; en `if servido in pedidos` pregunta.
- Con `chocolate`, el `remove` ni siquiera se intenta. Por eso no hay error.
- Las mayúsculas cuentan: `Tostada` tampoco está en la lista. Para Python es otro texto.
- `remove` quita solo la primera que encuentra. Si hubiera dos cafés apuntados y sirves uno, el otro se queda.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe `tostada` en **Entradas** y pulsa **Ejecutar** y luego **Final**. Después cambia la respuesta por `chocolate` y vuelve a ejecutar. Para ver el `ValueError`, prueba con `chocolate` un programa sin el `if`: solo la lista, la pregunta y el `remove`.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
