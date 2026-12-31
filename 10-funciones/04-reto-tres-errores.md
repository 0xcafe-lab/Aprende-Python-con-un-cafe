# Ejercicio 4 · Reto: tres errores

**Episodio 10B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 6 minutos

## Enunciado

Este programa cobra tres tazas, a 2 cada una, y debería mostrar una sola línea. Tiene **tres errores**, y uno de ellos no sale en rojo. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
def cobrar(tazas, precio)
    print(tazas * precio)

total = cobrar(3)
print("Total:", total)
```

Así debe quedar:

```text
Total: 6
```

<details>
<summary>💡 Pista</summary>

El primero sale nada más pulsar Ejecutar, así que repasa la línea del `def`. El segundo es un mensaje en inglés: léelo entero, porque te dice qué falta. Y el tercero no avisa: **compara lo que sale con lo que debería salir**.

</details>

## Cómo pensarlo

El círculo es el de siempre: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**. Y cuando no hay mensaje, comparas lo que sale con lo que esperabas.

Si hay funciones, mira tres sitios:

1. **El `def`.** Sus paréntesis y sus dos puntos.
2. **La llamada.** Un dato para cada parámetro.
3. **El final de la función.** ¿Enseña o devuelve?

## Solución

```python
# La línea del def lleva dos puntos al final.
def cobrar(tazas, precio):
    # return devuelve el resultado; print solo lo enseñaría.
    return tazas * precio

# Dos parámetros, dos datos.
total = cobrar(3, 2)
print("Total:", total)
```

Salida:

```text
Total: 6
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · Los dos puntos (línea 1)

En el Python Tutor de 0xCAFE aparece, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 1: falta «:» al final de la línea
Revisa la línea marcada y la de justo antes.
```

La línea del `def` lleva siempre dos puntos, como un `if`, un `for` o un `while`. **Arreglo:** `def cobrar(tazas, precio):`.

#### Vuelta 2 · El dato que falta (línea 4)

Ahora el programa arranca, pero se para en la llamada:

```text
✕ TypeError en la línea 4: cobrar() missing 1 required positional argument: 'precio'
Estás mezclando tipos que no encajan, como sumar un número y un texto.
```

El mensaje dice, en inglés, que a `cobrar` le falta un dato, y hasta te dice cuál: `'precio'`. La pista del tutor habla de mezclar tipos y aquí no ayuda, así que fíate del mensaje. El `def` espera dos datos y la llamada solo lleva uno. **Arreglo:** `total = cobrar(3, 2)`.

#### Vuelta 3 · Enseñar no es devolver (línea 2)

No sale nada en rojo, pero esperabas una línea y han salido dos:

```text
6
Total: None
```

El `6` es correcto, así que la cuenta está bien. Pero `total` guarda `None`, y eso pasa cuando una función **no devuelve nada**. Dentro hay un `print` donde va un `return`. **Arreglo:** `return tazas * precio`.

Tres errores, tres vueltas.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `SyntaxError: expected ':'` |
| 2 | `TypeError: cobrar() missing 1 required positional argument: 'precio'` |
| 3 | No hay mensaje: el programa termina, pero sale `Total: None` |

## Fíjate

- **Si sale `None`, busca el `return` que falta.**
- Con el `print` dentro, el `6` se ve en la salida, pero no llega a la caja `total`. Con `return`, llega y puedes usarlo después.
- El orden de los datos importa: el primero va a `tazas` y el segundo, a `precio`.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y haz tú las tres vueltas. Si el código queda en solo lectura, pulsa **Editar** para poder cambiarlo.

---

[← Ejercicio 3](03-que-sale-de-la-funcion.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-clientes-que-se-presentan.md)
