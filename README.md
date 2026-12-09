# procesador-facturas-ia
# Procesador de facturas con IA

Lee facturas en formatos distintos (tiques, cuentas de cobro,
facturas electrónicas) y las convierte en una tabla CSV.

## Qué hace
- Extrae número, proveedor, fecha, total y moneda con la API de Gemini
- Reintenta automáticamente si el servicio está saturado
- Exporta los resultados a CSV

## Cómo usarlo
1. Instala Python y la librería: `python -m pip install google-genai`
2. Guarda tu clave en la variable de entorno GEMINI_API_KEY
3. Ejecuta: `python facturas.py`

## Tecnologías
Python, API de Gemini, JSON, CSV
