# Ejercicio 2 · La línea inocente

**Episodio 11B · Ejercicio 2 de 4** · Tiempo orientativo: 5 minutos

## Enunciado

Este programa busca en la carta el precio de cada pedido. El primero sale bien; con el segundo, se para.

```python
precios = {"café": 2, "té": 1.5}
pedidos = ["café", "te"]
for pedido in pedidos:
    print(pedido, precios[pedido])
```

Esto es lo que sale en el tutor:

```text
café 2
✕ KeyError en la línea 4: 'te'
Esa clave no está en el diccionario.
```

Pero la línea 4 está bien escrita. Encuentra **dónde empezó el problema** y arréglalo cambiando una sola línea, que no sea la 4.

Así debe quedar:

```text
café 2
té 1.5
```

<details>
<summary>💡 Pista</summary>

Mira qué clave ha buscado Python: está al final del mensaje. Compárala con las de la carta, letra a letra. Y después pregúntate **de dónde ha salido**: ¿qué línea la ha metido en la caja `pedido`?

</details>

## Cómo pensarlo

Camina hacia atrás, desde donde saltó el error hasta donde nació:

1. **Línea 4.** Busca en la carta lo que guarda la caja `pedido`. ¿Y qué hay? `"te"`, sin tilde.
2. **Línea 3.** ¿Quién llenó esa caja? El `for`, que saca los pedidos de la lista.
3. **Línea 2.** La lista se escribió aquí, y falta una tilde. Aquí nació.

En la carta, la línea 1, la clave es `"té"`, con tilde. Tú lo entiendes igual; para Python son dos claves distintas.

## Solución

```python
precios = {"café": 2, "té": 1.5}

# Aquí nació el error: faltaba la tilde de "té".
pedidos = ["café", "té"]

# Estas dos líneas eran inocentes: no cambian.
for pedido in pedidos:
    print(pedido, precios[pedido])
```

Salida:

```text
café 2
té 1.5
```

## Fíjate

- **La línea marcada puede ser inocente.** El error saltó en la 4, pero nació en la 2.
- ¿Has quitado la tilde en la carta? El rojo también desaparece, pero ahora la carta está mal escrita, y fallará el próximo pedido que venga con su tilde.
- **Arregla el fallo donde nace, y no donde salta.**
- El primer pedido sale bien porque el programa se para justo al llegar al que falla. Lo que se ve antes del error también da pistas.

## Pruébalo

Copia el programa con el error en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y pulsa **Ejecutar** y luego **Final**. Compara en la pizarra los cuadros **LISTA** y **DICCIONARIO**. Después pulsa **Editar**, pon la tilde en la línea 2 y vuelve a ejecutar.

---

[← Ejercicio 1](01-tres-mensajes-y-ningun-programa.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-un-cafe-de-mas.md)
