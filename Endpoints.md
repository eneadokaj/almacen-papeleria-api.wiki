# Endpoints

## 1. Listar todos los artículos

- **Método:** GET
- **Ruta:** `/api/articulos`
- **Descripción:** devuelve todos los artículos almacenados.
- **Respuesta correcta:** `200 OK`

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

## 2. Consultar los datos básicos de un artículo

- **Método:** GET
- **Ruta:** `/api/articulos/{id}/basico`
- **Descripción:** devuelve el identificador, el nombre y el stock del artículo.

### Artículo existente

**Petición:** `GET /api/articulos/1/basico`

**Respuesta:** `200 OK`

```json
{
  "id": 1,
  "nombre": "Bolígrafo azul",
  "stock": 500
}
```

### Artículo agotado

**Petición:** `GET /api/articulos/3/basico`

**Respuesta:** `200 OK`

```json
{
  "id": 3,
  "nombre": "Grapadora metálica",
  "stock": 0,
  "mensaje": "Agotado"
}
```

### Artículo inexistente

**Petición:** `GET /api/articulos/999/basico`

**Respuesta:** `404 Not Found`

El código HTTP `404` indica que no existe un artículo con el identificador solicitado.