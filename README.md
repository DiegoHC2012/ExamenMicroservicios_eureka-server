# ExamenMicroservicios — Eureka Server

Servidor de descubrimiento de servicios basado en **Netflix Eureka**, construido con **Spring Boot 3.3.5** y **Spring Cloud 2024.0.0**.

| Detalle | Valor |
|---|---|
| Java | 21 |
| Spring Boot | 3.3.5 |
| Spring Cloud | 2024.0.0 |
| Puerto | 8761 |

---

## Estructura del proyecto

```
src/
└── main/
    ├── java/com/examen/eurekaserver/
    │   └── EurekaServerApplication.java
    └── resources/
        └── application.yml
Dockerfile
pom.xml
```

---

## Requisitos previos

- Java 21+
- Maven 3.9+
- Docker (opcional)

---

## Ejecución local

### 1. Compilar el proyecto

```bash
mvn clean package
```

### 2. Ejecutar con Maven

```bash
mvn spring-boot:run
```

### 3. Ejecutar el JAR directamente

```bash
java -jar target/eureka-server-0.0.1-SNAPSHOT.jar
```

La interfaz de Eureka estará disponible en: http://localhost:8761

---

## Docker

### Construir la imagen

```bash
docker build -t eureka-server:latest .
```

### Ejecutar el contenedor

```bash
docker run -d \
  --name eureka-server \
  -p 8761:8761 \
  eureka-server:latest
```

### Verificar el estado

```bash
docker logs -f eureka-server
```

---

## Actuator

| Endpoint | URL |
|---|---|
| Health | http://localhost:8761/actuator/health |
| Info | http://localhost:8761/actuator/info |

---

## Variables de entorno (Docker)

| Variable | Descripción | Default |
|---|---|---|
| `SERVER_PORT` | Puerto de escucha | `8761` |
| `SPRING_APPLICATION_NAME` | Nombre de la app | `eureka-server` |
