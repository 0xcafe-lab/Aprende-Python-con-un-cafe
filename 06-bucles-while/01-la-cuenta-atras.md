# Ejercicio 1 · La cuenta atrás

**Episodio 6B · Ejercicio 1 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

La cafetera tarda tres minutos. Haz un programa que muestre la cuenta atrás, del 3 al 1, y que al terminar diga «¡Café listo!». Usa un solo `print` para los minutos, dentro de un `while`.

Así debe quedar:

```text
Minutos: 3
Minutos: 2
Minutos: 1
¡Café listo!
```

<details>
<summary>💡 Pista</summary>

Se parece mucho al programa de los sorbos del episodio 6. Empieza con un `3` en la caja `minutos`, repite **mientras** queden minutos y, en cada vuelta, resta uno. «¡Café listo!» va fuera del bucle: sin sangría.

</details>

## Cómo pensarlo

Para escribir un bucle hacen falta tres cosas:

1. **¿Cómo empieza?** → `minutos` guarda un `3`.
2. **¿Hasta cuándo se repite?** → mientras `minutos` sea mayor que cero.
3. **¿Qué cambia en cada vuelta?** → `minutos` baja uno.

Y así va la caja, vuelta a vuelta:

| Vuelta | ¿`minutos > 0`? | Muestra | `minutos` después de restar |
|:------:|:---------------:|---------|:---------------------------:|
| 1 | `3 > 0` → `True` | `Minutos: 3` | `2` |
| 2 | `2 > 0` → `True` | `Minutos: 2` | `1` |
| 3 | `1 > 0` → `True` | `Minutos: 1` | `0` |
| — | `0 > 0` → `False` | sale del bucle | `0` |

## Solución

```python
# Cómo empieza: tres minutos.
minutos = 3

# Mientras queden minutos, se repite lo que lleva sangría.
while minutos > 0:
    print("Minutos:", minutos)
    # Lo que cambia en cada vuelta: queda un minuto menos.
    minutos = minutos - 1

# Sin sangría: sale una sola vez, al acabar el bucle.
print("¡Café listo!")
```

Salida:

```text
Minutos: 3
Minutos: 2
Minutos: 1
¡Café listo!
```

## Fíjate

- `minutos = minutos - 1` se lee empezando por la derecha: Python mira lo que hay en la caja, le resta uno y guarda el resultado en la misma caja.
- **El orden dentro del bucle importa.** Si restas antes de mostrar, sale `2`, `1` y `0`.
- Para contar desde diez solo hay que cambiar la primera línea: `minutos = 10`.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y ve línea a línea con **Ejecutar** y **Adelante**. Mira cómo la flecha vuelve a subir a la línea del `while` después de cada resta.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-sirve-las-tazas.md)
