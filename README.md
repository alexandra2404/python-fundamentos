# Python: fundamentos

Ejercicios de Python del ciclo. Son programas de consola con los que practiqué variables, conversión de tipos, condicionales, bucles, funciones y control de errores con `try`/`except`.

| Programa | Qué hace | Qué practica |
|---|---|---|
| `cifrado_cesar.py` | Cifra un mensaje con el cifrado César y lo descifra para comprobarlo. | Funciones, `ord()`/`chr()`, módulo 26, validación de la entrada |
| `calculadora.py` | Calculadora con menú: suma, resta, multiplicación, potencia y tres tipos de división. | Bucles `while`, menús, `try`/`except`, evitar la división entre 0 |
| `adivina_el_numero.py` | El programa elige un número del 1 al 10 y tienes 5 intentos para adivinarlo. | `random`, bucles con contador |
| `tiempo_musica.py` | Calcula cuánto tiempo al día pasas escuchando música. | `input`, conversión a `int`/`float`, constantes, condicionales |

## Cómo ejecutarlos

Solo hace falta Python 3:

```bash
python3 cifrado_cesar.py
```

Ejemplo con el cifrado César y desplazamiento 3:

```
Mensaje original:  HOLA MUNDO
Mensaje cifrado:   KROD PXQGR
Mensaje descifrado (verificación): HOLA MUNDO
```
