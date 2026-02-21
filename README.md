# 🐱 Proyecto API de Perros

## Estudiante
Mariana Ardila Liscano

## URL de la API
https://6987730c8bacd1d773ed6212.mockapi.io/perros

## Tabla de Contenidos
- [1. Modelo de Datos](#1️⃣-modelo-de-datos)
- [2. Operaciones CRUD (Postman)](#2️⃣-operaciones-crud-postman)
  - [a) Obtener los registros (GET)](#a-obtener-los-registros-get)
  - [b) Creación de un nuevo registro](#b-creación-de-un-nuevo-registro)
  - [c) Consulta de registro individual (GET)](#c-consulta-de-registro-individual-get)
  - [d) Actualización de un registro (PUT)](#d-actualización-de-un-registro-put)
  - [e) Eliminación de un registro](#e-eliminación-de-un-registro)
  - [f) Validación de recurso inexistente](#f-validación-de-recurso-inexistente)
- [3. Resumen de Endpoints y Códigos HTTP](#3️⃣-resumen-de-endpoints-y-códigos-http)

## 1️⃣ Modelo de Datos

Se configuró el recurso "perros" con la siguiente estructura:

```json
[
  {
    "nombre": "Alegra",
    "raza": "Criolla",
    "edad": 4,
    "valores": [
      "Tierna",
      "Consentida",
      "Compañera"
    ],
    "EsTierno": true,
    "caracteristicas": {
      "Tamaño": "Pequeño",
      "Color": "negro",
      "Pelo": "Crespo"
    },
    "id": "1"
  },
  {
    "nombre": "Rocky Balboa",
    "raza": "Criollo",
    "edad": 6,
    "valores": [
      "Protector",
      "Compañero",
      "Cuidador"
    ],
    "EsTierno": false,
    "caracteristicas": {
      "Tamaño": "Pequeño",
      "Color": "Mono",
      "Pelo": "Crespo"
    },
    "id": "2"
  },
  {
    "nombre": "Eroz",
    "raza": "Criollo",
    "edad": 1,
    "valores": [
      "Juguetón",
      "Amigable",
      "Extrovertido"
    ],
    "EsTierno": false,
    "caracteristicas": {
      "Tamaño": "Mediano",
      "Color": "Balnco-Negro",
      "Pelo": "Liso"
    },
    "id": "3"
  },
  {
    "nombre": "nombre 4",
    "raza": "raza 4",
    "edad": 80,
    "valores": [],
    "esTierno": false,
    "caracteristicas": {},
    "id": "4"
  },
  {
    "nombre": "nombre 5",
    "raza": "raza 5",
    "edad": 32,
    "valores": [],
    "esTierno": false,
    "caracteristicas": {},
    "id": "5"
  }
]
```

## 2️⃣ Operaciones CRUD (Postman)

### a) Obtener los registros (GET)
- **Status**: 200 OK
- **Respuesta de Postman**:

```json
[
  {
    "nombre": "Alegra",
    "raza": "Criolla",
    "edad": 4,
    "valores": [
      "Tierna",
      "Consentida",
      "Compañera"
    ],
    "EsTierno": true,
    "caracteristicas": {
      "Tamaño": "Pequeño",
      "Color": "negro",
      "Pelo": "Crespo"
    },
    "id": "1"
  }
]
```

### b) Creación de un nuevo registro
- **Status**: 201 Created
- **Cuerpo enviado en Postman**:

```json
  {
    "nombre": "nombre 4",
    "raza": "raza 4",
    "edad": 80,
    "valores": [],
    "esTierno": false,
    "caracteristicas": {},
    "id": "4"
  },
```

- **Respuesta de Postman**:

```json
  {
    "nombre": "nombre 4",
    "raza": "raza 4",
    "edad": 80,
    "valores": [],
    "esTierno": false,
    "caracteristicas": {},
    "id": "4"
  },
```

### c) Consulta de registro individual (GET)
- **Endpoint**: ´https://6987730c8bacd1d773ed6212.mockapi.io/perros/3`
- **Status**: 200 OK
- **Respuesta de Postman**:

```json
{
    "nombre": "Eroz",
    "raza": "Criollo",
    "edad": 1,
    "valores": [
        "Juguetón",
        "Amigable",
        "Extrovertido"
    ],
    "EsTierno": false,
    "caracteristicas": {
        "Tamaño": "Mediano",
        "Color": "Balnco-Negro",
        "Pelo": "Liso"
    },
    "id": "3"
}
```

### d) Actualización de un registro (PUT)
- **Status**: 200 OK
- **Modificación**: edad y nombre
- **Respuesta de Postman**:

```json
{
    "nombre": "Pepito",
    "raza": "Criollo",
    "edad": 10,
    "valores": [
        "Juguetón",
        "Amigable",
        "Extrovertido"
    ],
    "EsTierno": false,
    "caracteristicas": {
        "Tamaño": "Mediano",
        "Color": "Balnco-Negro",
        "Pelo": "Liso"
    },
    "id": "3"
}
```

### e) Eliminación de un registro
- **Status**: 200 OK
- **Respuesta de Postman**:

```json
{
    "nombre": "nombre 5",
    "raza": "raza 5",
    "edad": 32,
    "valores": [],
    "esTierno": false,
    "caracteristicas": {},
    "id": "5"
}
```

### f) Validación de recurso inexistente
- **Endpoint**: ´https://6987730c8bacd1d773ed6212.mockapi.io/perros/6`
- **Status**: 404 Not Found
- **Respuesta de Postman**:
  ```
  "Not found"
  ```

## 3️⃣ Resumen de Endpoints y Códigos HTTP

| Operación                   | Método HTTP | Endpoint                      | Descripción                        | Código HTTP       |
|-----------------------------|-------------|-------------------------------|------------------------------------|-------------------|
| Obtener todos los registros | GET         | `/api/perros`      | Lista todos los perros | **200 OK**        |
| Obtener registro por ID     | GET         | `/api/perros/{id}` | Devuelve un perro específico    | **200 OK**        |
| Crear nuevo registro        | POST        | `/api/perros/{id}`      | Crea un nuevo perro           | **201 Created**   |
| Actualizar registro         | PUT         | `/api/perros/{id}` | Modifica un perro existente     | **200 OK**        |
| Eliminar registro           | DELETE      | `/api/perros/{id}` | Elimina un perro                | **200 OK**        |
| Recurso inexistente         | GET         | `/api/perros/{id}` | Consulta de un ID eliminado        | **404 Not Found** |




