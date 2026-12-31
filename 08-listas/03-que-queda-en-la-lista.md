# Ejercicio 3 · ¿Qué queda en la lista?

**Episodio 8B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. La lista empieza con café, té y agua; después cambia tres veces y, al final, hay cuatro `print`. Apunta en un papel, **sin ejecutarlo**, qué muestra cada uno.

```python
notas = ["café", "té", "agua"]
notas.append("leche")
notas.remove("té")
notas.sort()
print(notas)
print(notas[0])
print(notas[-1])
print(len(notas))
```

<details>
<summary>💡 Pista</summary>

Dibuja la tira y cámbiala línea a línea. Y no mires las posiciones hasta el final, porque por el camino las notas se mueven.

</details>

## Cómo pensarlo

| Línea | Qué hace | Cómo queda la lista |
|-------|----------|---------------------|
| `notas = [...]` | Crea la lista | café, té, agua |
| `notas.append("leche")` | Añade al final | café, té, agua, leche |
| `notas.remove("té")` | Quita el té, y las demás se corren | café, agua, leche |
| `notas.sort()` | Ordena por el alfabeto | agua, café, leche |

Ahora sí, los cuatro `print`: la lista entera; la posición `0`, que es la primera; la posición `-1`, que es la última; y cuántas hay. Empezó con tres, entró una y salió otra: tres.

## Solución

```python
notas = ["café", "té", "agua"]
notas.append("leche")    # entra al final
notas.remove("té")       # sale el té, y las demás se corren
notas.sort()             # por orden alfabético
print(notas)             # la lista entera, con corchetes y comillas
print(notas[0])          # la primera
print(notas[-1])         # la última
print(len(notas))        # cuántas hay: 3 + 1 - 1
```

Salida:

```text
['agua', 'café', 'leche']
agua
leche
3
```

## Fíjate

- Si apuntaste `café` en la segunda línea, seguramente miraste la lista del principio. **`append`, `remove` y `sort` la cambian de verdad**, y cada `print` enseña cómo está en ese momento.
- Al mostrar una lista entera, Python escribe los textos con comillas simples. Al mostrar un solo valor, sin comillas.
- La longitud es `3`, pero la última posición es la `2`, porque se empieza a contar en cero. Con `-1` no tienes que hacer la cuenta.
- Cuando dudes, **dibuja la tira**.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y ve línea a línea con **Adelante**. Mira cómo cambia el cuadro **LISTA** después de cada una de las tres líneas.

---

[← Ejercicio 2](02-la-cuenta.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
