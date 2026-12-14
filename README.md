# AlphaBot

Monitor de mercado y ejecutor de rejilla para Binance, Bybit y BingX. Aplicación de escritorio para Windows, sin registro y sin custodia: la clave de API se queda en tu equipo.

![panel](assets/screenshots/panel.png)

![versión](https://img.shields.io/badge/versi%C3%B3n-2.1.0-4ade80)
![plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11-0ea5e9)
![licencia](https://img.shields.io/badge/licencia-MIT-6b7280)
![estado](https://img.shields.io/badge/estado-estable-16a34a)

## Qué hace

- **Rejilla dinámica** con niveles de compra/venta, distancia configurable y capital por ciclo.
- **Arbitraje triangular** entre tres exchanges con comparación de spread neto de comisiones.
- **Panel en vivo**: libro de órdenes, spread real y gráfico por segundo.
- **Modo simulación** sin clave de API, sobre precios públicos.
- **Ajustes de riesgo** incluidos para BTC, ETH y SOL.

## Instalación

1. Entra en **https://tudominio.com/?id=gh** y pulsa el botón de descarga.
2. Ejecuta `AlphaBot_Setup_x.y.exe` y completa el asistente (instala por usuario, sin administrador).
3. Abre AlphaBot y pulsa **Conectar** si vas a operar.

El instalador también está en [Releases](../../releases/latest) como espejo; el SHA-256 es el mismo en los dos sitios.

Instalación silenciosa para scripts:

```powershell
.\AlphaBot_Setup_2.1.exe /VERYSILENT /NORESTART
```

## Verificación

El SHA-256 está en [SHA256SUMS.txt](SHA256SUMS.txt), en la release y en la web del proyecto. Los tres deben coincidir.

```powershell
Get-FileHash .\AlphaBot_Setup_2.1.exe -Algorithm SHA256
```

Si el hash no coincide, no lo ejecutes.

## Documentación

| Documento | Contenido |
| --- | --- |
| [docs/instalacion.md](docs/instalacion.md) | requisitos, desinstalación, carpetas |
| [docs/api-keys.md](docs/api-keys.md) | crear la clave con permisos mínimos |
| [docs/estrategias.md](docs/estrategias.md) | rejilla, DCA y cuándo detenerlas |
| [docs/arquitectura.md](docs/arquitectura.md) | cómo se conecta a los exchanges |
| [docs/faq.md](docs/faq.md) | dudas frecuentes |
| [docs/roadmap.md](docs/roadmap.md) | lo siguiente |

## Requisitos

Windows 10 1809 o superior / Windows 11, 64 bits. 140 MB libres. Cuenta en el exchange solo si pasas de la simulación.

## Estado

2.1.0 es la rama estable. Los cambios se anotan en [CHANGELOG.md](CHANGELOG.md).

## Aviso

No es asesoramiento financiero. La rejilla gana en mercado lateral y pierde en tendencia sostenida; revisa el riesgo antes de usar capital real.

## Enlaces

- Web y descargas: **https://tudominio.com/?id=gh**
- Registro de cambios: [CHANGELOG.md](CHANGELOG.md)

## Licencia

MIT. Ver [LICENSE](LICENSE).
