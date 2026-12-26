# Ejercicio 2 · Pregunta y saluda

**Episodio 4B · Ejercicio 2 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Haz un programa que pregunte cómo te llamas y qué quieres tomar, y que muestre **en una sola línea** el nombre, la palabra «pidió» y la bebida.

Así debe quedar, si las respuestas son `Ana` y `café con leche`:

```text
¿Cómo te llamas? Ana
¿Qué quieres tomar? café con leche
Ana pidió café con leche
```

<details>
<summary>💡 Pista</summary>

Guarda cada respuesta en su caja, con `input`. Para juntarlo todo hay dos caminos. Con comas, Python pone los espacios. Con el `+`, los espacios los pones tú, dentro de las comillas.

</details>

## Cómo pensarlo

1. **Dos preguntas, dos cajas.** La primera respuesta cae en `nombre` y la segunda, en `bebida`.
2. **¿Hay que convertir algo?** No. Lo que devuelve `input` es texto, y aquí queremos textos.
3. **Se juntan las tres partes:** el nombre, la palabra «pidió» y la bebida.

## Solución

```python
# Cada input hace una pregunta y guarda la respuesta en su caja.
# El espacio del final separa la pregunta de la respuesta.
nombre = input("¿Cómo te llamas? ")
bebida = input("¿Qué quieres tomar? ")

# Con comas, Python pone un espacio entre cada parte.
print(nombre, "pidió", bebida)
```

Entradas:

```text
Ana
café con leche
```

Salida:

```text
¿Cómo te llamas? Ana
¿Qué quieres tomar? café con leche
Ana pidió café con leche
```

### La otra manera: con el `+`

Cambia solo la última línea y sale lo mismo:

```python
nombre = input("¿Cómo te llamas? ")
bebida = input("¿Qué quieres tomar? ")

# Con +, Python pega los textos tal cual: los espacios los pones tú.
print(nombre + " pidió " + bebida)
```

## Fíjate

- En `" pidió "` hay un espacio **antes y después** de la palabra, dentro de las comillas. Sin ellos saldría `Anapidiócafé con leche`.
- Las dos maneras son correctas. La coma es más cómoda; el `+` te deja decidir exactamente dónde va cada espacio.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/). Escribe en **Entradas** las dos respuestas, una por línea, pulsa **Ejecutar** y luego **Final**. Para cambiar las respuestas no hace falta pulsar Editar: cámbialas y vuelve a ejecutar.

---

[← Ejercicio 1](01-la-cuenta-del-cafe.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-que-sale.md)
