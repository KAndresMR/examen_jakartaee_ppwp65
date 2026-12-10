# Examen Jakarta EE - Gestión de Candidatos

Proyecto de examen para Programación y Plataformas Web (periodo 65, UPS): registro y consulta de candidatos por cédula con frontend en Angular y API REST en Jakarta EE conectada a PostgreSQL.

## Tecnologías

- Frontend: Angular 18 (`^18.2.0`), TypeScript `~5.5.2`, RxJS `~7.8.0`
- Backend: Jakarta EE `9.1.0`, JAX-RS / Jersey (`2.30.1`), JPA / Hibernate, PostgreSQL JDBC (`42.2.5`), Java 17, Maven (`war`)

## Estructura

- `front/`: aplicación Angular con `CandidatesService` apuntando a `http://localhost:8080/jakarta-1.0-SNAPSHOT/api/candidates`.
- `jakarta/`: backend Maven con entidad `Candidate`, `CandidateDAO`, endpoints REST en `CandidateService` (`POST` y `GET /{cedula}`), `CORSFilter` y `persistence.xml` (`java:/PostgresDS`).

## Cómo ejecutarlo

Backend (requiere servidor compatible con Jakarta EE y datasource `java:/PostgresDS` en PostgreSQL):

```bash
cd jakarta
mvn clean package
```

Frontend:

```bash
cd front
npm install
npm start
```

Disponible en `http://localhost:4200/`.

## Estado / notas

Examen académico sin mantenimiento. La carpeta compilada `jakarta/target/` está versionada en Git y debería ignorarse. En `front/src/app/app.component.html`, la tabla de consulta conserva columnas de otra plantilla (`consumo`, `deudaPendiente`) en lugar de los campos de `Candidate`.
