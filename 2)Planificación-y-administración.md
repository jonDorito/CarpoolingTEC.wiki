# Planificación y administración

### a) Lista de features e historias de usuario:
[Historias de Usuario](https://drive.google.com/open?id=1SHqladtrzb6KKyHGZLf4MKTgpelamIUQkfwupEka77k)
### b) Distribución de historias de usuario por criticalidad:
[Distribución de historias de usuario por criticalidad](https://drive.google.com/file/d/1jFwDl4RXRPvQDiNVy6FqXTdqmgM_mrWJ/view?usp=sharing)
### c) Plan de iteraciones que agrupan cada bloque de historias de usuario (Desarrollo incremental):
[Plan de iteraciones](https://drive.google.com/file/d/1vKLQXt9-icCCfePvY-UhGD7LUGPswG25/view?usp=sharing)
### d) Descomposición de cada user story en tareas:
[Descomposicion de User Stories en tareas](https://drive.google.com/open?id=1_9TALExr3o81C4UYADwIOlQZe-zty7C9)
### e) Asignación de tareas a cada miembro:

1. David Quesada:
     - Implementación de registro por LinkedIn y Facebook, registro de carnet por código de barras, parte del interfaz gráfico y lógica del driverApp. 
  - Clases:
     - MainScreen
     - ProfileScreen
     - BarcodeReaderScreen
     - Driver
     - Vehicle
     - SingletonClass

  - Objetivos Generales:
     - Permitir registro de datos personales importantes para la aplicación por medio de LinkedIn o Facebook.
     - Habilitar la opción de registrar el número de carnet por medio de un lector de códigos de barras 128 set b.

2. Jonathan Gonzalez:
     - Manejo del Servidor(Liberty Dynamic Web Application), conexiones cliente-servidor y student-driver
  - Clases:
     - CarpoolingServer
     - Client_connection
     - Database
     - Driver Resource
     - Student Resource
  - Objetivo General:
     - Asegurar una conexion del servidor al cliente y viceversa. Ademas dar seguimiento a la sesion en la que se encuentra el dispositivo actualmente. Conexion StudentApp y DriverApp

3. José Adrián Trejos:
     - Utilidad del servidor
  - Clases:
     - Conceccion y Destino
     - AlgoritmosDijkstra
     - Grafo (Tiene una lista de connecciones y destinos)
     - NodoG  (Nodos del Grafo)
     - Server (se encarga de manejar todas las clases)
     - Usuarios 
     - Viajes (Contienen la informacion necesaria para llevar un registro)
     - Nodo y Lista

  - Objetivo General:
     - Funcionamiento del servidor

4. Viviana Villalobos Valverde:
     - Estructura de la studentApp y conexión con el servidor.
     - Estructura de la driverApp y conexión con el servidor.
  - Clases:
     - MainScreen
     - ProfileScreen
     - NewTripScreen
     - Drive
     - ReviewScreen
     - Map
  - Objetivos Generales:
     - Asegurar estructura de ambas aplicaciones así como su conexión exitosa con el servidor creado.
