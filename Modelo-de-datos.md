# Modelo de datos

## Descripción

La API REST gestiona artículos de un almacén de papelería que vende productos a otras empresas (B2B).

## Entidad: Artículo

| Campo | Tipo | Descripción |
|---|---|---|
| id | Numérico | Identificador único |
| nombre | Texto | Nombre del producto |
| precio | Decimal | Precio del artículo |
| stock | Entero | Unidades disponibles |
| categoria | Texto | Categoría del artículo |

## Ejemplo

    {
      "id": 1,
      "nombre": "Bolígrafo azul",
      "precio": 0.45,
      "stock": 500,
      "categoria": "papelería"
    }

## Relación con la API

- GET /api/articulos: devuelve todos los artículos.
- GET /api/articulos/{id}/basico: devuelve el identificador, nombre y stock.
- Si el stock es cero, incluye el mensaje Agotado.
- Si el artículo no existe, devuelve 404 Not Found.