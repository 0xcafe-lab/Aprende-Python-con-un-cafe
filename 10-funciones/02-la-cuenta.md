# Ejercicio 2 · La cuenta

**Episodio 10B · Ejercicio 2 de 4** · Tiempo orientativo: 6 minutos

## Enunciado

Unos clientes piden dos cosas; otros, tres. Escribe una función, `cuenta`, que reciba los precios, **sean los que sean**, y **devuelva** la suma. Que la devuelva, no que la muestre.

Ana ha tomado un café y un té: `2` y `1.5`. Luis, un café y dos de pan: `2`, `1` y `1`. Ya fuera de la función, muestra cuánto debe cada uno.

Así debe quedar:

```text
Ana: 3.5
Luis: 4
```

<details>
<summary>💡 Pista</summary>

Para recibir los datos que sean, un asterisco delante del parámetro: `*args`. Python los junta en una tupla, y una tupla se recorre con `for`. Te hace falta un `total` que empiece en cero. Y, al final, `return`.

</details>

## Cómo pensarlo

Sigue la cuenta de Luis. Entran tres precios, y el asterisco los junta en una tupla: `(2, 1, 1)`.

| Vuelta | `precio` | `total` después de sumar |
|:------:|:--------:|:------------------------:|
| — | — | `0` |
| 1 | `2` | `2` |
| 2 | `1` | `3` |
| 3 | `1` | `4` |

Ya no quedan precios, así que el programa sale del bucle. Y ahora, **solo ahora**, la función devuelve el total. `return` también es la puerta de salida: si está dentro del bucle, la función termina en el primer precio.

## Solución

```python
# El asterisco junta en una tupla todos los precios que lleguen.
def cuenta(*args):
    total = 0
    for precio in args:
        total = total + precio
    # A la altura del for: se devuelve cuando ya están todos sumados.
    return total

# La llamada va dentro del print: se muestra lo que devuelve.
print("Ana:", cuenta(2, 1.5))
print("Luis:", cuenta(2, 1, 1))
```

Salida:

```text
Ana: 3.5
Luis: 4
```

### También sirve con una lista

Si lo has hecho con una lista, está bien: sin asterisco, y con corchetes en cada llamada.

```python
def cuenta(precios):
    total = 0
    for precio in precios:
        total = total + precio
    return total

print("Ana:", cuenta([2, 1.5]))
print("Luis:", cuenta([2, 1, 1]))
```

Salida:

```text
Ana: 3.5
Luis: 4
```

## Fíjate

- **La misma función sirve con dos precios y con tres.** El `def` no cambia.
- ¿Te salen un `2` y un `2`? Tu `return` está dentro del bucle. Quítale cuatro espacios.
- ¿Te sale `None`? Falta el `return`, o has puesto un `print` en su lugar.
- `args` es el nombre de costumbre; lo que importa es el asterisco. Con `*precios` funciona igual.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y ve línea a línea con **Ejecutar** y **Adelante**. Busca el cuadro **TUPLA** y mira cómo crece `total` dentro del recuadro de la llamada. Después añade un cliente que pida cuatro cosas.

---

[← Ejercicio 1](01-la-funcion-que-se-despide.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-que-sale-de-la-funcion.md)
