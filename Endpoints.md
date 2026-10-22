# Endpoints

## Listar todos los artículos

- **Método:** GET
- **Ruta:** `/api/articulos`
- **Descripción:** devuelve todos los artículos almacenados.
- **Respuesta correcta:** `200 OK`
- **Contenido:** una lista de artículos con sus datos.

### Ejemplo de respuesta

```json
[
  {
    "id": 1,
    "nombre": "Bolígrafo azul",
    "precio": 0.45,
    "stock": 500,
    "categoria": "papelería"
  }
]
```

La respuesta real contiene todos los artículos disponibles.

## Consultar los datos básicos de un artículo

- **Método:** GET
- **Ruta:** `/api/articulos/{id}/basico`
- **Descripción:** devuelve los datos básicos de un artículo.
- **Respuesta correcta:** `200 OK`
- **Si el artículo no existe:** `404 Not Found`

Este endpoint devuelve el identificador, el nombre y el stock del artículo. Si el stock es cero, debe incluir el mensaje `Agotado`.

