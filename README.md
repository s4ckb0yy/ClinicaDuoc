# ClinicaDuoc
# ClinicaDuoc - Sistema de Gestión Clínica

## Descripción
Sistema de gestión clínica desarrollado con arquitectura de microservicios usando Spring Boot 3.5.13 y Java 21.

## Integrantes
- Enzo Salas (Líder / Programador) - en.salasg@duocuc.cl
- Benjamín Bustos (Tester QA) - benj.bustosg@duocuc.cl
- Maximiliano Navarrete (Analista QA) - maxim.navarrete@duocuc.cl

## Microservicios
| Servicio | Puerto | Base de Datos |
|----------|--------|---------------|
| ClinicaDuoc | 8080 | clinicaduoc |
| MedicoService | 8081 | db_medicos |
| CitasService | 8082 | db_citas |
| FarmaciaService | 8083 | db_farmacia |
| HistorialService | 8084 | db_historial |
| EspecialidadService | 8085 | db_especialidades |
| SalaService | 8086 | db_salas |
| ExamenService | 8087 | db_examenes |
| SeguroService | 8088 | db_seguros |
| PersonalService | 8089 | db_personal |
| ApiGateway | 8090 | - |

## Tecnologías
- Spring Boot 3.5.13
- Java 21
- MySQL 8.4
- Flyway
- Swagger/OpenAPI
- HATEOAS
- JWT
- JUnit 5 + Mockito + DataFaker
- Spring Cloud Gateway

## Cómo ejecutar

### Requisitos
- Java 21
- MySQL (Laragon)
- Postman

### Pasos
1. Crear las bases de datos en MySQL
2. Levantar cada servicio con `mvnw.cmd spring-boot:run`
3. Acceder a Swagger en `http://localhost:{puerto}/swagger-ui.html`

## Rutas del Gateway
- `http://localhost:8090/api/v1/pacientes`
- `http://localhost:8090/medicos`
- `http://localhost:8090/auth/login`

## Swagger
- http://localhost:8080/swagger-ui.html
- http://localhost:8081/swagger-ui.html
- Usuario administrador por defecto: `admin` / `1234`
