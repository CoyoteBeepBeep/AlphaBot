# Arquitectura

AlphaBot es una aplicación WinForms de un solo proceso. No hay servicio, ni tarea programada, ni telemetría propia.

```
AlphaBot.exe
├── Poller (2 s)        GET /ticker/bookTicker?symbols=[…]
├── Gráfico             ring buffer de 150 muestras por par
├── Motor de rejilla    evaluación por tick, sin hilo propio
└── Cliente firmado     HMAC-SHA256 con la clave del usuario
```

## Decisiones

- **HttpClient único** con timeout de 8 s y reintento exponencial: evita el bloqueo de la interfaz por un socket colgado.
- **Sin base de datos**: la configuración es un JSON cifrado con DPAPI y el registro son líneas de texto.
- **Sin hilos por estrategia**: un temporizador de UI evalúa la rejilla; con dos rejillas el coste es despreciable y el estado queda consistente.
- **Solo lectura pública** para el panel: los precios vienen del endpoint público, así que la app funciona sin clave.

## Límites

- Una instancia por usuario (mutex local).
- Ventana mínima 940×600; por debajo el panel derecho se oculta.
- El registro se rota a 5 MB.

## Qué no hace

- No mueve fondos ni hace retiradas.
- No opera en márgenes en monedas ni en opciones.
- No sincroniza ajustes entre equipos.
