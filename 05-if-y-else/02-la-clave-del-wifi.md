# Ejercicio 2 · La clave del wifi

**Episodio 5B · Ejercicio 2 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

La cafetería tiene wifi, y su clave es «tostada». Pide la clave. Si es correcta, muestra «Conectado»; si no, «Clave incorrecta». Y **en los dos casos**, al final, «Disfruta de tu café».

Así debe quedar con la clave correcta:

```text
Clave del wifi: tostada
Conectado
Disfruta de tu café
```

<details>
<summary>💡 Pista</summary>

Esta vez comparas textos, así que `"tostada"` va entre comillas y no hace falta `int`. Y la última línea es para todos: **no lleva sangría**.

</details>

## Cómo pensarlo

1. **Una pregunta, una caja:** `clave`. Es un texto, así que no hay nada que convertir.
2. **La condición.** ¿`clave` es igual a `"tostada"`? Con **dos iguales**, porque preguntamos.
3. **El camino se parte en dos y se vuelve a juntar** en la última línea, que va pegada a la izquierda y se ejecuta siempre.

## Solución

```python
# La clave es un texto: no hace falta int.
clave = input("Clave del wifi: ")

# Dos iguales preguntan; un solo igual guardaría.
if clave == "tostada":
    print("Conectado")
else:
    print("Clave incorrecta")

# Sin sangría: ya está fuera del if, así que sale siempre.
print("Disfruta de tu café")
```

Salida con `tostada`:

```text
Clave del wifi: tostada
Conectado
Disfruta de tu café
```

Salida con `Tostada`, con mayúscula:

```text
Clave del wifi: Tostada
Clave incorrecta
Disfruta de tu café
```

## Fíjate

- **Dos iguales comparan letra a letra.** Para Python, `Tostada` y `tostada` son textos distintos. No sale ningún error: el programa toma el otro camino.
- Un espacio de más también cuenta: `"tostada "` no es igual a `"tostada"`.
- Si la última línea llevara sangría, formaría parte del `else` y solo saldría con la clave incorrecta. La sangría decide a qué camino pertenece cada línea.
- Esto es un ejercicio: en un programa de verdad, una clave no se escribe a la vista dentro del código.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe `tostada` en **Entradas** y pulsa **Ejecutar** y luego **Final**. Después prueba con `Tostada` y con cualquier otra palabra.

---

[← Ejercicio 1](01-quedan-tazas.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-por-que-camino-va.md)
