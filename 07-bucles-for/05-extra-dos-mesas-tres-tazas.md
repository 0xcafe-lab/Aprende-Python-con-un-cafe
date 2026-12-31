# Ejercicio extra · Dos mesas, tres tazas

**Episodio 7B · Ejercicio extra · opcional** · Tiempo orientativo: 6 minutos

## Enunciado

Para quien quiera más, algo nuevo: dentro de un `for` cabe cualquier cosa, también otro `for`. Se llaman **bucles anidados**.

En la cafetería hay dos mesas, y cada una ha pedido tres tazas. Muestra «Mesa 1» y sus tres tazas, «Mesa 2» y sus tres tazas y, al final, «Todo servido». Hazlo con dos `for`, uno dentro del otro.

Así debe quedar:

```text
Mesa 1
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Mesa 2
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Todo servido
```

<details>
<summary>💡 Pista</summary>

Piensa en un reloj: por cada hora, la aguja de los minutos da una vuelta entera. ¿Qué va despacio, como las horas? Las mesas: ese es el bucle de **fuera**. ¿Y qué va deprisa, como los minutos? Las tazas: ese va **dentro**, y su `print` lleva el doble de sangría, ocho espacios.

</details>

## Cómo pensarlo

Por cada vuelta del bucle de fuera, el de dentro **las da todas**:

| `mesa` | Primero muestra | `taza` pasa por | Tazas servidas |
|:------:|-----------------|:---------------:|:--------------:|
| `1` | `Mesa 1` | 1, 2 y 3 | 3 |
| `2` | `Mesa 2` | 1, 2 y 3, otra vez desde el principio | 6 |

La sangría dice de quién es cada línea:

- **Sin espacios:** se ejecuta una sola vez.
- **Cuatro espacios:** una vez por mesa.
- **Ocho espacios:** una vez por taza, en cada mesa.

## Solución

```python
# El bucle de fuera va despacio: una vuelta por mesa.
for mesa in range(1, 3):
    print("Mesa", mesa)
    # El de dentro va deprisa: tres vueltas por cada mesa.
    for taza in range(1, 4):
        print("Sirvo la taza", taza)

# Sin sangría: cuando ya no quedan mesas.
print("Todo servido")
```

Salida:

```text
Mesa 1
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Mesa 2
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Todo servido
```

## Fíjate

- **Las vueltas se multiplican:** 2 mesas × 3 tazas = 6 tazas.
- Cuando cambia la mesa, el bucle de dentro empieza de nuevo: `taza` vuelve a `1`.
- Cada bucle tiene su propia caja, `mesa` y `taza`. Así siempre sabes en qué mesa y en qué taza estás.
- Si `print("Mesa", mesa)` llevara ocho espacios y estuviera dentro del segundo `for`, el nombre de la mesa saldría con cada taza.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y pulsa **Ejecutar** y **Reproducir**. Sigue la flecha: se queda en el bucle de dentro hasta que no quedan tazas, y entonces sube al de fuera. Después cambia los números para servir tres mesas de cuatro tazas.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
