# EcoAPI

Backend en Spring Boot para **EcoRecicla**: gestiona usuarios y roles, puntos de acopio, rutas diarias de los operarios y pesajes de material reciclable. Persiste en PostgreSQL y es consumido por la aplicación móvil [EcoRutas](https://github.com/Pardave03/EcoRutas).

> **Estado:** en desarrollo inicial. El código actual implementa la persistencia (entidades, repositorios y datos iniciales) y el endpoint de salud `GET /api/v1/salud`. Los endpoints de negocio que usa EcoRutas (`/api/v1/auth/login`, `/api/v1/usuarios/me`, `/api/v1/puntos`, `/api/v1/rutas/hoy`, `/api/v1/pesajes`) **todavía no aparecen en este código**; por completar.

## Tecnologías

- Java 17
- Spring Boot 4.1.2 (Web MVC, Data JPA, Security, HATEOAS, Validation)
- PostgreSQL (driver `org.postgresql`)
- Maven (con Maven Wrapper `mvnw` incluido)
- Spring Boot DevTools (solo desarrollo)

## Estructura de carpetas

```text
EcoAPI/
├── pom.xml
├── mvnw / mvnw.cmd          # Maven Wrapper
├── .env.example             # Nombres de variables de entorno (sin valores)
├── src/
│   ├── main/
│   │   ├── java/pe/upeu/ecorecicla/
│   │   │   ├── EcoapiApplication.java
│   │   │   ├── SecurityConfig.java        # Reglas de acceso HTTP
│   │   │   ├── SaludController.java       # GET /api/v1/salud
│   │   │   └── persistence/               # Entidades JPA, repositorios y datos iniciales
│   │   └── resources/application.properties
│   └── test/java/pe/upeu/ecorecicla/      # Prueba de carga de contexto
```

### Modelo de datos (persistence)

Entidades JPA y tablas principales:

| Entidad | Tabla | Descripción |
| --- | --- | --- |
| `Usuario` | `usuarios` | Usuario con hash de contraseña (`password_hash`) |
| `Rol` / `NombreRol` | `roles` | Roles del sistema |
| `Privilegio` | `privilegios` | Permisos asociados a roles |
| `PuntoAcopio` | `puntos_acopio` | Puntos de recolección |
| `Ruta` / `EstadoRuta` | `rutas` | Ruta de un operario para una fecha |
| `RutaPunto` | `ruta_puntos` | Puntos incluidos en cada ruta |
| `Pesaje` / `EstadoPesaje` | `pesajes` | Pesajes registrados en un punto |

`spring.jpa.hibernate.ddl-auto=update`: el esquema se crea o actualiza automáticamente al arrancar.

## Requisitos

- JDK 17
- PostgreSQL accesible con los datos de conexión configurados abajo
- No es necesario instalar Maven: usa `./mvnw` (o `mvnw.cmd` en Windows)

## Variables de entorno

Definidas en `.env.example`. Son las únicas que lee `application.properties`:

| Variable | Obligatoria | Valor por defecto en `application.properties` |
| --- | --- | --- |
| `DB_HOST` | No | `localhost` |
| `DB_PORT` | No | `5432` |
| `DB_NAME` | No | `ecorecicla_db` |
| `DB_USER` | No | `eco_user` |
| `DB_PASSWORD` | **Sí** (no tiene valor por defecto) | — |

Copia `.env.example` a tu entorno local y define los valores reales fuera del repositorio. No los escribas en archivos versionados.

## Instalación

```bash
git clone https://github.com/Pardave03/EcoAPI.git
cd EcoAPI
```

Crea la base de datos y el usuario en PostgreSQL con los nombres que uses en `DB_NAME` y `DB_USER`. Las instrucciones exactas para crearlos no están en el repositorio; por completar.

## Cómo ejecutarlo

Desarrollo (en Linux/macOS, exporta las variables antes de arrancar):

```bash
export DB_HOST=localhost DB_PORT=5432 DB_NAME=ecorecicla_db DB_USER=eco_user DB_PASSWORD='<tu-contraseña>'
./mvnw spring-boot:run
```

En Windows usa `mvnw.cmd spring-boot:run` con las variables definidas en la sesión.

Pruebas:

```bash
./mvnw test
```

Compilación del paquete:

```bash
./mvnw package
```

La API queda disponible en `http://localhost:8080` (puerto por defecto de Spring Boot; por completar si se cambia).

## Datos iniciales

La clase `DatosIniciales` crea roles, privilegios y usuarios de demostración al arrancar. Se activa con la propiedad `ecoapi.seed.enabled` (activa por defecto si no se define). Los usuarios de demostración son `operario1`, `supervisor1` y `admin`; sus contraseñas no se documentan aquí. Desactívala en entornos reales con `ecoapi.seed.enabled=false`.

## Endpoints

| Método | Ruta | Acceso | Descripción |
| --- | --- | --- | --- |
| GET | `/api/v1/salud` | Público | Comprobación de estado; responde `{"estado": "OK"}` |
| — | Resto de rutas | Autenticado | Cualquier otra ruta requiere autenticación según `SecurityConfig` |

Endpoints de negocio consumidos por EcoRutas (por completar, no implementados en este código): `POST /api/v1/auth/login`, `GET /api/v1/usuarios/me`, `GET /api/v1/puntos`, `GET /api/v1/rutas/hoy`, `POST /api/v1/pesajes`.

El mecanismo de autenticación (login, emisión de token) todavía no está implementado en este código; por completar.

## Autor

**Pardave03**
