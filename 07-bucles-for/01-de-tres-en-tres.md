# Ejercicio 1 · De tres en tres

**Episodio 7B · Ejercicio 1 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

En cada bandeja caben tres tazas. Muestra cuántas tazas llevas después de llenar cada bandeja: 3, 6, 9 y 12. Al final, «Bandejas listas». Usa un `for` y un solo `print` dentro del bucle.

Así debe quedar:

```text
Tazas: 3
Tazas: 6
Tazas: 9
Tazas: 12
Bandejas listas
```

<details>
<summary>💡 Pista</summary>

Usa `range` con tres números: **dónde empieza, dónde se para y el paso**. Y cuidado con el final: el 12 tiene que entrar.

</details>

## Cómo pensarlo

Las tres preguntas de cualquier bucle:

1. **¿Cómo empieza?** → en `3`.
2. **¿Qué cambia en cada vuelta?** → suma tres.
3. **¿Hasta cuándo se repite?** → hasta el `12`, que también tiene que salir.

El final de `range` no entra. Por eso, según el número que escribas:

| Escribes | Salen | ¿Está bien? |
|----------|-------|:-----------:|
| `range(3, 12, 3)` | 3, 6 y 9 | No: falta el 12 |
| `range(3, 13, 3)` | 3, 6, 9 y 12 | Sí |
| `range(3, 16, 3)` | 3, 6, 9, 12 y 15 | No: sobra el 15 |

## Solución

```python
# Empieza en 3, se para antes del 13 y va de tres en tres.
for tazas in range(3, 13, 3):
    print("Tazas:", tazas)

# Sin sangría: sale una sola vez, al acabar el bucle.
print("Bandejas listas")
```

Salida:

```text
Tazas: 3
Tazas: 6
Tazas: 9
Tazas: 12
Bandejas listas
```

## Fíjate

- **El primero entra, el final no.** Con `12` como final se pierde la última bandeja.
- También sirven `14` y `15`, porque el siguiente salto cae justo en el 15 y el final no entra. `13` es el más fácil de leer: «hasta el 12, más uno».
- Aquí no hay que sumar a mano, como en un `while`: `for` cambia la caja `tazas` en cada vuelta.
- Al acabar, `tazas` guarda un `12`, el último número que entró.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y ve línea a línea con **Ejecutar** y **Adelante**. Mira cómo la caja `tazas` salta de tres en tres. Después cambia el `13` por un `12` y comprueba qué bandeja se pierde.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-la-tabla-de-multiplicar.md)
