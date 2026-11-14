# Estrategias

## Rejilla dinámica

Coloca niveles de compra por debajo del precio y de venta por encima, con una distancia fija en porcentaje. Gana cada vez que el precio oscila entre dos niveles y pierde si se aleja en una dirección sin volver.

Parámetros que importan:

- **Distancia**: menor que el 1 % solo tiene sentido en pares líquidos y con comisión de maker.
- **Capital por ciclo**: empieza por el 5 % del balance.
- **Niveles máximos**: 8-12. Más niveles sin capital proporcional solo diluye.

Detén la rejilla cuando el precio rompa el rango con volumen y la tendencia se sostenga más de dos horas.

## DCA escalonado

Compras por tramos a la baja y vendes en el rebote al precio medio. Sirve en pares con tendencia alcista de fondo, no en caídas estructurales.

## Arbitraje triangular

Compara el mismo par en tres exchanges y mide el spread neto de comisiones de entrada y salida. Si el neto no supera el 0,15 %, no compensa.

## Reglas de riesgo

1. Máximo dos rejillas simultáneas.
2. Pérdida diaria máxima del 3 %; al alcanzarla, se detiene todo.
3. Nunca dejes la rejilla con margen justo: el exchange liquida antes de que el precio rebote.
4. Revisa el spread medio del par antes de arrancar; por encima de 0,05 % la rejilla pierde sentido.

## Backtest

El modo simulación usa precios reales pero sin cola de ejecución, así que sobreestima ligeramente el resultado. Descuenta un 15 % del beneficio simulado para acercarte a la realidad.
