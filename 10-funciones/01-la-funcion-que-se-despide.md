# Ejercicio 1 · La función que se despide

**Episodio 10B · Ejercicio 1 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Cuando alguien sale de tu cafetería, quieres decirle dos cosas: gracias, con su nombre, y «¡Vuelve pronto!». Escribe una función, `despedir`, que reciba el nombre y muestre esas dos líneas. Después, despide a Ana y a Luis. Cada texto se escribe **una sola vez**, dentro de la función.

Así debe quedar:

```text
Gracias, Ana
¡Vuelve pronto!
Gracias, Luis
¡Vuelve pronto!
```

<details>
<summary>💡 Pista</summary>

Son dos partes. Arriba, la función: `def`, el nombre y, entre paréntesis, la caja que espera el dato. Abajo, **pegadas a la izquierda**, las llamadas: una por cliente, con su nombre entre comillas.

</details>

## Cómo pensarlo

Piensa en una máquina:

1. **La placa** dice `despedir`. Es el nombre de la función.
2. **La ranura** se llama `nombre`. Por ahí entra el dato.
3. **Dentro** lleva dos pasos: dar las gracias y decir «¡Vuelve pronto!».

Con el `def` solo la has fabricado: todavía no sale nada. Cada llamada es pulsar el botón:

| Llamada | `nombre` guarda | Muestra |
|---------|-----------------|---------|
| `despedir("Ana")` | `"Ana"` | `Gracias, Ana` y `¡Vuelve pronto!` |
| `despedir("Luis")` | `"Luis"` | `Gracias, Luis` y `¡Vuelve pronto!` |

Una máquina, dos pulsaciones, cuatro líneas. Solo cambia lo que entra.

## Solución

```python
# Primero se define: de momento no sale nada.
def despedir(nombre):
    # nombre va sin comillas: es una caja.
    print("Gracias,", nombre)
    print("¡Vuelve pronto!")

# Después se llama, sin sangría: una vez por cliente.
despedir("Ana")
despedir("Luis")
```

Salida:

```text
Gracias, Ana
¡Vuelve pronto!
Gracias, Luis
¡Vuelve pronto!
```

¿Prefieres decir «¡Hasta mañana!»? Basta con cambiar una línea:

```python
def despedir(nombre):
    print("Gracias,", nombre)
    print("¡Hasta mañana!")

despedir("Ana")
despedir("Luis")
```

Salida:

```text
Gracias, Ana
¡Hasta mañana!
Gracias, Luis
¡Hasta mañana!
```

## Fíjate

- **Un solo cambio, y cambian las dos despedidas.** Para eso sirve escribir cada cosa una sola vez.
- ¿No te sale nada? Mira si las llamadas se han quedado dentro de la función, con sangría. Sácalas al margen.
- `nombre` va sin comillas en el `print`, porque es una caja. `"Ana"` las lleva en la llamada, porque es un texto.
- Primero se define y después se llama. Si pones la llamada antes del `def`, sale un `NameError`.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y ve línea a línea con **Ejecutar** y **Adelante**. Mira cómo cada llamada abre su propio recuadro, con su caja `nombre`, y cómo se cierra al terminar. Después añade una tercera despedida, con tu nombre.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-la-cuenta.md)
