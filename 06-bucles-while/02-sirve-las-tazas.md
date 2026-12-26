# Ejercicio 2 · Sirve las tazas

**Episodio 6B · Ejercicio 2 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Pregunta cuántas tazas hay que servir y sírvelas de una en una, con su número. Al terminar, muestra «Todas servidas».

Así debe quedar si la respuesta es `3`:

```text
¿Cuántas tazas? 3
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Todas servidas
```

<details>
<summary>💡 Pista</summary>

Necesitas dos cajas: `tazas`, con las que te piden (conviértela con `int`), y `servida`, con el número de la taza que toca, que empieza en `1`. Repite mientras `servida` sea **menor o igual** que `tazas`.

</details>

## Cómo pensarlo

Las tres preguntas de cualquier bucle:

1. **¿Cómo empieza?** → `servida` guarda un `1`, porque la primera taza es la 1.
2. **¿Hasta cuándo se repite?** → mientras `servida` sea menor o igual que `tazas`.
3. **¿Qué cambia en cada vuelta?** → `servida` sube uno.

`tazas` no cambia nunca: solo marca hasta dónde hay que llegar.

## Solución

```python
# Hasta dónde hay que contar: lo decide quien usa el programa.
tazas = int(input("¿Cuántas tazas? "))

# La taza que toca servir. Empezamos por la 1.
servida = 1

# Con <=, la última taza también cuenta.
while servida <= tazas:
    print("Sirvo la taza", servida)
    # Pasamos a la siguiente.
    servida = servida + 1

print("Todas servidas")
```

Salida con `3`:

```text
¿Cuántas tazas? 3
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Todas servidas
```

Salida con `0`:

```text
¿Cuántas tazas? 0
Todas servidas
```

## Fíjate

- **El borde de la condición.** Con `<` en lugar de `<=`, faltaría la última taza. Si a un bucle le sobra o le falta una vuelta, empieza por mirar ese signo.
- **Al acabar, `servida` vale 4**, no 3: es el primer número que ya no cumple la condición.
- Con un `0`, la condición da `False` a la primera y el bloque no se ejecuta ni una vez.
- El mismo programa sirve para 3 tazas o para 100, y no hay que escribir ni una línea más.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe un `3` en **Entradas** y pulsa **Ejecutar** y luego **Final**. Después prueba con `10` y con `0`: basta con cambiar la caja Entradas y volver a ejecutar.

---

[← Ejercicio 1](01-la-cuenta-atras.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-cuantas-vueltas.md)
