# Cómo ejecutar este microservicio desde la consola

Este proyecto es un microservicio Spring Boot (Java 17, Maven) que usa PostgreSQL. Sigue estos pasos para levantarlo desde la terminal.

## 1) Prerrequisitos
- Java 17 instalado: `java -version` debe mostrar 17.
- Maven 3.8+ (puedes usar el wrapper: `./mvnw`).
- PostgreSQL en ejecución y accesible.

## 2) Configurar la base de datos
Revisa `src/main/resources/application.properties` y ajusta las credenciales/URL si es necesario.

Propiedades relevantes (ejemplo):
```
spring.datasource.url=jdbc:postgresql://localhost:5432/mi_base?currentSchema=security
spring.datasource.username=mi_usuario
spring.datasource.password=mi_password
spring.jpa.hibernate.ddl-auto=none
spring.sql.init.mode=always
spring.sql.init.schema-locations=classpath:schema.sql
spring.sql.init.data-locations=classpath:data.sql
server.port=8081
```

Notas:
- Al iniciar, se aplicará `schema.sql` (crea el esquema `security`, tablas y la extensión `pgcrypto` si es posible) y luego `data.sql`.
- Asegúrate de que la base de datos exista y que el usuario tenga permisos.
- Puedes sobreescribir cualquier propiedad en tiempo de ejecución con `--clave=valor` o `-Dclave=valor`.

## 3) Ejecutar el microservicio
Ubícate en la raíz del proyecto.

Opción A — Ejecutar directamente con Maven (sin empaquetar):
- macOS/Linux:
  - `./mvnw spring-boot:run`
- Windows (PowerShell/CMD):
  - `mvnw.cmd spring-boot:run`

Ejemplo con overrides desde consola:
```
./mvnw spring-boot:run \
  -Dspring-boot.run.jvmArguments="-Dserver.port=8081" \
  -Dspring-boot.run.arguments="--spring.datasource.url=jdbc:postgresql://localhost:5432/mi_base?currentSchema=security --spring.datasource.username=mi_usuario --spring.datasource.password=mi_password"
```

Opción B — Empaquetar y correr el JAR:
1. Compilar: `./mvnw clean package -DskipTests`
2. Ejecutar: `java -jar target/infinito-security-0.0.1-SNAPSHOT.jar`

Con propiedades en línea:
```
java -jar target/infinito-security-0.0.1-SNAPSHOT.jar \
  --server.port=8081 \
  --spring.datasource.url=jdbc:postgresql://localhost:5432/mi_base?currentSchema=security \
  --spring.datasource.username=mi_usuario \
  --spring.datasource.password=mi_password
```

## 4) Verificar que está arriba
Por defecto expone en `http://localhost:8081`.

Prueba rápida:
```
curl -i http://localhost:8081/
```

Endpoints de autenticación (ver código para detalle):
- `POST /auth/register`
- `POST /auth/login`

Consulta `src/main/java/com/infinitosoft/infinitosecurity/controller/AuthController.java` o `src/main/resources/postman.md` para ejemplos de uso.

## 5) Problemas comunes
- Error de conexión a DB: valida URL, puerto, usuario/clave y que PostgreSQL esté activo.
- Falta de permisos para `CREATE EXTENSION pgcrypto`: el arranque puede continuar, pero ajusta permisos o el script según tu entorno.
- Puerto ocupado: cambia con `--server.port=xxxx` o `-Dserver.port=xxxx`.
