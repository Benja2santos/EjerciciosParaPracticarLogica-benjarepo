# 🐍 Ejercicios de Python — Guía de práctica

> **Regla:** intentá resolverlos sin mirar soluciones. Si alguno te cuesta, podés pasar al siguiente y volver después.
>
> Marcá cada casillero `[x]` a medida que los vayas resolviendo. ✅

---

## 🟢 Nivel 1 — Básico: variables, entrada, salida y operaciones

- [ ] 1. Pedí al usuario su nombre y mostrá un saludo personalizado.
- [ ] 2. Pedí dos números y mostrá: suma, resta, multiplicación y división.
- [ ] 3. Pedí el nombre y la edad de una persona y mostrá: `"Hola Juan, tenés 20 años."`
- [ ] 4. Pedí el precio de un producto y la cantidad comprada. Calculá el total.
- [ ] 5. Pedí una cantidad de minutos y convertíla a horas y minutos. *Ejemplo: 135 → 2 horas y 15 minutos.*
- [ ] 6. Pedí los tres lados de un rectángulo y calculá: área y perímetro.
- [ ] 7. Pedí una temperatura en Celsius y convertíla a Fahrenheit.
- [ ] 8. Pedí dos números e intercambiá sus valores. *Ejemplo: antes a=5, b=10 → después a=10, b=5.*
- [ ] 9. Pedí una cantidad de segundos y convertíla a horas, minutos y segundos.
- [ ] 10. Pedí el sueldo de una persona y calculá cuánto cobraría después de un aumento del 15%.

---

## 🟡 Nivel 2 — Condicionales

- [ ] 11. Pedí un número e indicá si es positivo, negativo o cero.
- [ ] 12. Pedí un número e indicá si es par o impar.
- [ ] 13. Pedí la edad de una persona e indicá si es menor o mayor de edad.
- [ ] 14. Pedí dos números e indicá cuál es el mayor. Contemplá también si son iguales.
- [ ] 15. Pedí tres números y mostrálos ordenados de menor a mayor.
- [ ] 16. Pedí una nota del 1 al 10 e indicá si el alumno desaprobó, aprobó u obtuvo una nota excelente.
- [ ] 17. Pedí un año e indicá si es bisiesto.
- [ ] 18. Pedí tres lados e indicá si pueden formar un triángulo.
- [ ] 19. Pedí el precio de un producto. Si cuesta más de $50.000, aplicá un descuento del 10%. Mostrá el precio final.
- [ ] 20. Creá un programa que pida usuario y contraseña. Si ambos son correctos, mostrar `"Acceso permitido"`. De lo contrario, `"Acceso denegado"`.

---

## 🟠 Nivel 3 — Bucles

- [ ] 21. Mostrá los números del 1 al 100.
- [ ] 22. Mostrá los números pares del 1 al 100.
- [ ] 23. Pedí un número y mostrale su tabla de multiplicar del 1 al 10.
- [ ] 24. Pedí un número N y calculá la suma de todos los números desde 1 hasta N.
- [ ] 25. Pedí un número y calculá su factorial.
- [ ] 26. Pedí números al usuario hasta que ingrese 0. Al finalizar, mostrar: cantidad de números ingresados, suma total y promedio.
- [ ] 27. Pedí 10 números y determiná: mayor, menor y promedio.
- [ ] 28. Pedí un número y determiná cuántos dígitos tiene. *Ejemplo: 58392 → 5 dígitos.*
- [ ] 29. Pedí un número y mostrá sus dígitos invertidos. *Ejemplo: 12345 → 54321.*
- [ ] 30. Creá un programa que permita ingresar una contraseña hasta que sea correcta. Máximo 3 intentos.

---

## 🔵 Nivel 4 — Listas, strings y funciones

- [ ] 31. Pedí 10 números, guardalos en una lista y mostrá: lista completa, mayor, menor y promedio.
- [ ] 32. Dada una lista de números, creá otra lista que contenga solamente los números pares.
- [ ] 33. Pedí 5 nombres y guardalos en una lista. Después pedí un nombre y buscá si existe.
- [ ] 34. Contá cuántas veces aparece una determinada palabra dentro de una lista.
- [ ] 35. Pedí una frase y contá: cantidad de caracteres, cantidad de palabras y cantidad de vocales.
- [ ] 36. Pedí una palabra e indicá si es palíndromo. *Ejemplo: reconocer → sí, python → no.*
- [ ] 37. Creá una función `es_par(numero)` que devuelva `True` si el número es par y `False` si es impar.
- [ ] 38. Creá una función que reciba una lista y devuelva el número mayor sin utilizar `max()`.
- [ ] 39. Creá una función que reciba una lista y devuelva una nueva lista sin elementos repetidos.
- [ ] 40. Creá una función que reciba una frase y devuelva la palabra más larga.

---

## 🔴 Nivel 5 — Lógica y problemas más completos

- [ ] 41. **Cajero automático.** Programa con saldo inicial que permita: consultar saldo, depositar dinero, retirar dinero, salir. No debe permitir retirar más dinero del disponible.

- [ ] 42. **Adivinar el número.** El programa genera un número aleatorio entre 1 y 100. El usuario debe intentar adivinarlo. Después de cada intento indicar `"Es mayor"`, `"Es menor"` o `"Correcto"`. Al finalizar, mostrar la cantidad de intentos.

- [ ] 43. **Sistema de notas.** Pedir el nombre de 5 alumnos y sus notas. Al finalizar mostrar: alumno con mayor nota, alumno con menor nota, promedio general, cantidad de aprobados y cantidad de desaprobados.

- [ ] 44. **Carrito de compras.** El usuario puede agregar productos indicando nombre, precio y cantidad. Al finalizar, mostrar un resumen de la compra y el total.

- [ ] 45. **Contador de palabras.** Pedí una frase y mostrá: cantidad de palabras, palabra más larga, palabra más corta, cantidad de vocales, cantidad de números y cantidad de espacios.

- [ ] 46. **Cajero con menú.** Mejorá el ejercicio 41 agregando: contraseña, máximo 3 intentos, historial de operaciones (depósito, extracción, consulta de saldo, salir). El historial debería mostrar algo como:
  ```
  Depósito: +$20.000
  Extracción: -$5.000
  Depósito: +$10.000
  ```

- [ ] 47. **Sistema de empleados.** Lista de empleados con nombre, edad y sueldo. Debe permitir: agregar, mostrar, buscar, modificar sueldo, eliminar y mostrar el empleado con mayor sueldo.

- [ ] 48. **Sistema de stock.** Programa que maneje productos con nombre, precio y stock. Debe permitir: agregar producto, vender producto, reponer stock, consultar producto y mostrar productos sin stock. No permitir vender una cantidad superior al stock disponible.

- [ ] 49. **Piedra, papel o tijera.** Juego entre usuario y computadora con: elección del jugador, elección aleatoria de la computadora, determinar ganador, contador de victorias/derrotas/empates y opción para volver a jugar.

- [ ] 50. **Mini sistema completo — Gestor de tareas.** Cada tarea debe tener la siguiente estructura:
  ```python
  {
      "id": 1,
      "titulo": "Estudiar Python",
      "descripcion": "Practicar ejercicios",
      "completada": False
  }
  ```
  El programa debe permitir:
  1. Crear tarea
  2. Mostrar tareas
  3. Buscar tarea
  4. Completar tarea
  5. Eliminar tarea
  6. Salir

  💡 Intentá dividir el programa en funciones: `crear_tarea()`, `mostrar_tareas()`, `buscar_tarea()`, `completar_tarea()`, `eliminar_tarea()`.

---

## 🧭 Progresión recomendada

1. **Nivel 1** → aprender sintaxis básica
2. **Nivel 2** → aprender a tomar decisiones
3. **Nivel 3** → aprender a repetir procesos
4. **Nivel 4** → aprender a organizar código
5. **Nivel 5** → combinar todo para resolver problemas

💡 Resolvé los ejercicios 1–40 sin copiar soluciones, y usá los ejercicios 41–50 como simulacros de examen.
