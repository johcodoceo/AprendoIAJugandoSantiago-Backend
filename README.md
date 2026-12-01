# Aprendo IA Jugando en Santiago — Backend

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-green)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2024.0.1-green)
![Maven](https://img.shields.io/badge/Maven-3.9+-red)
![Database](https://img.shields.io/badge/Database-H2-blue)
![JaCoCo](https://img.shields.io/badge/JaCoCo-Objetivo%2080%25-blue)
![Architecture](https://img.shields.io/badge/Architecture-Microservices-purple)

## 1. Descripción del proyecto

Este repositorio contiene el backend de **Aprendo IA Jugando en Santiago**, una aplicación móvil educativa que busca fomentar el aprendizaje de la inteligencia artificial mediante actividades interactivas, lugares turísticos, códigos QR, fotografías y un sistema de recompensas.

El proyecto fue desarrollado en el contexto de la asignatura **DSY1105 — Desarrollo de Aplicaciones Móviles**.

El backend implementa una arquitectura distribuida basada en tres microservicios de negocio independientes, utilizando Eureka Server para el registro y descubrimiento de servicios y Spring Cloud Gateway como punto de entrada único para la aplicación Android.

## 2. Objetivos

- Implementar una arquitectura de microservicios independiente y mantenible.
- Centralizar las solicitudes mediante API Gateway.
- Implementar descubrimiento dinámico mediante Eureka Server.
- Gestionar retos educativos mediante operaciones CRUD.
- Almacenar fotografías turísticas en el servidor.
- Gestionar el progreso y las recompensas de los jugadores.
- Evitar la duplicación de recompensas.
- Proteger el acceso a las evidencias fotográficas.
- Incorporar pruebas automatizadas y medición de cobertura con JaCoCo.

## 3. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Java 17 | Lenguaje de programación |
| Spring Boot 3.4.5 | Desarrollo de microservicios |
| Spring Cloud 2024.0.1 | Arquitectura distribuida |
| Netflix Eureka | Registro y descubrimiento |
| Spring Cloud Gateway | Enrutamiento de solicitudes |
| Spring Cloud LoadBalancer | Resolución de instancias y balanceo |
| Spring Data JPA | Persistencia de retos |
| Spring JDBC | Persistencia de selfies y progreso |
| H2 Database | Bases de datos independientes |
| Maven | Gestión de dependencias y compilación |
| ZXing | Lectura y validación de códigos QR |
| JUnit 5 | Pruebas automatizadas |
| Mockito | Simulación de dependencias |
| MockMvc | Pruebas de endpoints REST |
| JaCoCo | Medición de cobertura |
| Git y GitHub | Control de versiones |
| Trello | Gestión del proyecto |

## 4. Arquitectura del sistema

El sistema cuenta con tres microservicios de negocio y dos componentes de infraestructura.

```mermaid
flowchart TD
    A["Android - Retrofit"] --> G["API Gateway :8083"]
    A --> W["Open-Meteo API"]

    G --> R["Retos Service :8080"]
    G --> S["Selfies Service :8081"]
    G --> P["Progreso Service :8082"]

    R --> DB1[("H2 - Retos")]
    S --> DB2[("H2 - Selfies")]
    P --> DB3[("H2 - Progreso")]

    S -->|"Comunicación interna"| P

    G -.-> E["Eureka Server :8761"]
    R -.-> E
    S -.-> E
    P -.-> E
```

La aplicación Android se comunica con los tres microservicios mediante el API Gateway. Los servicios se registran en Eureka Server, permitiendo su descubrimiento por nombre.

Cada microservicio de negocio posee su propia base de datos y puede ejecutarse como una aplicación Spring Boot independiente.

## 5. Servicios y puertos

| Servicio | Puerto | Responsabilidad |
|---|---:|---|
| Eureka Server | 8761 | Registro y descubrimiento de servicios |
| API Gateway | 8083 | Punto de entrada único |
| Retos Service | 8080 | Gestión de retos educativos |
| Selfies Service | 8081 | Almacenamiento de fotografías |
| Progreso Service | 8082 | Gestión de puntos y recompensas |

## 6. Estructura del repositorio

```text
AprendoIAJugandoSantiago-Backend/
├── api-gateway/
│   ├── pom.xml
│   └── src/
├── eureka-server/
│   ├── pom.xml
│   └── src/
├── retos-service/
│   ├── pom.xml
│   └── src/
├── selfies-service/
│   ├── pom.xml
│   └── src/
├── progreso-service/
│   ├── pom.xml
│   └── src/
├── .gitignore
└── README.md
```

Cada aplicación dispone de su propia configuración Maven y archivos de código fuente.

Los microservicios de negocio utilizan una separación de responsabilidades basada en:

```text
Controller → Service → Repository → Base de datos
```

## 7. Eureka Server

Eureka Server permite registrar y descubrir automáticamente las aplicaciones distribuidas.

Características:

- Registro automático de servicios.
- Identificación mediante nombres de aplicación.
- Descubrimiento dinámico de instancias.
- Integración con Spring Cloud Gateway.
- Integración con Spring Cloud LoadBalancer.
- Panel de administración.

Panel de Eureka:

http://localhost:8761/

Aplicaciones que deben aparecer registradas:

| Aplicación | Estado esperado |
|---|---|
| APRENDO-IA-GATEWAY | UP |
| APRENDO-IA-RETOS | UP |
| APRENDO-IA-SELFIES | UP |
| APRENDO-IA-PROGRESO | UP |

Eureka Server no necesita registrarse a sí mismo.

## 8. API Gateway

Spring Cloud Gateway centraliza las solicitudes HTTP provenientes de la aplicación Android.

Su puerto de acceso es el **8083**.

Las rutas se configuran utilizando los nombres registrados en Eureka.

| Ruta pública | Destino |
|---|---|
| `/api/retos/**` | `lb://aprendo-ia-retos` |
| `/api/selfies/**` | `lb://aprendo-ia-selfies` |
| `/api/progreso/**` | `lb://aprendo-ia-progreso` |

El prefijo `lb://` permite localizar las instancias utilizando Spring Cloud LoadBalancer.

La configuración principal se encuentra en:

```text
api-gateway/src/main/resources/application.properties
```

El Gateway no publica los endpoints internos responsables de conceder recompensas.

## 9. Microservicio de retos educativos

**Puerto:** 8080

Responsable de administrar los retos educativos disponibles en la aplicación.

Funcionalidades:

- Crear retos.
- Listar retos.
- Consultar retos por identificador.
- Actualizar retos.
- Eliminar retos.
- Validar los datos recibidos.
- Persistir información en H2.

### Endpoints mediante API Gateway

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/retos` | Listar retos |
| GET | `/api/retos/{id}` | Consultar un reto |
| POST | `/api/retos` | Crear reto |
| PUT | `/api/retos/{id}` | Actualizar reto |
| DELETE | `/api/retos/{id}` | Eliminar reto |
| GET | `/api/salud/retos` | Comprobar disponibilidad |

### Ejemplo de solicitud JSON

```json
{
  "titulo": "Aprender inteligencia artificial",
  "descripcion": "Descubrir conceptos de IA mediante códigos QR.",
  "lugar": "Plaza de Armas",
  "completado": false
}
```

## 10. Microservicio de selfies

**Puerto:** 8081

Responsable del almacenamiento, validación, recuperación y eliminación de las fotografías turísticas realizadas por los jugadores.

Funcionalidades:

- Recepción de fotografías mediante `multipart/form-data`.
- Generación de identificadores únicos UUID.
- Validación del formato y tamaño de las imágenes.
- Validación del código QR mediante ZXing.
- Asociación de la fotografía con un propietario y lugar turístico.
- Almacenamiento binario mediante BLOB.
- Recuperación autorizada de fotografías.
- Eliminación controlada de evidencias.
- Coordinación de recompensas con el microservicio de progreso.

### Endpoints mediante API Gateway

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/selfies` | Registrar fotografía |
| GET | `/api/selfies` | Listar evidencias propias |
| GET | `/api/selfies/{id}` | Consultar metadatos |
| GET | `/api/selfies/{id}/foto` | Recuperar fotografía |
| DELETE | `/api/selfies/{id}` | Eliminar fotografía |
| GET | `/api/salud/selfies` | Comprobar disponibilidad |

Las operaciones sobre fotografías requieren una credencial de autorización asociada al propietario.

### Almacenamiento de fotografías

Las fotografías se almacenan dentro de la base de datos H2:

```text
selfies-service/data/selfies.mv.db
```

La imagen se guarda como un objeto binario BLOB, no solamente como una dirección o referencia al archivo del celular.

### Información almacenada

- Identificador UUID.
- Identificador protegido del propietario.
- Identificador del lugar turístico.
- Contenido binario de la fotografía.
- Formato de imagen.
- Fecha de registro.
- Estado de recompensa.
- Estado de eliminación.

## 11. Microservicio de progreso

**Puerto:** 8082

Responsable de gestionar el progreso, puntaje y recompensas de los jugadores.

Funcionalidades:

- Registrar descubrimientos QR.
- Registrar visualizaciones de contenido educativo.
- Consultar progreso.
- Mantener historial de recompensas.
- Registrar bonificaciones por selfies.
- Evitar recompensas duplicadas.
- Persistir información en H2.

### Sistema de puntajes

| Actividad | Recompensa |
|---|---:|
| Primer descubrimiento de un QR | 10 puntos |
| Selfie turística válida | 100 puntos |
| Registro de visualización de video | 0 puntos |

Una selfie válida entrega 100 puntos una sola vez por jugador y lugar turístico.

### Endpoints públicos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/progreso` | Consultar progreso e historial |
| POST | `/api/progreso/qr` | Registrar descubrimiento QR |
| POST | `/api/progreso/video` | Registrar visualización |
| GET | `/api/salud/progreso` | Comprobar disponibilidad |

### Endpoints internos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/internal/qr/{owner}/{point}` | Comprobar descubrimiento previo |
| POST | `/internal/selfies` | Registrar recompensa de selfie |

Los endpoints internos no se exponen mediante API Gateway y requieren una clave de comunicación entre servicios.

## 12. Flujo de almacenamiento de selfies

```mermaid
sequenceDiagram
    participant A as Android
    participant G as API Gateway
    participant S as Selfies Service
    participant P as Progreso Service
    participant D as H2 Selfies

    A->>A: Validar rostro y QR con ML Kit
    A->>G: Enviar fotografía multipart
    G->>S: Enrutar solicitud
    S->>S: Validar imagen y QR
    S->>P: Comprobar descubrimiento QR
    P-->>S: Confirmar descubrimiento
    S->>D: Almacenar fotografía y UUID
    S->>P: Solicitar recompensa
    P->>P: Validar y evitar duplicados
    P-->>S: Confirmar recompensa
    S-->>G: Confirmar evidencia
    G-->>A: Respuesta HTTP
    A->>A: Sincronizar Room
```

Android concede una nueva recompensa local después de recibir la confirmación correspondiente del servidor.

En caso de errores de comunicación, la operación puede reintentarse sin duplicar el premio.

## 13. Bases de datos

Cada microservicio de negocio dispone de una base H2 independiente.

| Microservicio | Archivo |
|---|---|
| Retos | `retos-service/data/retosdb.mv.db` |
| Selfies | `selfies-service/data/selfies.mv.db` |
| Progreso | `progreso-service/data/progreso.mv.db` |

Las bases de datos son persistentes y se generan al iniciar los servicios cuando no existen.

No deben publicarse las bases de datos que contengan información de jugadores o fotografías reales.

## 14. Requisitos de instalación

Antes de ejecutar el backend, instalar:

- Java Development Kit 17.
- Apache Maven 3.9 o compatible.
- Git.
- Visual Studio Code o IntelliJ IDEA.
- Conexión a Internet para descargar dependencias inicialmente.

Comprobar las instalaciones:

```powershell
java -version
mvn -v
git --version
```

## 15. Clonar el repositorio

```powershell
git clone https://github.com/johcodoceo/AprendoIAJugandoSantiago-Backend.git

cd AprendoIAJugandoSantiago-Backend
```

Seleccionar la rama que contiene la arquitectura actualizada si todavía no está integrada en la rama principal.

```powershell
git branch -a
```

## 16. Configurar e iniciar el backend

Ejecutar los siguientes comandos desde PowerShell, en la raíz del repositorio.

### Generar la clave interna de comunicación

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$rng.Dispose()

$env:APP_INTERNAL_SECRET = -join ($bytes | ForEach-Object {
    $_.ToString('x2')
})
```

Esta clave debe ser compartida por los servicios de selfies y progreso.

No debe publicarse en GitHub.

### Iniciar Eureka Server

```powershell
Start-Process powershell.exe -WorkingDirectory (Resolve-Path .\eureka-server) -ArgumentList '-NoExit','-Command','mvn spring-boot:run'
```

Comprobar que Eureka responde en:

http://localhost:8761/

### Iniciar los microservicios y Gateway

Desde la misma consola donde se generó la clave interna:

```powershell
foreach ($service in @(
    'progreso-service',
    'selfies-service',
    'retos-service',
    'api-gateway'
)) {
    Start-Process powershell.exe `
        -WorkingDirectory (Resolve-Path ".\$service") `
        -ArgumentList '-NoExit','-Command','mvn spring-boot:run'
}
```

Mantener abiertas las cinco terminales mientras se utiliza la aplicación.

## 17. Comprobar el funcionamiento

| Servicio | URL |
|---|---|
| Eureka Server | http://localhost:8761/ |
| API Gateway | http://localhost:8083/api/salud |
| Retos Service | http://localhost:8083/api/salud/retos |
| Selfies Service | http://localhost:8083/api/salud/selfies |
| Progreso Service | http://localhost:8083/api/salud/progreso |
| Listado de retos | http://localhost:8083/api/retos |

También es posible ejecutar:

```powershell
Invoke-RestMethod http://localhost:8083/api/salud

foreach ($service in @('retos','selfies','progreso')) {
    Invoke-RestMethod "http://localhost:8083/api/salud/$service"
}
```

Los servicios deben aparecer registrados en Eureka antes de comprobar el enrutamiento.

## 18. Integración con Android

La aplicación móvil utiliza Retrofit para comunicarse con el API Gateway.

| Entorno | Dirección base |
|---|---|
| Emulador Android | `http://10.0.2.2:8083/` |
| Celular físico por Wi-Fi | `http://IP_DEL_PC:8083/` |
| Celular mediante ADB Reverse | `http://127.0.0.1:8083/` |

La dirección se configura en el archivo `gradle.properties` del proyecto Android mediante la propiedad:

```properties
aprendoApiHost=10.0.2.2
```

Para utilizar un celular físico conectado por USB:

```powershell
adb reverse tcp:8083 tcp:8083
```

El dispositivo móvil no necesita acceder directamente a los puertos internos de los microservicios ni al puerto de Eureka.

## 19. Pruebas automatizadas

El proyecto incorpora pruebas mediante JUnit, Mockito y herramientas de integración de Spring Boot.

Se contemplan pruebas de:

- Operaciones CRUD.
- Validación de datos.
- Manejo de errores HTTP.
- Almacenamiento de fotografías.
- Recuperación de evidencias.
- Autorización de propietarios.
- Recompensas duplicadas.
- Validación de códigos QR.
- Enrutamiento del API Gateway.
- Comunicación entre microservicios.

### Ejecutar las pruebas de los cinco proyectos

Desde la raíz del repositorio:

```powershell
foreach ($service in @(
    'eureka-server',
    'retos-service',
    'selfies-service',
    'progreso-service',
    'api-gateway'
)) {
    Push-Location $service

    try {
        mvn clean verify

        if ($LASTEXITCODE -ne 0) {
            throw "Fallaron las pruebas de $service"
        }
    }
    finally {
        Pop-Location
    }
}
```

El resultado esperado para cada proyecto es:

```text
BUILD SUCCESS
```

Los informes de pruebas se generan en:

```text
target/surefire-reports/
```

## 20. Cobertura de código con JaCoCo

JaCoCo permite medir la cobertura alcanzada por las pruebas automatizadas.

Los informes HTML del backend se generan individualmente dentro de cada aplicación:

```text
target/site/jacoco/index.html
```

Ejemplo:

```text
retos-service/target/site/jacoco/index.html
selfies-service/target/site/jacoco/index.html
progreso-service/target/site/jacoco/index.html
api-gateway/target/site/jacoco/index.html
eureka-server/target/site/jacoco/index.html
```

El proyecto Android incorpora un control obligatorio del 80 % de cobertura de instrucciones en los paquetes de lógica seleccionados.

Los informes del backend son independientes de la cobertura Android. Los porcentajes finales deben obtenerse mediante la ejecución real de las pruebas y no deben confundirse con el porcentaje de casos aprobados.

## 21. Consultar fotografías en H2

Para realizar una demostración académica local, es posible habilitar temporalmente la consola H2 en el microservicio de selfies.

Archivo:

```text
selfies-service/src/main/resources/application.properties
```

Configuración temporal:

```properties
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
spring.h2.console.settings.web-allow-others=false
```

Reiniciar el microservicio de selfies e ingresar a:

http://localhost:8081/h2-console

Configuración predeterminada:

| Campo | Valor |
|---|---|
| Driver Class | `org.h2.Driver` |
| JDBC URL | `jdbc:h2:file:./data/selfies;DB_CLOSE_ON_EXIT=FALSE` |
| User Name | `sa` |
| Password | Vacía, salvo configuración personalizada |

Consultar las tablas existentes:

```sql
SHOW TABLES;
```

Consultar los metadatos de fotografías activas:

```sql
SELECT
    ID,
    POINT_ID,
    CREATED_AT,
    OCTET_LENGTH(PHOTO) AS TAMANO_BYTES,
    AWARDED
FROM SELFIE
WHERE DELETED = FALSE;
```

La consulta permite demostrar la existencia de identificadores únicos y contenido binario almacenado.

Deshabilitar nuevamente la consola H2 después de realizar las comprobaciones.

## 22. Seguridad y privacidad

El proyecto incorpora medidas de seguridad apropiadas para un entorno académico:

- Credenciales de acceso asociadas al propietario de cada evidencia.
- Protección de endpoints internos mediante clave compartida.
- Validación de imágenes y códigos QR.
- Restricción del tamaño de fotografías.
- Generación de identificadores UUID.
- Eliminación de metadatos EXIF mediante recodificación.
- Prevención de recompensas duplicadas.
- Restricción de acceso a fotografías de otros propietarios.
- Exclusión de rutas internas en API Gateway.

La detección facial se realiza en Android mediante ML Kit. El servidor valida el QR de la fotografía mediante ZXing.

La solución utiliza credenciales por instalación y jugador, no un sistema completo de autenticación centralizada de producción.

Para una implementación productiva sería necesario incorporar HTTPS, autenticación centralizada, autorización por roles, cifrado y políticas adicionales de protección de datos.

## 23. Control de versiones

El proyecto utiliza Git y GitHub para el control de versiones.

No deben publicarse:

- Bases de datos con fotografías.
- Contraseñas.
- Claves de comunicación interna.
- Archivos `.env` privados.
- Claves de firma digital.
- Archivos temporales de compilación.

Configuración recomendada de `.gitignore`:

```gitignore
**/target/
**/data/
*.mv.db
*.trace.db
*.lock.db

.idea/
.vscode/
*.iml

.env
.env.*
!.env.example

*.jks
*.keystore
keystore.properties

*.log
*.tmp
Thumbs.db
.DS_Store
```

## 24. Gestión del proyecto

La planificación y seguimiento de actividades se realiza mediante Trello, utilizando una organización Kanban.

El tablero permite gestionar:

- Análisis de requerimientos.
- Diseño de arquitectura.
- Desarrollo de microservicios.
- Integración con Android.
- Corrección de errores.
- Pruebas automatizadas.
- Documentación.
- Evidencias de funcionamiento.
- Preparación de entrega y defensa técnica.

**Tablero Trello:**

[Aprendo IA Jugando en Santiago](https://trello.com/b/24KyexRk/aprendo-ia-jugando-en-santiago)

## 25. Solución de problemas frecuentes

| Problema | Posible solución |
|---|---|
| Puerto ocupado | Comprobar procesos que utilizan el puerto |
| Microservicio no aparece en Eureka | Revisar configuración e inicio del servicio |
| Error HTTP 503 | Verificar registro y disponibilidad del microservicio |
| Error HTTP 401 | Revisar credencial de autorización |
| Error HTTP 404 | Revisar ruta, identificador o permisos |
| Error al subir fotografía | Revisar formato, tamaño, QR y conexión |
| Selfies sin recompensa | Revisar comunicación con Progreso Service |
| Android no conecta | Revisar IP, Gateway y firewall |
| Error Maven | Revisar Java 17 y dependencias |
| Cobertura insuficiente | Revisar clases no cubiertas y agregar pruebas |

## 26. Repositorios y enlaces

**Backend:**

https://github.com/johcodoceo/AprendoIAJugandoSantiago-Backend

**Aplicación Android:**

https://github.com/johcodoceo/AprendoIAJugandoSantiago

**Gestión de actividades:**

https://trello.com/b/24KyexRk/aprendo-ia-jugando-en-santiago

## 27. Información académica

- Proyecto: Aprendo IA Jugando en Santiago.
- Asignatura: DSY1105 — Desarrollo de Aplicaciones Móviles.
- Desarrollador: Johan Codoceo.
- Año: 2026.
- Arquitectura: Microservicios.
- Plataforma móvil: Android.

## 28. Conclusión

Aprendo IA Jugando en Santiago implementa una arquitectura distribuida que permite separar las responsabilidades del sistema, centralizar las solicitudes mediante API Gateway y descubrir los servicios utilizando Eureka Server.

La incorporación de los microservicios de selfies y progreso permite almacenar evidencias fotográficas en el backend, gestionar recompensas y sincronizar información con la aplicación móvil.

El uso de pruebas automatizadas, JaCoCo, GitHub y Trello contribuye a la calidad, mantenibilidad y organización del proyecto.

---

**Aprendo IA Jugando en Santiago — Backend**

Proyecto académico de Desarrollo de Aplicaciones Móviles, 2026.
