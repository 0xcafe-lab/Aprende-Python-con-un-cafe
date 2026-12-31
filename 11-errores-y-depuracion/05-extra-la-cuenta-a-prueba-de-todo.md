# Ejercicio extra · La cuenta a prueba de todo

**Episodio 11B · Ejercicio extra · opcional** · Tiempo orientativo: 8 minutos

## Enunciado

Para quien quiera más. Una cuenta de 12 se reparte entre la gente de la mesa:

```python
cuenta = 12
gente = int(input("¿Cuántos son? "))
print("Cada uno:", cuenta / gente)
```

Si escriben un `4`, funciona. Si escriben `cuatro`, con letras, sale un error. Y si escriben un `0`, sale otro distinto. Con `try` y `except`, haz que el programa responda con calma en los dos casos, **cada uno con su frase**.

Así debe quedar con `4`:

```text
¿Cuántos son? 4
Cada uno: 3.0
```

Con `cuatro`:

```text
¿Cuántos son? cuatro
Escribe un número, como 4
```

Y con `0`:

```text
¿Cuántos son? 0
No hay nadie en la mesa
```

<details>
<summary>💡 Pista</summary>

Primero, ejecuta el programa con cada respuesta y **apunta el nombre de los dos errores**. Dentro del `try` va todo lo que puede fallar: la pregunta y la división. Y debajo puedes poner dos `except`, uno detrás de otro, cada uno con su error.

</details>

## Cómo pensarlo

Primero, los nombres. Así falla el programa de partida:

| Respuesta | Error en el tutor | Qué ha pasado |
|-----------|-------------------|---------------|
| `cuatro` | `ValueError en la línea 2` | `int` no puede convertir ese texto |
| `0` | `ZeroDivisionError en la línea 3` | No se puede dividir entre cero |

Y ahora, el camino de cada respuesta:

- **`4`:** nada falla. Se hace todo el `try` y se saltan los dos `except`.
- **`cuatro`:** falla la pregunta. Salta al `except ValueError`.
- **`0`:** la pregunta va bien, pero falla la división. Salta al `except ZeroDivisionError`.

## Solución

```python
cuenta = 12

# Dentro del try, todo lo que puede fallar.
try:
    gente = int(input("¿Cuántos son? "))
    print("Cada uno:", cuenta / gente)
# Han escrito algo que no es un número entero.
except ValueError:
    print("Escribe un número, como 4")
# Han escrito un cero.
except ZeroDivisionError:
    print("No hay nadie en la mesa")
```

Salida con `4`:

```text
¿Cuántos son? 4
Cada uno: 3.0
```

Salida con `cuatro`:

```text
¿Cuántos son? cuatro
Escribe un número, como 4
```

Salida con `0`:

```text
¿Cuántos son? 0
No hay nadie en la mesa
```

## Fíjate

- **Cada error, con su respuesta.** Python mira los `except` de arriba abajo y entra solo en el que lleva el nombre de ese error.
- **No uses un `except:` a secas, que lo tape todo.** También taparía tus propios fallos, como un nombre mal escrito, y no te enterarías.
- Sale `3.0`, y no `3`, porque dividir con `/` da siempre un número con decimales.
- Cuando algo falla dentro del `try`, el resto del `try` ya no se hace. Por eso con `cuatro` no llega a dividir.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y ejecútala tres veces, cambiando solo la caja **Entradas**: `4`, `cuatro` y `0`. Con **Adelante** verás a qué `except` salta la flecha en cada caso.

---

[← Ejercicio 4](04-reto-un-fallo-de-cada-clase.md) · [Índice del episodio](README.md)
