---
name: tenencia_jalisco
description: Consulta adeudos vehiculares (tenencia, refrendo, multas) en Jalisco, Mexico, usando automatizacion de navegador.
---

# Consulta de Adeudos Vehiculares - Jalisco

## Descripcion

Skill para consultar adeudos vehiculares (tenencia, refrendo, multas, etc.) en el estado de Jalisco, Mexico.
Utiliza automatizacion de navegador via Chrome DevTools MCP para interactuar con el sitio oficial del Gobierno de Jalisco.

## Trigger

Usar esta skill cuando el usuario quiera:
- Consultar adeudos de un vehiculo en Jalisco
- Saber cuanto debe de tenencia en Jalisco
- Verificar si tiene multas vehiculares en Jalisco
- Conocer el monto de refrendo vehicular de Jalisco

## Datos requeridos

Para hacer la consulta se necesitan los siguientes datos (tal cual aparecen en la tarjeta de circulacion):

| Campo | Requerido | Descripcion |
|---|---|---|
| **Numero de placa** | Si | Placa del vehiculo (ej: JSL5300) |
| **Numero de serie** | Si | Minimo los ultimos 5 caracteres del numero de serie del vehiculo |
| **Nombre del propietario** | No | Nombre del propietario como aparece en la tarjeta de circulacion |
| **Numero de motor** | No | Numero de motor del vehiculo |

**Importante:** La placa y al menos los ultimos 5 caracteres del numero de serie son obligatorios. Nombre del propietario y numero de motor son opcionales pero ayudan a validar la consulta.

## Instrucciones de uso

### Paso 1: Solicitar datos al usuario

Si el usuario no proporciona todos los datos requeridos, solicitarlos. Minimo se necesitan:
- Numero de placa
- Ultimos 5 caracteres del numero de serie

Ejemplo de como preguntar:
> Para consultar tus adeudos vehiculares en Jalisco necesito los siguientes datos de tu tarjeta de circulacion:
> 1. **Numero de placa** (obligatorio)
> 2. **Numero de serie** - al menos los ultimos 5 caracteres (obligatorio)
> 3. **Nombre del propietario** (opcional, pero ayuda a validar)
> 4. **Numero de motor** (opcional, pero ayuda a validar)

### Paso 2: Navegar al sitio de adeudos

```
mcp__chrome-devtools__navigate_page
  type: url
  url: https://gobiernoenlinea1.jalisco.gob.mx/serviciosVehiculares/adeudos
```

### Paso 3: Tomar snapshot para obtener UIDs

```
mcp__chrome-devtools__take_snapshot
```

### Paso 4: Llenar el formulario

Llenar los campos en este orden usando `mcp__chrome-devtools__fill`. Los UIDs tipicos son:
- Placa: buscar el textbox con label "Numero de placa"
- Numero de serie: buscar el textbox con label "Numero de serie"
- Nombre propietario: buscar el textbox con label "Nombre propietario"
- Numero de motor: buscar el textbox con label "Numero motor"

**IMPORTANTE:** Convertir todos los valores a MAYUSCULAS antes de llenarlos. Solo usar caracteres alfanumericos (sin espacios ni caracteres especiales en placa, serie y motor).

Ejemplo:
```
mcp__chrome-devtools__fill uid=[uid_placa] value="JSL5300"
mcp__chrome-devtools__fill uid=[uid_serie] value="A1B2C"
mcp__chrome-devtools__fill uid=[uid_propietario] value="JUAN PEREZ"
mcp__chrome-devtools__fill uid=[uid_motor] value="12345"
```

### Paso 5: Enviar el formulario

Hacer click en el boton "Consultar":
```
mcp__chrome-devtools__click uid=[uid_boton_consultar]
```

El boton tiene reCAPTCHA invisible integrado. Al hacer click:
1. Se ejecuta el reCAPTCHA automaticamente
2. El boton se deshabilita temporalmente
3. Si el reCAPTCHA pasa, el formulario se envia automaticamente

### Paso 6: Esperar la respuesta

```
mcp__chrome-devtools__wait_for
  text: ["Total", "Adeudo", "No se encontr", "información proporcionada es incorrecta", "No tiene adeudos"]
  timeout: 15000
```

### Paso 7: Leer los resultados

Tomar un snapshot de la pagina de resultados:
```
mcp__chrome-devtools__take_snapshot
```

Tambien es util extraer los datos estructurados con JavaScript:
```
mcp__chrome-devtools__evaluate_script
  function: () => {
    const errorEl = document.getElementById('error');
    if (errorEl && errorEl.textContent.trim()) {
      return { error: errorEl.textContent.trim() };
    }
    // Extraer tablas de adeudos
    const tables = Array.from(document.querySelectorAll('table'));
    const results = tables.map(table => {
      const headers = Array.from(table.querySelectorAll('th')).map(th => th.textContent.trim());
      const rows = Array.from(table.querySelectorAll('tbody tr')).map(tr =>
        Array.from(tr.querySelectorAll('td')).map(td => td.textContent.trim())
      );
      return { headers, rows };
    });
    // Extraer totales
    const totals = document.body.innerText.match(/Total[:\s]*\$[\d,.]+/gi) || [];
    return { results, totals, pageText: document.body.innerText.substring(0, 5000) };
  }
```

### Paso 8: Presentar resultados al usuario

Formatear los resultados de forma clara y legible. Ejemplo:

> **Resultado de consulta de adeudos - Placa JSL5300**
>
> | Concepto | Periodo | Monto |
> |---|---|---|
> | Tenencia | 2024 | $1,234.00 |
> | Refrendo | 2024 | $567.00 |
>
> **Total de adeudo: $1,801.00**

## Manejo de errores

| Error | Causa | Accion |
|---|---|---|
| "La informacion proporcionada es incorrecta" | Datos no coinciden con los registros | Pedir al usuario que verifique sus datos contra su tarjeta de circulacion |
| "Introduzca el numero de placa de su vehiculo valido" | Placa vacia o con caracteres invalidos | Verificar que la placa solo tenga letras y numeros |
| "Introduzca minimo los ultimos cinco caracteres de la serie del vehiculo" | Serie con menos de 5 caracteres | Pedir al menos 5 caracteres del numero de serie |
| Timeout en reCAPTCHA | El reCAPTCHA no se resolvio | Reintentar la navegacion desde el Paso 2 |
| Pagina no carga | Sitio del gobierno caido | Informar al usuario que el sitio no esta disponible y que intente mas tarde |

## Notas tecnicas

- URL: `https://gobiernoenlinea1.jalisco.gob.mx/serviciosVehiculares/adeudos`
- Metodo: POST con form data
- Campos del formulario: `origen`, `accion` (hidden), `placa`, `numeroSerie`, `nombrePropietario`, `numeroMotor`, `g-recaptcha-response`
- reCAPTCHA: Invisible v2, site key `6LehxCgfAAAAAE_6lvOTiXBtQNZCyc37CLZssnzC`
- La pagina usa AngularJS 1.6.9, jQuery, Bootstrap 4.3.1
- Los valores se convierten a mayusculas automaticamente via JavaScript en la pagina
- La validacion requiere: placa (alfanumerico, requerido), serie (alfanumerico, minimo 5 chars, requerido)
- El nombre del propietario y numero de motor son opcionales en la practica aunque el HTML marca motor como required
