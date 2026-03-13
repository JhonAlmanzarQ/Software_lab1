# 📚 Demo Académico — Lab 01

Proyecto desarrollado para el **Lab 01 de Ingeniería de Software III**, enfocado en la construcción de un módulo inicial de **Estudiantes** usando **Spring Boot**, **arquitectura por capas** y **base de datos H2 en memoria**.

El objetivo principal es aplicar una separación clara de responsabilidades entre **Controller, Service y Repository**, además de implementar una regla básica de negocio: **email único**.

## 🚀 Tecnologías usadas

- Java 21
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven

## 🏗️ Arquitectura

El proyecto sigue una **arquitectura por capas**, con el flujo:

`HTTP → Controller → Service → Repository → H2`

Esto permite mantener el código organizado, facilitar las pruebas y separar la lógica de negocio del acceso a datos.

## ⚙️ Funcionalidades

- Crear estudiantes
- Listar estudiantes
- Validar email único
- Precarga de datos iniciales
- Consola H2 habilitada para pruebas

## ▶️ Cómo ejecutar

1. Clona el repositorio.
2. Abre el proyecto en tu IDE.
3. Verifica que tengas **Java 21** instalado.
4. Ejecuta la aplicación con Maven o directamente desde Spring Boot.

## 🔗 Endpoints principales

- `GET /api/estudiantes` → listar estudiantes
- `POST /api/estudiantes` → crear estudiante

## 🗄️ Consola H2

Disponible en:

`http://localhost:8080/h2-console`

Configuración básica:

- **JDBC URL:** `jdbc:h2:mem:demoacademico`
- **User:** `sa`
- **Password:** vacío

## ✨ Autor

Proyecto realizado como práctica académica para la materia **Ingeniería de Software III**.
