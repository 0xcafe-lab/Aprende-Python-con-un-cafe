# Ejercicio 2 · La tabla de multiplicar

**Episodio 7B · Ejercicio 2 de 4** · Tiempo orientativo: 5 minutos

## Enunciado

Pregunta qué tabla de multiplicar quieres y muéstrala entera, del 1 al 10, con una multiplicación en cada línea.

Así debe quedar si la respuesta es `7`:

```text
¿Qué tabla quieres? 7
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
7 x 6 = 42
7 x 7 = 49
7 x 8 = 56
7 x 9 = 63
7 x 10 = 70
```

<details>
<summary>💡 Pista</summary>

Un mismo `print` puede mostrar varias cosas separadas por comas: cajas, textos y hasta una cuenta. Y acuérdate de que `input` siempre da un texto: conviértelo con `int`.

</details>

## Cómo pensarlo

Separa lo que cambia de lo que no:

1. **Lo que no cambia:** el 7. Se pregunta una sola vez, así que va **antes** del bucle.
2. **Lo que cambia:** el número por el que multiplicas, `n`, del 1 al 10 → `range(1, 11)`.
3. **Lo que se muestra en cada vuelta:** cinco cosas, separadas por comas.

| Qué | Cómo se escribe | En la primera vuelta |
|-----|-----------------|:--------------------:|
| La tabla | `tabla` | `7` |
| Una equis | `"x"` | `x` |
| El número de la vuelta | `n` | `1` |
| Un igual | `"="` | `=` |
| El resultado | `tabla * n` | `7` |

## Solución

```python
# Se pregunta una sola vez, antes del bucle.
tabla = int(input("¿Qué tabla quieres? "))

# Del 1 al 10: el 11 no entra.
for n in range(1, 11):
    # Los textos, entre comillas. Las cajas y la cuenta, sin ellas.
    print(tabla, "x", n, "=", tabla * n)
```

Salida con `7`:

```text
¿Qué tabla quieres? 7
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
7 x 6 = 42
7 x 7 = 49
7 x 8 = 56
7 x 9 = 63
7 x 10 = 70
```

## Fíjate

- **El mismo programa hace cualquier tabla.** Solo cambia la respuesta, no el código.
- `print` pone solo los espacios entre una cosa y la siguiente.
- Sin `int`, `tabla` sería el texto `"7"`, y Python no lo multiplica: lo repite. En la tercera línea saldría `7 x 3 = 777`, y sin ningún error.
- Si pones el `input` dentro del bucle, el programa pregunta la tabla diez veces.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe un `7` en **Entradas** y pulsa **Ejecutar** y luego **Final**. Después cambia el `7` por un `9` y vuelve a ejecutar: otra tabla entera sin tocar el código.

---

[← Ejercicio 1](01-de-tres-en-tres.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-que-numeros-salen.md)
