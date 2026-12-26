# Ejercicio extra · La clave, hasta acertar

**Episodio 6B · Ejercicio extra · opcional** · Tiempo orientativo: 5 minutos

## Enunciado

Para quien quiera más. ¿Recuerdas la clave del wifi del episodio 5B? Era «tostada», y si fallabas no había otra oportunidad. Ahora el programa tiene que **volver a preguntar hasta que aciertes** y, al final, decir cuántos intentos has necesitado.

Así debe quedar si primero se falla dos veces:

```text
Clave del wifi: café
Clave incorrecta
Clave del wifi: Tostada
Clave incorrecta
Clave del wifi: tostada
Conectado
Intentos: 3
```

<details>
<summary>💡 Pista</summary>

Repite mientras la clave sea **distinta** de `"tostada"`; distinto se escribe `!=`. Hacen falta dos `input`: uno antes del `while`, para que la caja exista, y otro dentro, para que la respuesta pueda cambiar. Y una caja `intentos` que empieza en `1`.

</details>

## Cómo pensarlo

1. **¿Cómo empieza?** → se pide la clave una vez. Ya va un intento.
2. **¿Hasta cuándo se repite?** → mientras `clave` sea distinta de `"tostada"`.
3. **¿Qué cambia en cada vuelta?** → la clave, porque se vuelve a pedir, y `intentos`, que sube uno.

Cuando el programa sale del bucle, la clave es correcta seguro: si no lo fuera, seguiría dentro.

| Respuesta | ¿Distinta de `"tostada"`? | Qué pasa | `intentos` |
|-----------|:-------------------------:|----------|:----------:|
| `café` | `True` | «Clave incorrecta» y vuelve a preguntar | `1` → `2` |
| `Tostada` | `True` | «Clave incorrecta» y vuelve a preguntar | `2` → `3` |
| `tostada` | `False` | Sale del bucle: «Conectado» | `3` |

## Solución

```python
# El primer intento se hace antes del bucle.
intentos = 1
clave = input("Clave del wifi: ")

# != significa «distinto de».
while clave != "tostada":
    print("Clave incorrecta")
    # Volvemos a preguntar: así la condición puede cambiar.
    clave = input("Clave del wifi: ")
    intentos = intentos + 1

# Aquí solo se llega con la clave correcta.
print("Conectado")
print("Intentos:", intentos)
```

Entradas:

```text
café
Tostada
tostada
```

Salida:

```text
Clave del wifi: café
Clave incorrecta
Clave del wifi: Tostada
Clave incorrecta
Clave del wifi: tostada
Conectado
Intentos: 3
```

## Fíjate

- **Nadie sabe de antemano cuántas vueltas habrá:** depende de quien contesta. Para eso es perfecto `while`.
- Si aciertas a la primera, el bloque no se ejecuta nunca y sale `Intentos: 1`.
- Si se te olvida el `input` de dentro, la clave no cambia y el bucle no acaba nunca.
- En el tutor, la última línea de Entradas tiene que ser `tostada`. Si se acaban las respuestas antes de acertar, sale el aviso «Falta una entrada en la línea…».
- Guarda esta idea: preguntar hasta acertar y contar los intentos es la base del juego de adivinar el número, el mini proyecto del final de la temporada.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe las tres respuestas en **Entradas**, una por línea, y ve línea a línea con **Ejecutar** y **Adelante**. Después deja solo `tostada` y vuelve a ejecutar.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
