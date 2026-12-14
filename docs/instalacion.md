# Instalación

## Requisitos

- Windows 10 1809 o superior, o Windows 11. 64 bits.
- 140 MB libres.
- Conexión a internet (los precios vienen de la API pública del exchange).

No requiere administrador: se instala por usuario en `%LOCALAPPDATA%\Programs\AlphaBot`.

## Pasos

1. Descarga el instalador desde la última release.
2. Comprueba el SHA-256 contra `SHA256SUMS.txt`.
3. Ejecuta el archivo y completa el asistente.
4. Abre AlphaBot desde el acceso del escritorio o del menú Inicio.

## Instalación silenciosa

```powershell
.\AlphaBot_Setup_2.1.1.exe /VERYSILENT /NORESTART
```

Parámetros útiles de Inno Setup: `/DIR="ruta"`, `/NODESKTOPICON`, `/LOG`.

## Carpetas

| Ruta | Contenido |
| --- | --- |
| `%LOCALAPPDATA%\Programs\AlphaBot` | programa y ajustes |
| `%LOCALAPPDATA%\Programs\AlphaBot\pack` | configuraciones de ejemplo |
| Menú Inicio → AlphaBot | acceso directo |

## Desinstalación

Configuración → Aplicaciones → AlphaBot → Desinstalar. Se conservan los registros de operaciones de `%LOCALAPPDATA%\AlphaBot\logs`; bórralos a mano si quieres limpiar del todo.

## Si SmartScreen avisa

El instalador no está firmado con certificado de organización. Pulsa **Más información → Ejecutar de todas formas** y verifica antes el hash publicado.

## Problemas conocidos

- En equipos con reglas de AppLocker que bloquean ejecutables de `%LOCALAPPDATA%`, instala con `/DIR="C:\AlphaBot"`.
- Con escalado de 150 % y dos monitores de distinta densidad, la ventana puede abrirse en el monitor equivocado (#31).
