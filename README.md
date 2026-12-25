# API de la tasa BCV gratis en JSON

La tasa de cambio oficial del Banco Central de Venezuela (BCV) en formato JSON: gratis, sin registro y sin clave de acceso. Es la API de [TasadelBCV](https://tasadelbcv.com/), donde puedes ver la tasa del día y usar la calculadora.

**Documentación:** https://tasadelbcv.com/api/ · [English below](#english)

## Rutas

| Ruta | Qué devuelve |
| --- | --- |
| [`/api/v1/rate.json`](https://tasadelbcv.com/api/v1/rate.json) | La tasa vigente (USD, EUR, CNY, TRY, RUB), su fecha valor y, si ya se publicó, la tasa del próximo día hábil en `next` |
| [`/api/v1/history.json`](https://tasadelbcv.com/api/v1/history.json) | El historial de tasas desde agosto de 2021, una por fecha valor |
| [`/api/v1/status.json`](https://tasadelbcv.com/api/v1/status.json) | Hora de la última actualización y fecha valor vigente |

URL base: `https://tasadelbcv.com`. Permite CORS, así que puedes llamarla desde el navegador.

## Ejemplo

```bash
curl -s https://tasadelbcv.com/api/v1/rate.json
```

```json
{
  "USD": 948.9664,
  "EUR": 1015.76414489,
  "CNY": 141.5100507,
  "TRY": 18.44013835,
  "RUB": 11.47763656,
  "effective_date": "2026-12-23",
  "updated_at": "2026-12-23T00:08:28.571100+00:00",
  "next": {
    "USD": 949.2226,
    "EUR": 1012.83000642,
    "CNY": 141.61160674,
    "TRY": 18.43604242,
    "RUB": 11.45792463,
    "effective_date": "2026-12-28",
    "updated_at": "2026-12-23T23:56:11.770045+00:00"
  }
}
```

Cada valor son bolívares por una unidad de la moneda. `effective_date` es la [fecha valor](https://tasadelbcv.com/que-es-la-fecha-valor-bcv/): el día desde el que rige la tasa. `next` es `null` cuando todavía no se ha publicado la tasa siguiente.

### JavaScript

```js
const r = await fetch("https://tasadelbcv.com/api/v1/rate.json").then(x => x.json());
console.log(r.USD * 100); // 100 dólares en bolívares
```

### Python

```python
import requests

r = requests.get("https://tasadelbcv.com/api/v1/rate.json").json()
print(r["USD"] * 100)  # 100 dólares en bolívares
```

## Ten en cuenta

- Se actualiza cada día hábil, después de la publicación del BCV.
- En el historial, el dólar está desde agosto de 2021, el euro desde enero de 2026, y CNY, TRY y RUB desde mayo de 2026.
- Consulta como máximo una vez por minuto. Las respuestas se guardan en caché 5 minutos.

## Licencia y fuente

Los datos son gratuitos bajo licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Si los muestras, indica la fuente: Banco Central de Venezuela, vía [TasadelBCV](https://tasadelbcv.com/). El historial anterior al lanzamiento del sitio proviene de [BCV Today](https://bcv.today) (CC BY 4.0).

TasadelBCV es un sitio independiente, sin relación con el BCV. ¿Encontraste un error? Escribe a contacto@tasadelbcv.com.

## English

Free JSON API for the official Central Bank of Venezuela (BCV) exchange rates: US dollar, euro, Chinese yuan, Turkish lira and Russian ruble, in bolívares. No API key or sign-up, CORS enabled, updated every business day after the BCV publishes.

- Current rate, plus the next business day's rate once published: https://tasadelbcv.com/api/v1/rate.json
- History (USD since August 2021): https://tasadelbcv.com/api/v1/history.json
- Status: https://tasadelbcv.com/api/v1/status.json

Please request at most once per minute. Data is CC BY 4.0: credit Banco Central de Venezuela via [TasadelBCV](https://tasadelbcv.com/). This is an independent project, not affiliated with the BCV.
