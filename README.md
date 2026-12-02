# Sistema de Gestión y Triage Hospitalario (Java)

Aplicación desarrollada en Java para la gestión, asignación médica y priorización dinámica de atención de pacientes en un entorno hospitalario, implementando estructuras de datos dinámicas desde cero.

## Características principales

* **Gestión dinámica de pacientes (Triage):** Cola de atención basada en listas doblemente enlazadas (`Lista_Doble`) con inserción y reordenamiento automático en tiempo real según el nivel de urgencia médica.
* **Administración de personal médico:** Registro y gestión de doctores disponibles (`Doctor`, `Lista_Doctores`) para la asignación eficiente de consultas.
* **Validaciones y operaciones:** Control de integridad de datos de entrada (`Validaciones`) y ejecución de flujo operativo completo (`Operaciones`, `Menu`).
* **Persistencia de datos:** Almacenamiento y recuperación de registros del sistema.

## Estructura del proyecto

* `Paciente.java` / `Doctor.java`: Modelos de entidad con atributos y encapsulamiento.
* `Lista_Doble.java` / `Lista_Doctores.java`: Implementación manual de estructuras de datos dinámicas.
* `Operaciones.java` / `Validaciones.java`: Lógica de negocio, reglas de prioridad y validación de datos.
* `Menu.java` / `Trabajo_definitivo_estructura_de_datos.java`: Interfaz de consola y punto de entrada de la aplicación.

## Tecnologías utilizadas

* **Lenguaje:** Java
* **Gestor de dependencias / Build:** Apache Maven (`pom.xml`)
* **Conceptos aplicados:** Programación Orientada a Objetos (POO), Estructuras de Datos (Listas Doblemente Enlazadas), Manejo de Archivos.

## Cómo ejecutarlo

1. Clona el repositorio:
   ```bash
   git clone [https://github.com/Camilo-Cardona7/sistema-triage-hospitalario.git](https://github.com/Camilo-Cardona7/sistema-triage-hospitalario.git)
