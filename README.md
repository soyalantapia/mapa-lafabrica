# Mapa de locales — La Fábrica

Mapa interactivo de los **78 locales** de La Fábrica (Deenex y Puni), con medición de distancias y **Unicenter Shopping como punto de referencia**.

Es un único archivo HTML sin build ni dependencias instaladas: se abre con doble clic o se sirve como página estática.

## Qué incluye

- **78 locales** ubicados por coordenada, agrupados en 5 zonas: CABA (37), Zona Oeste (15), Zona Norte (11), Zona Sur (13) e Interior (2).
- **Medir distancia entre dos puntos**: se tocan dos locales (o dos puntos libres del mapa) y devuelve la distancia en línea recta. Por debajo de 1 km la muestra **en metros**; por encima, en kilómetros. Incluye link directo a Google Maps para ver la distancia real por calle.
- **Unicenter como eje**: marcador ★ propio, distancia de cada local al shopping en su ficha, anillos de 5/10/15/20/30 km, y orden de la lista por cercanía.
- Buscador insensible a acentos (`nunez` encuentra `NÚÑEZ`), filtros por zona, agrupación de puntos, nombres fijos y 4 capas de mapa (claro, oscuro, calles, satélite).
- Exportación a CSV con la corrección aplicada, la columna de zona y la distancia a Unicenter.
- Tema claro/oscuro automático y layout responsive.

## Cómo se usa

Abrí `index.html` en el navegador. Necesita conexión a internet: los mapas base (CARTO / OpenStreetMap / Esri) y la librería Leaflet se cargan por CDN.

Atajos: `/` enfoca el buscador · `m` activa la medición · `Esc` sale.

## Sobre los datos

Fuente: `datos-origen.csv`, exportado de la planilla *"Deenex y Puni - La Fábrica - ✅La Fabrica"*. Puntos a tener en cuenta al revisar:

| | |
|---|---|
| **Santa Fe (Capital)** | En el origen la latitud venía con **coma decimal** (`-31,6481926757796`), lo que la hace imposible de parsear. Está corregida a punto. **Conviene arreglarlo también en la planilla.** |
| **Liniers** y **Agronomía** | Figuran bajo "Zona Oeste" pero están geográficamente **dentro de CABA**. Se respetó la agrupación de la planilla. |
| **Zárate** y **Campana** | Marcados como *"Sin cobertura actualmente"*. Se dibujan con borde punteado y no cuentan como activos. |
| **Unicenter** | Es un **punto de referencia, no un local**: no suma a los 78. Su coordenada es aproximada al centro del shopping. |

Las distancias son **en línea recta** (fórmula de Haversine, radio terrestre medio IUGG de 6.371.008,8 m), no recorrido por calle. Verificadas contra `L.latLng().distanceTo()` de Leaflet: coinciden al metro.

## Ajustar el punto de referencia

Para mover el eje a otra ubicación, se cambia sólo el objeto `REF` en `index.html` y se recalculan solos los anillos, las distancias de cada ficha y el orden de la lista:

```js
const REF = {
  name:"UNICENTER",
  label:"Unicenter",
  addr:"Paraná 3745, Martínez",
  lat:-34.50874,
  lng:-58.52591,
};
```

## Agregar o corregir locales

Los datos viven en el array `RAW` dentro de `index.html`, con el formato:

```js
["ZONA", "SUCURSAL", "Dirección", lat, lng, "aclaración"]
```

Zonas válidas: `CABA`, `OESTE`, `NORTE`, `SUR`, `INTERIOR`. Una aclaración que contenga el texto "sin cobertura" marca el local como inactivo automáticamente.
