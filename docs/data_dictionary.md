# Diccionario de Datos - Eventos Sísmicos

## event_id
- Tipo: string
- Descripción: Identificador único reportado por USGS; se usa como clave primaria en el modelo.

## time_utc
- Tipo: datetime (ISO 8601)
- Descripción: Momento exacto del sismo en UTC derivado del epoch en milisegundos del feed.

## updated_utc
- Tipo: datetime (ISO 8601)
- Descripción: Última actualización disponible en la API; puede estar vacío.

## latitude
- Tipo: float
- Descripción: Latitud en grados decimales; rango validado [-90, 90].

## longitude
- Tipo: float
- Descripción: Longitud en grados decimales; rango validado [-180, 180].

## depth_km
- Tipo: float
- Descripción: Profundidad del hipocentro en kilómetros; valores negativos se eliminan (dejan vacío).

## magnitude
- Tipo: float
- Descripción: Magnitud reportada; se recorta a [-1, 10] y se redondea a 0.1.

## mag_type
- Tipo: string
- Descripción: Tipo de magnitud (mb, mww, etc.); se normaliza a minúsculas y "unknown" si falta.

## event_type
- Tipo: string
- Descripción: Categoría del evento según USGS (earthquake, landslide, volcanic eruption).

## place
- Tipo: string
- Descripción: Texto libre con la localización relativa; se rellena con "Unknown location" cuando falta.

## region
- Tipo: string
- Descripción: Último segmento de place, usado como región/país normalizado; "Unknown" si no se pudo derivar.

## status
- Tipo: string
- Descripción: Estado de revisión del evento; se normaliza a minúsculas y "unknown" si falta.

## tsunami
- Tipo: integer
- Descripción: Indicador 0/1 de alerta de tsunami.
## significance
- Tipo: integer
- Descripción: Puntuación de importancia calculada por USGS; puede faltar.

## felt_reports
- Tipo: integer
- Descripción: Número de reportes "Did You Feel It?"; puede faltar.

## cdi
- Tipo: float
- Descripción: Community Determined Intensity; puede faltar.

## mmi
- Tipo: float
- Descripción: Peak Ground Acceleration (Modified Mercalli Intensity); puede faltar.

## alert
- Tipo: string
- Descripción: Nivel de alerta (green, yellow, orange, red); puede faltar.

## nst
- Tipo: integer
- Descripción: Número de estaciones usadas para el cálculo; puede faltar.

## dmin
- Tipo: float
- Descripción: Distancia mínima a la estación más cercana (grados); puede faltar.

## rms
- Tipo: float
- Descripción: Error medio cuadrático de la solución; se conserva como float.

## gap
- Tipo: float
- Descripción: Azimuthal gap; puede faltar.

## detail
- Tipo: string
- Descripción: URL del detalle JSON del evento.

## url
- Tipo: string
- Descripción: URL pública del evento en el portal de USGS.

## ids
- Tipo: string
- Descripción: Identificadores alternos concatenados; puede estar vacío.

## sources
- Tipo: string
- Descripción: Redes que contribuyeron al evento; lista separada por comas.

## types
- Tipo: string
- Descripción: Lista de productos asociados (origin, phase-data, etc.).