# Ejercicio extra · El código postal

**Episodio 3B · Ejercicio extra · opcional** · Tiempo orientativo: 3 minutos

## Enunciado

Para quien quiera más. Guarda el código postal `08001` en una variable llamada `codigo_postal` y muéstralo tal cual, **con su cero delante**.

Así debe quedar:

```text
08001
```

<details>
<summary>💡 Pista</summary>

Pregúntate si vas a hacer cuentas con ese dato. ¿Tiene sentido sumar dos códigos postales? Si no, quizá no es un número, aunque esté lleno de cifras.

</details>

## Cómo pensarlo

No todo lo que tiene cifras es un número. La pregunta que ayuda a decidir es: **¿voy a hacer cuentas con esto?**

- Las tazas que tomas al día, sí: es un número.
- Un código postal, no: es un texto hecho de cifras.

### El primer intento (que falla)

Lo normal es escribirlo como un número:

```python
codigo_postal = 08001
print(codigo_postal)
```

En el Python Tutor de 0xCAFE aparece:

```text
✕ Error de sintaxis en la línea 1: leading zeros in decimal integer literals are not permitted; use an 0o prefix for octal integers
Revisa la línea marcada y la de justo antes.
```

El mensaje sale en inglés y dice que un número entero no puede empezar por cero. Lo que cuenta después, sobre los números octales, puedes ignorarlo por ahora.

## Solución

```python
# Va entre comillas: es un texto, aunque solo tenga cifras.
codigo_postal = "08001"

print(codigo_postal)

# type lo confirma: es un str.
print(type(codigo_postal))
```

Salida:

```text
08001
<class 'str'>
```

La última línea no la pedía el enunciado: es solo para comprobar el tipo.

## Fíjate

- Con los **teléfonos** conviene hacer lo mismo: tienen cifras, pero no se suman ni se restan. Son texto.
- Quitar el cero (`codigo_postal = 8001`) hace desaparecer el error, pero entonces sale `8001`, que es otro código. Que no haya error no significa que esté bien.

## Pruébalo

Copia primero el intento que falla en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y lee el mensaje. Después pon las comillas y vuelve a ejecutar.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
