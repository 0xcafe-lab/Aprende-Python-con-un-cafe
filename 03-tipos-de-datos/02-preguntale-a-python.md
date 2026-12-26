# Ejercicio 2 · Pregúntale a Python

**Episodio 3B · Ejercicio 2 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Usa la misma ficha del ejercicio 1, pero ahora no queremos ver los datos, sino **sus tipos**. Haz que Python muestre de qué tipo es cada una de las cuatro variables.

Las cuatro primeras líneas no se tocan:

```python
nombre = "Ana"
tazas = 2
precio = 1.25
con_leche = True
```

Así debe quedar:

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

<details>
<summary>💡 Pista</summary>

`type` mira dentro de la caja y dice de qué tipo es lo que hay. Pero para verlo en la salida necesitas `print` por fuera. Se abren dos paréntesis, así que al final se cierran dos.

</details>

## Cómo pensarlo

`print(type(tazas))` se lee **de dentro hacia fuera**:

1. `tazas` → Python abre la caja y encuentra un `2`.
2. `type(...)` → mira ese `2` y responde: es un entero.
3. `print(...)` → muestra la respuesta.

Con las otras tres cajas se hace lo mismo, una línea para cada una.

## Solución

```python
# La ficha del ejercicio 1, sin cambios.
nombre = "Ana"
tazas = 2
precio = 1.25
con_leche = True

# type pregunta el tipo; print muestra la respuesta.
print(type(nombre))
print(type(tazas))
print(type(precio))
print(type(con_leche))
```

Salida:

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

La palabra `class` puedes leerla como «tipo»:

| Python dice | Significa |
|:-----------:|-----------|
| `str` | texto |
| `int` | número entero |
| `float` | número con decimales |
| `bool` | verdadero o falso |

## Fíjate

- Si escribes solo `type(nombre)`, sin `print`, el programa no da error, pero tampoco muestra nada.
- Si te falta un paréntesis al final, sale un error de sintaxis. Cuenta los que abres y los que cierras: tienen que ser los mismos.
- Dentro de `type` va la etiqueta **sin comillas**. `type("tazas")` respondería siempre `str`, porque `"tazas"` es un texto.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y luego **Final**. Después pulsa **Editar**, cambia `tazas = 2` por `tazas = "2"` y mira qué tipo sale ahora.

---

[← Ejercicio 1](01-tu-ficha-cafetera.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-que-tipo-sale.md)
