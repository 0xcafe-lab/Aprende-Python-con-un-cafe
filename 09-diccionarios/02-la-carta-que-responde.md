# Ejercicio 2 · La carta que responde

**Episodio 9B · Ejercicio 2 de 4** · Tiempo orientativo: 5 minutos

## Enunciado

La carta ya está escrita:

```python
precios = {"café": 2, "té": 1.5, "pan": 1}
```

Tu programa pregunta qué quieres. Si está en la carta, responde cuánto cuesta. Si no está, dice «No lo tenemos». Y **sin errores en rojo**, pidas lo que pidas.

Así debe quedar si la respuesta es `té`:

```text
¿Qué quieres? té
Cuesta 1.5
```

Y así con `pizza`:

```text
¿Qué quieres? pizza
No lo tenemos
```

<details>
<summary>💡 Pista</summary>

Antes de pedir el precio, pregunta si la clave está. Para eso tienes `in`, dentro de un `if`. Y para lo que no está, un `else`.

</details>

## Cómo pensarlo

El truco son dos pasos, en este orden: **primero preguntas si está y solo entonces pides el valor**.

| Respuesta | ¿`pedido in precios`? | Qué pasa |
|-----------|:---------------------:|----------|
| `té` | `True` | Le das la clave al diccionario y te da `1.5` |
| `pizza` | `False` | Va por el otro camino y ni siquiera busca el precio |

## Solución

```python
precios = {"café": 2, "té": 1.5, "pan": 1}
pedido = input("¿Qué quieres? ")

# Primero se pregunta si la clave está...
if pedido in precios:
    # ...y solo entonces se pide su valor.
    print("Cuesta", precios[pedido])
else:
    print("No lo tenemos")
```

Salida con `té`:

```text
¿Qué quieres? té
Cuesta 1.5
```

Salida con `pizza`:

```text
¿Qué quieres? pizza
No lo tenemos
```

### También sirve con `get`

Si lo has hecho con `get`, está bien. Detrás de la coma va lo que responde cuando no encuentra la clave:

```python
precios = {"café": 2, "té": 1.5, "pan": 1}
pedido = input("¿Qué quieres? ")

# Una sola línea, sin if ni else.
print(precios.get(pedido, "No lo tenemos"))
```

Salida con `té`:

```text
¿Qué quieres? té
1.5
```

Eso sí, responde solo el precio, sin la palabra «Cuesta».

## Fíjate

- Sin el `if`, pedir `pizza` pararía el programa con un `KeyError`.
- `in` busca entre las **claves**, no entre los valores: `2 in precios` da `False`, aunque el café cueste 2.
- Las mayúsculas y las tildes cuentan. Con `Té` o con `te`, el programa responde «No lo tenemos».

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe `té` en **Entradas** y pulsa **Ejecutar** y luego **Final**. Después cambia la respuesta por `pizza` y vuelve a ejecutar.

---

[← Ejercicio 1](01-tu-ficha-cafetera.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-que-queda-en-el-diccionario.md)
