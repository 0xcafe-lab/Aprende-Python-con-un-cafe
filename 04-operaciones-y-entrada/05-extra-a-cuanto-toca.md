# Ejercicio extra · A cuánto toca

**Episodio 4B · Ejercicio extra · opcional** · Tiempo orientativo: 4 minutos

## Enunciado

Para quien quiera más. Pregunta el total de una cuenta, que puede llevar decimales, y cuántas personas son, y muestra lo que paga cada una.

Así debe quedar, con una cuenta de `18.6` entre `3` personas:

```text
Total de la cuenta: 18.6
¿Cuántas personas son? 3
Cada una paga 6.2
```

<details>
<summary>💡 Pista</summary>

El total puede llevar decimales, y para eso existe `float`. Las personas se cuentan enteras, y para eso, `int`. Y para repartir, la barra: `/`.

</details>

## Cómo pensarlo

1. **¿Qué pregunto?** Dos cosas, así que hacen falta dos `input` y dos cajas.
2. **¿De qué tipo es cada respuesta?** Las dos llegan como texto y hay que convertirlas:
   - el total puede llevar decimales → `float`;
   - las personas se cuentan de una en una → `int`.
3. **¿Qué cuenta hago?** Repartir es dividir: `total / personas`.

## Solución

```python
# Puede llevar decimales: lo convertimos con float.
total = float(input("Total de la cuenta: "))

# Las personas se cuentan enteras: int.
personas = int(input("¿Cuántas personas son? "))

# La cuenta se puede hacer dentro del propio print.
print("Cada una paga", total / personas)
```

Entradas:

```text
18.6
3
```

Salida:

```text
Total de la cuenta: 18.6
¿Cuántas personas son? 3
Cada una paga 6.2
```

## Fíjate

- **Al contestar, los decimales también van con punto.** Si escribes `18,6`, con coma, el tutor muestra:

  ```text
  ✕ ValueError en la línea 1: could not convert string to float: '18,6'
  El valor tiene el tipo correcto, pero no vale: por ejemplo, int('hola').
  ```

  Python no sabe convertir ese texto en un número.
- Con otras cantidades pueden salir muchos decimales. Por ejemplo, 10 entre 3 da `3.3333333333333335`. No es un fallo de tu programa: ese resultado no acaba nunca y Python lo corta.
- Si contestas que hay `0` personas, sale un error, porque no se puede dividir entre cero. En el episodio 5 aprenderás a comprobar cosas así antes de hacer la cuenta.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe `18.6` y `3` en **Entradas**, una por línea, y pulsa **Ejecutar** y luego **Final**. Después prueba con `18,6` y lee el mensaje.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
