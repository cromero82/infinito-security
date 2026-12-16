# Postman – Endpoints de Autenticación (cURL y Colección)

Este documento contiene:
- ejemplos cURL listos para usar de los endpoints del controlador `AuthController` bajo `/auth/**`.
- una Colección Postman (JSON v2.1) que puedes importar directamente.

Nota: Los ejemplos cURL de abajo usan la URL completa para que el import en Postman sea limpio. Si ejecutas en terminal (Bash), puedes sustituirla por una variable de entorno a tu gusto.

## Variables
- baseUrl (solo en la colección Postman): URL base del backend. Por defecto: `http://localhost:8081`.
- jwt (solo en la colección Postman): tu token JWT.

---

## cURL por endpoint

Los siguientes cURL usan la URL completa `http://localhost:8081` para que puedas importarlos en Postman directamente (Import > Raw text). Si tu backend corre en otra URL, cámbiala manualmente.

1) Registro de usuario

```
curl --location --request POST "http://localhost:8081/auth/registro" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "nombre": "Juan Perez",
    "correoElectronico": "juan.perez@example.com",
    "contrasena": "P4ssw0rd!",
    "telefono": "+52 555-555-5555"
  }'
```

Respuesta esperada: 201 Created con el UUID del usuario creado en el body.

2) Login (genera y devuelve JWT)

```
curl --location --request POST "http://localhost:8081/auth/login" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "correoElectronico": "juan.perez@example.com",
    "contrasena": "P4ssw0rd!"
  }'
```

Respuesta esperada: 200 OK con el token JWT como string en el body.
Nota: si el login te devolvía antes “Illegal base64 character: '~'”, ya no ocurrirá. El backend ahora acepta secretos JWT en Base64 o en texto plano.

3) Validar token

```
curl --location --request POST "http://localhost:8081/auth/validate" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "token": "REEMPLAZA_AQUI_TU_JWT"
  }'
```

Respuesta: `true` o `false`.

4) ¿Token expirado?

```
curl --location --request POST "http://localhost:8081/auth/is-expired" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "token": "REEMPLAZA_AQUI_TU_JWT"
  }'
```

Respuesta: `true` si expiró, `false` si aún es válido.

5) Logout (no-op actualmente)

```
curl --location --request POST "http://localhost:8081/auth/logout" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "token": "REEMPLAZA_AQUI_TU_JWT"
  }' --write-out "\nHTTP %{http_code}\n"
```

Respuesta: 204 No Content.

6) Obtener claims (UserInfo)

```
curl --location --request POST "http://localhost:8081/auth/claims" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "token": "REEMPLAZA_AQUI_TU_JWT"
  }'
```

Respuesta esperada: objeto JSON con `nombre`, `correoElectronico`, `telefono` y `roles`.

Ejemplo de respuesta:
```
{
  "nombre": "Juan Perez",
  "correoElectronico": "juan.perez@example.com",
  "telefono": "+52 555-555-5555",
  "roles": [
    { "sigla": "invitado", "nombre": "Invitado" }
  ]
}
```

Sugerencia (usando la colección Postman):
- Primero ejecuta la petición "Login"; el test guarda automáticamente el token en la variable de entorno `{{jwt}}`.
- Luego ejecuta "Claims"; usa este body:
```
{
  "token": "{{jwt}}"
}
```

7) Obtener ID de usuario por correo

```
curl --location --request GET "http://localhost:8081/auth/usuario-id?correoElectronico=juan.perez@example.com"
```

Respuestas esperadas:
- 200 OK con el UUID del usuario en el body, por ejemplo: `"3f7a6e9a-1234-4bcd-8f90-abcdef123456"`
- 404 Not Found con el mensaje: `"Usuario no encontrado"`

---

## Cómo importar en Postman

- Método 1 (cURL):
  - Copia un cURL de los anteriores.
  - En Postman: Import > Raw text > pega el cURL > Continue > Import.
