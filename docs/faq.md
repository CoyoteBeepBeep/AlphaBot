# Preguntas frecuentes

**¿Es gratis?**
Sí, sin registro. La descarga es directa desde Releases.

**¿Necesito cuenta en un exchange?**
Solo para operar. Sin clave, la app arranca en simulación con precios reales.

**¿Es seguro dar la clave?**
Se guarda cifrada con DPAPI en tu usuario y solo lleva permisos de lectura y operación, nunca de retirada. Ver [api-keys.md](api-keys.md).

**¿Por qué el instalador no está firmado?**
El proyecto no tiene certificado de organización. Comprueba el SHA-256 de la release antes de ejecutar.

**¿Funciona en Mac o Linux?**
La compilación es de Windows. En Mac funciona bajo Parallels o Wine; en Linux, con Wine y dependencias de .NET.

**¿Por qué pesa 37 MB?**
Incluye el runtime de .NET autocontenido para no exigir instalaciones previas.

**¿Garantiza beneficios?**
No. La rejilla pierde en tendencia sostenida; usa capital que puedas dejar quieto y revisa el riesgo.

**¿Puedo ejecutar dos instancias?**
No, hay un mutex local. Abre dos sesiones de Windows si lo necesitas.

**¿Dónde están los registros?**
`%LOCALAPPDATA%\AlphaBot\logs`, una línea por evento, rotación a 5 MB.

**¿Cómo reporto un fallo?**
Abre una incidencia con la plantilla; adjunta la versión y el registro sin claves.
