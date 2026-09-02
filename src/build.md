# Compilar

Requiere SDK de .NET 8 y el icono `app.ico` en la carpeta.

```powershell
dotnet publish -c Release -r win-x64 -o ..\bundle\app
```

Propiedades relevantes del proyecto:

- `SelfContained` + `PublishSingleFile`: un único ejecutable sin runtime previo.
- `PublishTrimmed` con `TrimMode=partial`: 62 MB → 41 MB. WinForms con recorte parcial es estable en .NET 8, pero conviene probar la interfaz tras cada cambio de control.
- `IncludeNativeLibrariesForSelfExtract`: evita fallos al extraer nativas.
- Sin diseñador: la UI se construye en código.

## Estructura

| Archivo | Papel |
| --- | --- |
| `Program.cs` | punto de entrada, formulario, panel, gráfico |
| `AlphaBot.csproj` | publicación y metadatos |
| `app.manifest` | DPI por monitor, `asInvoker` |

El instalador se compone aparte, con Inno Setup (`build_bundle.py` en el proyecto de distribución).
