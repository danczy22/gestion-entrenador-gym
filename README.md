# Gestión de clientes, rutinas y sesiones para un entrenador personal

Aplicación web para que un entrenador personal gestione a sus clientes, les asigne rutinas, agende sesiones individuales y registre su progreso. Los clientes consultan todo desde el móvil o el ordenador.

Proyecto Intermodular del Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web (FPEuroformac, modalidad virtual), curso 2026-2027.

> **Caso práctico:** el proyecto se plantea como un supuesto práctico de un entrenador personal que trabaja con clientes de un gimnasio como Dreamfit Móstoles. Es un caso hipotético, sin ningún acuerdo comercial real.

## Autor y tutora

- **Autor:** Dan Czyzewski Dabrowski
- **Tutora:** Simona Ionescu

## Perfiles de usuario

- **Entrenador (administrador):** gestiona clientes, rutinas, disponibilidad y progreso.
- **Cliente:** consulta su rutina, reserva y cancela sesiones individuales y ve su evolución.

## Funcionalidades

### Principales

- Registro e inicio de sesión con roles (entrenador y cliente).
- Gestión de clientes por parte del entrenador (alta, edición y baja).
- Creación de rutinas con ejercicios, series y repeticiones, y asignación a los clientes.
- Definición de la disponibilidad del entrenador y reserva y cancelación de sesiones individuales, evitando reservas duplicadas.
- Registro del progreso (peso, medidas y marcas) y consulta por parte del cliente.

### Secundarias

- Gráficas de evolución del progreso.
- Recordatorio por correo electrónico antes de cada sesión.
- Enlaces a vídeos explicativos de cada ejercicio.

## Tecnologías

| Parte | Tecnología |
| --- | --- |
| Backend | Java con Spring Boot (API REST) |
| Base de datos | MySQL |
| Frontend | React |
| Herramientas | IntelliJ IDEA, Visual Studio Code, Postman |
| Control de versiones | Git y GitHub |
| Organización | Tablero Kanban en GitHub Projects |

**Arquitectura:** el frontend en React consume la API REST de Spring Boot, que accede a la base de datos MySQL. El acceso se controla con autenticación y roles.

## Metodología

Se sigue una metodología Kanban (Pendiente, En curso y Hecho), desarrollando las funcionalidades una a una y probando cada una antes de pasar a la siguiente. Los commits son frecuentes y con mensajes descriptivos.

## Estado del proyecto

En fase de anteproyecto. La estructura del código, la instalación y el manual de uso se añadirán durante el desarrollo.

## Instalación y ejecución

_Pendiente de completar cuando haya una primera versión._
