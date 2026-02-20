# Documentación API - getclientdnicuit

## Objetivo

Endpoint para consultar datos de cliente por ID, DNI o CUIT, e indicar si el cliente posee al menos un producto activo con packageid 59, 58, 10 o 16.

---

## Endpoint

```
GET https://clientes.nuveo.net/includes/api.php
```

### Acción

```
action=getclientdnicuit
```

---

## Credenciales de acceso

| Campo | Valor |
|-------|-------|
| **identifier** | `` |
| **secret** | `` |

---

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `clientid_dni_cuit` | Obligatorio | ID, DNI o CUIT del cliente |
| `responsetype` | Opcional | Formato de respuesta (json) |

---

## Ejemplo de Solicitud

```
GET https://clientes.nuveo.net/includes/api.php?action=getclientdnicuit&identifier=&secret=&responsetype=json&clientid_dni_cuit=1051
```

---

## Respuesta Esperada

```json
{
  "result": "success",
  "totalresults": 1,
  "clients": [
    {
      "client_id": 1051,
      "firstname": "sergio",
      "lastname": "rios",
      "email": "srios@nuveo.cloud",
      "clientePremium": false
    }
  ]
}
```

---

## Lógica del Flag `clientePremium`

- **`true`**: El cliente tiene al menos un servicio **Activo** en `tblhosting` con packageid **59, 58, 10 o 16**
- **`false`**: No tiene ninguno de esos servicios activos

---

## Validación por IP (Requerido)

Para habilitar el acceso, necesitamos que envíen la dirección IP de origen. Con esa IP se agregará el permiso en WHMCS antes de habilitar pruebas.
