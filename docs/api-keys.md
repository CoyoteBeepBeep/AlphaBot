# Crear la API key

AlphaBot nunca necesita permiso de retirada: solo lee saldos y envía órdenes. Si la clave se filtrara, no podrían sacar fondos.

## Permisos

| Permiso | Necesario |
| --- | --- |
| Lectura | sí |
| Operación spot / futuros | sí |
| Retirada | no |
| Transferencia entre wallets | no |

## Binance

1. Perfil → **Gestión de API** → Crear API.
2. Nombre: `alphabot`.
3. Marca **Enable Reading** y **Enable Spot & Margin Trading**.
4. Desmarca **Enable Withdrawals**.
5. En *Restrict access to trusted IPs only*, añade tu IP pública.
6. Guarda y copia la clave y el secreto.

## Bybit

1. Perfil → **API** → Crear nueva clave.
2. Permisos: *Read-Write* con **Trade** activo y **Withdraw** desactivado.
3. Añade la IP en la lista blanca.

## BingX

1. Perfil → **API Management** → Crear API.
2. Permisos de lectura y trading. IP restringida.

## Rotación

Si cambias de red o de operador, edita la IP permitida antes de arrancar el bot; si no, las órdenes fallarán con `-2015` (IP no autorizada). Rota la clave cada 90 días.

## Dónde se guarda

Cifrada con DPAPI en `%LOCALAPPDATA%\AlphaBot\config.json`, ligada a tu usuario de Windows. Copiar el archivo a otro equipo exige volver a introducir la clave.

## Comprobación

Tras conectar, el indicador debe pasar a verde y el panel mostrar el saldo. Si sale «clave rechazada», revisa permisos e IP; no reintentes más de tres veces seguidas o el exchange bloquea la clave temporalmente.
