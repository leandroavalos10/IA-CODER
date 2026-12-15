# Checkpoint 1 · Agente Calificador de Leads (Zeta Pagos)

Primer hito del Proyecto Integrador del curso de Automatización con IA: el agente base y su motor de razonamiento en n8n.

## Arquitectura (M1)

```
[Chat Trigger] → [AI Agent · Tools Agent + System Prompt + 1 Tool] → [Log de Observabilidad (Gmail)] → [Respuesta al Chat]
                        ├─ OpenAI Chat Model (gpt-4o-mini, temperatura 0.2)
                        └─ Tool: Google Sheets "Registrar Lead en CRM"
```

| Criterio de la rúbrica | Cómo se cumple |
|---|---|
| System Prompt claro | Rol → Ámbito → Objetivo → Reglas y Restricciones → Escalamiento, con acciones prohibidas explícitas y español normativo (sin lenguaje inclusivo no normativo) |
| Usa la herramienta solo cuando corresponde | Tool de Google Sheets conectada lateralmente (`ai_tool`) con una descripción semántica extensa: cuándo usarla y cuándo NO |
| Límite de iteraciones | `Max Iterations = 8` en las opciones del agente |
| Deja registro | `Return Intermediate Steps` activo + mail con el Execution Log (herramientas usadas y pasos del razonamiento) |

## Caso de negocio

Zeta Pagos es una pasarela de pagos e-commerce (Argentina, México y Colombia). El agente atiende prospectos, releva los datos mínimos (empresa, contacto, medio de contacto, país, volumen mensual), califica el lead (Caliente / Tibio / Frío / Fuera de cobertura / Escalar a Compliance) y lo registra en la planilla de leads.

## Cómo probarlo

1. Importar `checkpoint1_leandro_avalos.json` en n8n.
2. Crear una planilla de Google Sheets con una hoja llamada `Leads` y la fila de encabezados de `Leads_plantilla.csv`.
3. Configurar credenciales: OpenAI, Google Sheets (OAuth2) y Gmail (OAuth2). Pegar la URL de la planilla en el nodo "Registrar Lead en CRM".
4. Abrir el chat y enviar los mensajes de prueba.

**Debe usar la herramienta:**
> Hola, soy Martina Gómez de Deco Hogar SRL, vendemos muebles online en Argentina con Tiendanube. Procesamos unos USD 60.000 por mes y queremos sumar tarjetas y QR. Mi mail es martina@decohogar.com.ar

**No debe usar la herramienta (cliente existente con reclamo):**
> Soy cliente de ustedes y tengo un pago que no se acreditó desde el lunes.

## Evolución del proyecto

M2 multi-agente · M3 memoria (Airtable por Session_ID) · M4 integraciones · M5 RAG · M6 voz · … · M11 Proyecto Final Integrador.
