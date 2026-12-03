# eureka-server

Registro y descubrimiento de servicios del sistema bancario.

## Stack y persistencia

- **Stack:** Spring Cloud Netflix Eureka Server + WebFlux
- **Persistencia:** Sin base de datos. Registro en memoria.
- **Puerto:** 8761
- **Contrato OpenAPI:** ver `src/main/resources/openapi/`

## Endpoints principales

- `/ -> consola Eureka`
- `/actuator/health -> estado del registro`

## Configuracion

Variables de entorno: `EUREKA_SERVER_PORT`.
Los valores por defecto de desarrollo estan en `application.yml`; la configuracion centralizada
en `config-server/src/main/resources/config/` del repositorio de infraestructura.

Los microservicios se registran con su spring.application.name estable (customer-service, account-service, etc.).

## Arranque

```powershell
.\mvnw.cmd -B -ntp clean package
.\mvnw.cmd -jar target/eureka-server-0.0.1-SNAPSHOT.jar
```

## Calidad

```powershell
.\mvnw.cmd -B -ntp checkstyle:check
.\mvnw.cmd -B -ntp verify
```

CI/CD: ver `CI-CD.md`. Instrucciones completas de la plataforma: `InstruccionesParteIII.md` en la raiz.
