# Contribuir

## Incidencias

Usa las plantillas. Sin versión y sin registro es difícil reproducir nada; adjunta el log sin claves.

## Cambios

1. Abre una incidencia antes de un cambio grande.
2. Una rama por tema, desde `main`.
3. Commits en imperativo: `corrige solapamiento de niveles al reconectar`.
4. Añade la entrada en `CHANGELOG.md` bajo *Sin publicar*.

## Estilo

C# 12, WinForms sin diseñador: la interfaz se escribe en código para que los diffs sean legibles. Sin dependencias NuGet salvo que sea imprescindible.

## Compilar

Ver [src/build.md](src/build.md).

## Alcance

El proyecto no incluye firma de código ni telemetría; las propuestas en ese sentido deben justificar el coste.
