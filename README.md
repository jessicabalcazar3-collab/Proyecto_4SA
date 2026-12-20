# ReservaCanchaPro

Sistema de gestión de reservas de canchas deportivas.
Aplicación de escritorio en Java (NetBeans) conectada a MySQL mediante JDBC.

**Universidad Agraria del Ecuador**
Carrera de Ciencias de la Computación (modalidad en línea)
Asignatura: Lenguaje de Programación 3, 4.º semestre, paralelo 4SA
Docente: Ing. Bryan Vélez, MSc.

## Grupo 12

- Jessica Viviana Balcazar Vera (líder)
- Miguel Andre Velez Banguera
- Gaby Yadira Rosero Garces
- Alan Alexander Yagual Peñafiel

## Descripción

Muchos complejos de canchas toman las reservas por WhatsApp, llamadas o cuaderno,
lo que provoca cruces de horario y pérdida de registros. ReservaCanchaPro registra
clientes, canchas, reservas y pagos, y evita que una cancha se reserve dos veces
en la misma fecha y franja horaria.

## Funcionalidades

- Registro de cuenta e inicio de sesión con validaciones
- CRUD de clientes, canchas, reservas y pagos
- Validación de cruce de horarios
- Reportes para el administrador: reservas por fechas, ingresos, pendientes de pago y uso de canchas

## Tecnologías

- Java (JDK) y NetBeans (Java Swing)
- MySQL administrado con phpMyAdmin
- XAMPP (Apache y MySQL)
- Conector JDBC `mysql-connector-j`

## Base de datos

Tablas: `usuarios`, `clientes`, `canchas`, `reservas` y `pagos`.
El script `.sql` está en la carpeta `database/`.

## Cómo ejecutar

1. Encender Apache y MySQL en XAMPP.
2. Importar el archivo `.sql` desde phpMyAdmin.
3. Abrir el proyecto en NetBeans y agregar el conector JDBC.
4. Ejecutar el proyecto.

## Estructura del repositorio
- `docs/`: documentos del proyecto (propuesta, especificación y manuales)
- `database/`: script SQL
- `src/`: código fuente de la aplicación

- `docs/`: documentos del proyecto (propuesta, especificación y manuales)
- `database/`: script SQL
- `src/`: código fuente de la aplicación
