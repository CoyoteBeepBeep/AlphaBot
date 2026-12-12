# Seguridad

## Versiones soportadas

Solo la última release recibe correcciones.

## Reportar una vulnerabilidad

Abre una incidencia privada desde *Security → Advisories* o escribe a `security@` del dominio del proyecto. Incluye versión, sistema y pasos de reproducción. Respondemos en 72 h.

## Modelo de datos

- La clave de API se guarda cifrada con DPAPI, ligada al usuario de Windows.
- No se envía telemetría. Las únicas conexiones salientes son a la API del exchange elegido.
- Los permisos recomendados excluyen retirada.

## Verificación de binarios

Cada release publica SHA-256 en los assets y en `SHA256SUMS.txt`. El instalador no está firmado; si el hash no coincide, no lo ejecutes.
