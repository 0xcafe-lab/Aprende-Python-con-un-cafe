# Ejercicio 3 · ¿Qué queda en el diccionario?

**Episodio 9B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. El diccionario guarda cuántas tazas lleva cada persona: Ana, dos, y Leo, una. Después cambia tres veces y, al final, hay cuatro `print`. Apunta en un papel, **sin ejecutarlo**, qué muestra cada uno.

```python
tazas = {"Ana": 2, "Leo": 1}
tazas["Eva"] = 1
tazas["Ana"] = tazas["Ana"] + 1
del tazas["Leo"]
print(tazas)
print(len(tazas))
print("Leo" in tazas)
print(tazas.get("Leo", 0))
```

<details>
<summary>💡 Pista</summary>

Dibuja las parejas, una debajo de otra, y cámbialas línea a línea. En cada igual, pregúntate: **¿esta clave ya estaba o es nueva?**

</details>

## Cómo pensarlo

| Línea | Qué hace | Cómo queda |
|-------|----------|------------|
| `tazas = {...}` | Crea el diccionario | Ana 2, Leo 1 |
| `tazas["Eva"] = 1` | Eva no estaba: se añade | Ana 2, Leo 1, Eva 1 |
| `tazas["Ana"] = tazas["Ana"] + 1` | Ana sí estaba: tenía 2 y ahora guarda 3 | Ana 3, Leo 1, Eva 1 |
| `del tazas["Leo"]` | Se borra Leo, con su taza | Ana 3, Eva 1 |

Ahora, los cuatro `print`: el diccionario entero; cuántas parejas hay (había dos, entró una y salió otra: dos); si Leo está (no); y cuántas tazas lleva Leo. `get` no lo encuentra, así que responde lo que va detrás de la coma: `0`.

## Solución

```python
tazas = {"Ana": 2, "Leo": 1}
tazas["Eva"] = 1                   # clave nueva: se añade
tazas["Ana"] = tazas["Ana"] + 1    # ya existía: cambia de 2 a 3
del tazas["Leo"]                   # se va la pareja entera
print(tazas)                       # el diccionario entero
print(len(tazas))                  # cuántas parejas hay
print("Leo" in tazas)              # ¿está la clave "Leo"?
print(tazas.get("Leo", 0))         # no está: responde el 0
```

Salida:

```text
{'Ana': 3, 'Eva': 1}
2
False
0
```

## Fíjate

- Si apuntaste un `1` en la última línea, seguramente miraste el Leo del principio. **Con `del` se va la pareja entera:** la clave y el valor.
- Con corchetes, `tazas["Leo"]` daría un `KeyError` en esa última línea. Con `get`, no.
- `len` cuenta **parejas**, no tazas.
- Cuando dudes, **dibuja las parejas**.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y ve línea a línea con **Adelante**. Mira cómo cambia el cuadro **DICCIONARIO** en las líneas 2, 3 y 4.

---

[← Ejercicio 2](02-la-carta-que-responde.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
