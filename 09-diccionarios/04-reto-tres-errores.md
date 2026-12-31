# Ejercicio 4 · Reto: tres errores

**Episodio 9B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 6 minutos

## Enunciado

Este programa debería decir cuánto cuesta el té y, debajo, mostrar la carta entera, con un producto en cada línea. Tiene **tres errores**. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
precios = {"café": 2, "té" 1.5, "pan": 1}
print("El té cuesta", precios["Té"])
for nombre in precios:
    print(nombre, precios["nombre"])
```

Así debe quedar:

```text
El té cuesta 1.5
café 2
té 1.5
pan 1
```

<details>
<summary>💡 Pista</summary>

El primer error sale nada más pulsar Ejecutar, así que repasa las parejas. Los otros dos son `KeyError` y parecen iguales, pero no lo son: **lee bien qué clave ha buscado Python**.

</details>

## Cómo pensarlo

El círculo es el de siempre: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**.

Y cuando hay diccionarios, mira tres sitios:

1. **Las parejas.** Entre la clave y el valor, siempre dos puntos.
2. **Las letras.** Con una mayúscula de más, ya es otra clave.
3. **Las comillas.** Con comillas es un texto; sin comillas, una caja. ¿Cuál de los dos necesitas?

## Solución

```python
# Entre cada clave y su valor, dos puntos.
precios = {"café": 2, "té": 1.5, "pan": 1}

# La clave, escrita igual que en el diccionario: en minúscula.
print("El té cuesta", precios["té"])

for nombre in precios:
    # nombre va sin comillas: es la caja del bucle.
    print(nombre, precios[nombre])
```

Salida:

```text
El té cuesta 1.5
café 2
té 1.5
pan 1
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · Los dos puntos (línea 1)

En el Python Tutor de 0xCAFE aparece, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 1: ':' expected after dictionary key
Revisa la línea marcada y la de justo antes.
```

El mensaje, en inglés, dice que Python esperaba dos puntos después de una clave. Repasa las parejas: a `"té" 1.5` le faltan. **Arreglo:** `precios = {"café": 2, "té": 1.5, "pan": 1}`.

#### Vuelta 2 · La mayúscula (línea 2)

Ahora el programa arranca, pero se para:

```text
✕ KeyError en la línea 2: 'Té'
Esa clave no está en el diccionario.
```

Lee qué clave ha buscado: `'Té'`, con mayúscula. En el diccionario está en minúscula, y para Python son dos textos distintos. **Arreglo:** `print("El té cuesta", precios["té"])`.

#### Vuelta 3 · Las comillas (línea 4)

El té ya sale bien, pero hay otro `KeyError`:

```text
El té cuesta 1.5
✕ KeyError en la línea 4: 'nombre'
Esa clave no está en el diccionario.
```

Ahora la clave es `'nombre'`. ¿Vendemos algo que se llame «nombre»? No. Con comillas, Python busca justo esa palabra, y tú querías lo que hay **dentro de la caja** `nombre`. **Arreglo:** `print(nombre, precios[nombre])`.

Tres errores, tres vueltas.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `SyntaxError: ':' expected after dictionary key` |
| 2 | `KeyError: 'Té'` |
| 3 | `KeyError: 'nombre'` |

## Fíjate

- **El mismo error puede tener causas distintas.** Las vueltas 2 y 3 dan un `KeyError`, pero una es por una mayúscula y la otra, por unas comillas. La diferencia está en la clave que enseña el mensaje.
- Un `KeyError` siempre dice qué clave ha buscado Python. Compárala, letra a letra, con las del diccionario.
- En la línea 2, `"té"` sí lleva comillas, porque quieres justo esa clave. En la línea 4, `nombre` no las lleva, porque cambia en cada vuelta.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y haz tú las tres vueltas. Si el código queda en solo lectura, pulsa **Editar** para poder cambiarlo.

---

[← Ejercicio 3](03-que-queda-en-el-diccionario.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-escribe-tu-propia-carta.md)
