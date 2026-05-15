# Catálogo de Productos — Post-Contenido 1 (U11)

**Refactorización con SOLID, DAO/DTO, Factory y `@RestControllerAdvice`**

Autor: Oropeza
Asignatura: Programación Web — Unidad 11 (Buenas Prácticas y Patrones de Diseño)
Año: 2026

---

## 1. Descripción

Aplicación Spring Boot que expone una API REST para gestionar un catálogo de productos.

---


## 2. Ejecución

Desde la raíz del proyecto:

```bash
# Compilar
mvn clean compile

# Ejecutar
mvn spring-boot:run
```

La aplicación queda disponible en `http://localhost:8080`.
Consola H2 (opcional) en `http://localhost:8080/h2-console` con JDBC URL `jdbc:h2:mem:catalogodb`, usuario `sa` y contraseña vacía.

---

### Checkpoint 1 — Entidad, DTOs y Factory

```bash
mvn clean compile
```

Debe terminar con `BUILD SUCCESS`. Capturar la salida como **Evidencia 1**.

### Checkpoint 2 — Service con DIP y Repository (DAO)

Arrancar:

```bash
mvn spring-boot:run
```

Listar (vacío):

```bash
curl -i http://localhost:8080/api/productos
# 200 OK, body: []
```

Crear:

```bash
curl -i -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Laptop","precio":3500000,"categoria":"ELECTRONICA"}'
# 201 Created, body: {"id":1,"nombre":"Laptop","precio":3500000.0,"categoria":"ELECTRONICA"}
```

Capturar como **Evidencia 2**.

### Checkpoint 3 — GlobalExceptionHandler

Recurso inexistente (404):

```bash
curl -i http://localhost:8080/api/productos/999
# 404 Not Found
# {"status":404,"error":"Not Found","mensaje":"Producto con id 999 no encontrado.","timestamp":"...","path":"/api/productos/999"}
```

Body inválido (400):

```bash
curl -i -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{}'
# 400 Bad Request
# {"status":400,"error":"Bad Request","mensaje":"nombre: El nombre es obligatorio; precio: El precio debe ser mayor a cero","timestamp":"...","path":"/api/productos"}
```

Capturar ambas respuestas como **Evidencia 3**.

---




