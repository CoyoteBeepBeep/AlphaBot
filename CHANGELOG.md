# Historial de cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).
Versionado [SemVer](https://semver.org/lang/es/).

## [2.1.1] - 2026-12-14

### Corregido
- Sustituye la compilación de prueba 2.1.0.
- El instalador ya no abre el terminal antes de que el motor termine de cargar.

## [2.1.0] - 2026-12-12

### Añadido
- Tres configuraciones de rejilla para BTC, ETH y SOL en `pack/Ajustes`.
- Guía de creación de API key con permisos mínimos.

### Cambiado
- El panel recalcula el spread medio de los últimos 30 s en lugar de la última lectura.
- La rejilla respeta el paso mínimo del exchange al redondear cantidades.

### Corregido
- **#28** El botón «Detener» no desactivaba la rejilla si el libro quedaba vacío.
- Los niveles se solapaban al reconectar después de una caída de red.
- El contador de operaciones se reiniciaba al cambiar de par.

## [2.0.1] - 2026-11-27

### Corregido
- **#24** Cierre inesperado al cambiar de exchange con una rejilla activa.
- El gráfico no se redimensionaba con la ventana en pantallas de 125 % de escala.

## [2.0.0] - 2026-11-14

### Añadido
- Arbitraje triangular con comparación entre tres exchanges.
- Modo simulación sobre precios públicos, sin clave.
- Registro de operaciones por sesión.

### Cambiado
- Interfaz reescrita; se elimina la pestaña de configuración antigua.
- Los pares se guardan en la watchlist y ya no se piden en cada arranque.

### Corregido
- **#19** Fugas de memoria al dejar el panel abierto más de 6 h.

## [1.9.2] - 2026-10-30

### Corregido
- **#17** Error de IP no autorizada al rotar la clave de API.
- La etiqueta de spread mostraba el valor absoluto en pares con quote BTC.

## [1.9.0] - 2026-10-09

### Añadido
- Soporte de BingX.
- Aviso cuando el spread supera el umbral configurado.

### Cambiado
- Tiempo de reintento de red de 5 s a 8 s.

## [1.8.3] - 2026-09-21

### Corregido
- **#12** No se podía pegar la clave con el portapapeles en modo oscuro.
- El instalador dejaba el acceso del escritorio aunque se desmarcara.

## [1.8.0] - 2026-09-02

### Añadido
- Primera versión pública con rejilla simple y dos exchanges.
