# Ejercicio extra · Clientes que se presentan

**Episodio 10B · Ejercicio extra · opcional** · Tiempo orientativo: 8 minutos

## Enunciado

Para quien quiera más. Escribe una clase, `Cliente`. Cada cliente nace con su nombre y tiene una función, `saludar`, que dice «Hola, soy» y su nombre. Después, crea dos clientes, Ana y Luis, y haz que saluden los dos.

Se parece a las mesas del episodio 10, con una diferencia: aquí, `__init__` recibe un dato.

Así debe quedar:

```text
Hola, soy Ana
Hola, soy Luis
```

<details>
<summary>💡 Pista</summary>

Son dos funciones, y las dos empiezan por `self`. `__init__` recibe además el nombre y lo guarda en `self.nombre`. `saludar` no necesita más datos: cada cliente ya lleva el suyo.

</details>

## Cómo pensarlo

La clase es el plano; `ana` y `luis` son los clientes que salen de él.

1. **Nacer.** `Cliente("Ana")` llama a `__init__`, que guarda el nombre en el cliente.
2. **Saludar.** `ana.saludar()` usa el nombre que ese cliente ya lleva.

`self` es el cliente que está actuando en ese momento:

| Línea | `self` es | Qué pasa |
|-------|-----------|----------|
| `ana = Cliente("Ana")` | el cliente nuevo | guarda `"Ana"` en su `nombre` |
| `luis = Cliente("Luis")` | otro cliente nuevo | guarda `"Luis"` en su `nombre` |
| `ana.saludar()` | `ana` | `Hola, soy Ana` |
| `luis.saludar()` | `luis` | `Hola, soy Luis` |

## Solución

```python
class Cliente:
    # Se ejecuta sola cada vez que nace un cliente.
    def __init__(self, nombre):
        # A la derecha, el dato que entra. A la izquierda, lo que guarda el cliente.
        self.nombre = nombre

    def saludar(self):
        print("Hola, soy", self.nombre)

# Dos clientes del mismo plano, cada uno con su nombre.
ana = Cliente("Ana")
luis = Cliente("Luis")

ana.saludar()
luis.saludar()
```

Salida:

```text
Hola, soy Ana
Hola, soy Luis
```

## Fíjate

- **`self.nombre = nombre` parece un trabalenguas, pero son dos cajas distintas.** `nombre` es el dato que entra y desaparece al terminar `__init__`; `self.nombre` se queda en el cliente.
- Al llamar no se escribe `self`: en `ana.saludar()`, Python lo pone por ti. Es lo que va delante del punto.
- ¿Te sale un `NameError`? Mira si en `saludar` has escrito `nombre` a secas, sin `self.` delante.
- `__init__` lleva dos guiones bajos a cada lado.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y pulsa **Ejecutar** y **Reproducir**. Mira cómo nacen los dos cuadros **INSTANCIA** y a cuál llega la flecha de `self` en cada saludo. Después crea un tercer cliente con tu nombre.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
