# Ejercicio 1 · Tu ficha cafetera

**Episodio 9B · Ejercicio 1 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Crea un diccionario con dos parejas: tu nombre y tu bebida favorita. Debajo, **en otra línea**, añade una tercera: cuántas tazas tomas al día. Después, con un `for`, muestra la ficha entera, un dato en cada línea. Usa un solo `print`, dentro del bucle.

Este es un ejemplo; el tuyo tendrá tus datos:

```text
nombre Ana
bebida té
tazas 3
```

<details>
<summary>💡 Pista</summary>

Para añadir una pareja no hace falta nada especial: corchetes con la clave nueva, un igual y el valor. Y dentro del `for`, recuerda: en cada vuelta te llega **la clave**, y con la clave pides el valor.

</details>

## Cómo pensarlo

Son tres partes:

1. **El diccionario,** con dos parejas: `"nombre"` y `"bebida"`.
2. **La pareja nueva.** Como la clave `"tazas"` no está, Python la añade al final.
3. **El recorrido.** En cada vuelta, una clave pasa a la caja `dato`. Con ella muestras dos cosas: la clave, que ya la tienes, y su valor, que se lo pides a la ficha.

| Vuelta | `dato` (la clave) | `ficha[dato]` (el valor) | Muestra |
|:------:|-------------------|--------------------------|---------|
| 1 | `"nombre"` | `"Ana"` | `nombre Ana` |
| 2 | `"bebida"` | `"té"` | `bebida té` |
| 3 | `"tazas"` | `3` | `tazas 3` |

## Solución

```python
# Llaves, y en cada pareja: clave, dos puntos y valor.
ficha = {"nombre": "Ana", "bebida": "té"}

# La clave "tazas" no existe todavía: se añade.
ficha["tazas"] = 3

# for recorre las claves. dato va sin comillas: es una caja.
for dato in ficha:
    print(dato, ficha[dato])
```

Salida:

```text
nombre Ana
bebida té
tazas 3
```

¿Y si Ana se pasa al café? Una línea más antes del bucle:

```python
ficha = {"nombre": "Ana", "bebida": "té"}
ficha["tazas"] = 3

# La clave "bebida" ya existe: no se añade nada, solo cambia su valor.
ficha["bebida"] = "café"

for dato in ficha:
    print(dato, ficha[dato])
```

Salida:

```text
nombre Ana
bebida café
tazas 3
```

## Fíjate

- **El mismo igual hace dos cosas.** Si la clave no existe, se añade; si ya existe, cambia su valor. Por eso siguen siendo tres líneas.
- `ficha[dato]` va **sin comillas**, porque `dato` es una caja. Con comillas, Python buscaría una clave que se llame `dato`, y daría un `KeyError`.
- Con el `for`, el programa sigue bien cuando la ficha crece. Con un `print` por cada dato, habría que añadir uno más cada vez.

## Pruébalo

Escribe tu ficha en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y ve línea a línea con **Ejecutar** y **Adelante**. Mira cómo aparece la fila nueva en el cuadro **DICCIONARIO**. Después pulsa **Editar**, cambia tu bebida favorita en una línea aparte y vuelve a ejecutar.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-la-carta-que-responde.md)
