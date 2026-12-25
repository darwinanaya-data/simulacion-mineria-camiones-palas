# Simulación de camiones y palas en una mina a cielo abierto

Modelo de eventos discretos en Python (SimPy) que responde una pregunta: para mover más toneladas, ¿conviene comprar camiones o ampliar el taller?

**Todos los datos son ficticios.** Proyecto personal de aprendizaje.

## Resultado

| Escenario | Producción frente a la base | Camión esperando taller |
|---|---|---|
| Base: 24 camiones, 3 palas, 2 puestos de taller | 7.064 t/h | 9 % |
| +3 camiones | +429 t/h | 12 % |
| +1 puesto de taller | +457 t/h | 2 % |
| Reparaciones más rápidas | +625 t/h | 4 % |
| +3 camiones y +1 puesto | +970 t/h | 2 % |
| +1 punto de descargue | sin cambio claro | 9 % |
| Reparto 6-8-10 según distancia | sin cambio claro | 9 % |
| Cada camión al ciclo más corto | sin cambio claro | 7 % |

Un puesto más de taller produce casi lo mismo que tres camiones más, porque los camiones dañados dejan de esperar turno.

## Qué incluye

- Ciclo completo del camión, filas, fallas de camiones y palas, y un taller con puestos limitados.
- Disponibilidad, utilización, productividad y uso del tiempo.
- Prueba de 1 a 4 puestos de taller.
- 150 repeticiones por escenario, con intervalos de confianza del 95 %.
- Verificación contra un caso calculado a mano.
- Tres archivos CSV para construir un tablero en Tableau.

## Cómo ejecutarlo

Abre `simulacion_camiones_palas.ipynb` en Google Colab, quita el `#` de la línea de instalación y ejecuta todas las celdas.

## Límites

No incluye costos, turnos, clima, voladuras, combustible, repuestos ni reglas de mezcla. Para una operación real se debe calibrar con sus registros.

**Autor:** Darwin Anaya Acosta
