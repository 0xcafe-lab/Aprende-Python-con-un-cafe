# Ejercicio 4 · Reto: tres errores

**Episodio 3B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 5 minutos

## Enunciado

Este programa tiene **tres errores**, los tres relacionados con los tipos. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
bebida = café
precio = 1,75
con_leche = true
print(bebida)
print(precio)
print(con_leche)
```

Así debe quedar:

```text
café
1.75
True
```

<details>
<summary>💡 Pista</summary>

Dos errores los verás en rojo, de uno en uno. **El tercero no avisa**: el programa termina sin quejarse. Por eso, compara tu salida con la que debe salir, letra por letra y número por número.

</details>

## Cómo pensarlo

Ya conoces el círculo: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**. Hoy se añade una parada: cuando ya no haya errores en rojo, **revisa si sale lo que esperabas**.

Y con los tipos, hazte tres preguntas:

1. Si es texto, **¿tiene comillas?**
2. Si es `True` o `False`, **¿empieza con mayúscula?**
3. Si es decimal, **¿lleva punto?**

## Solución

```python
# Es un texto, así que va entre comillas.
bebida = "café"

# Los decimales van con punto, no con coma.
precio = 1.75

# True lleva la primera letra en mayúscula.
con_leche = True

print(bebida)
print(precio)
print(con_leche)
```

Salida:

```text
café
1.75
True
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · Las comillas (línea 1)

Ejecutas el programa tal como está. En el Python Tutor de 0xCAFE aparece:

```text
✕ NameError en la línea 1: name 'café' is not defined
Usas un nombre que no existe todavía. ¿Está bien escrito? ¿Le has dado valor antes?
```

Sin comillas, Python cree que `café` es la etiqueta de otra caja. La busca, y no existe. **Arreglo:** poner las comillas, `bebida = "café"`.

#### Vuelta 2 · La mayúscula (línea 3)

```text
✕ NameError en la línea 3: name 'true' is not defined
Usas un nombre que no existe todavía. ¿Está bien escrito? ¿Le has dado valor antes?
```

La pista pregunta «¿Está bien escrito?», y no lo está: `True` lleva la T mayúscula. Con minúscula, Python cree que es una caja. **Arreglo:** `con_leche = True`.

Antes de seguir, mira la pizarra del tutor: en `precio` hay algo raro.

#### Vuelta 3 · La coma que no avisa (línea 2)

Ya no hay nada en rojo, pero la salida no es la que se pedía:

```text
café
(1, 75)
True
```

Para Python, la coma **separa cosas**. No ha guardado un número con decimales, sino dos números: el 1 y el 75. (A un grupo de valores así se le llama *tupla*, y por eso el tutor escribe esa palabra en la pizarra. No hace falta que la recuerdes ahora). **Arreglo:** cambiar la coma por un punto, `precio = 1.75`.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto: un bloque que empieza por `Traceback`. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `NameError: name 'café' is not defined` |
| 2 | `NameError: name 'true' is not defined. Did you mean: 'True'?` |
| 3 | No hay mensaje: sale `(1, 75)` en lugar de `1.75` |

Según tu versión de Python, la sugerencia «Did you mean» puede no aparecer.

## Fíjate

- **Que un programa no dé errores no significa que esté bien.** Compara siempre la salida con lo que esperabas.
- El error de la línea 2 estaba ahí desde el principio, pero Python nunca se quejó de él: para Python, `1,75` es algo correcto. Solo tú sabes que querías un precio.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y haz tú las tres vueltas. Después de cada ejecución, pulsa **Editar** para poder cambiar el código.

---

[← Ejercicio 3](03-que-tipo-sale.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-codigo-postal.md)
