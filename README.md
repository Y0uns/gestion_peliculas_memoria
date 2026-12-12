# Gestión de películas (en memoria)

API REST en Spring Boot para administrar un catálogo de películas y sus comentarios, con almacenamiento en memoria y una suite de pruebas unitarias con reporte de cobertura (JaCoCo).

![Java](https://img.shields.io/badge/Java-17-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-6DB33F) ![Tests](https://img.shields.io/badge/tests-JUnit%205-25A162) ![Coverage](https://img.shields.io/badge/cobertura-JaCoCo-red)

> Este repositorio es un *fork* de un proyecto base de la asignatura (autor original: Sebastian Araya Riquelme). Mi aporte fue la capa de pruebas y la medición de cobertura, descritas abajo.

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/peliculas` | Lista las películas. Con `?q=texto` filtra por búsqueda |
| `POST` | `/peliculas` | Crea una película (valida que ID, título y director no estén vacíos) |
| `GET` | `/peliculas/{id}` | Obtiene una película por ID |
| `GET` | `/peliculas/{id}/comentarios` | Lista los comentarios de una película |

## Mi aporte

- Pruebas unitarias de las tres capas: controlador, servicio y repositorio (`src/test/`).
- Integración de **JaCoCo** en el `pom.xml` para generar el reporte de cobertura.
- Corrección de errores detectados al probar.

## Ejecutar

Requisitos: Java 17.

```bash
./mvnw spring-boot:run     # API en http://localhost:8080
./mvnw test                # ejecuta las pruebas y genera la cobertura
```

El reporte de cobertura queda en `target/site/jacoco/index.html`.

## Estructura

```
src/main/java/.../
├── controllers/    # endpoints REST
├── services/       # lógica de negocio
├── repositories/   # acceso a datos (en memoria)
└── entities/       # Pelicula, Comentario
src/test/java/...   # pruebas por capa
```
