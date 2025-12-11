# MOD_6_INDIVIDUAL_2


M6_AE2_ABP-Ejercicio individual[Actividad Evaluada]

Ejercicio individual
Contexto

Eres parte del equipo de desarrollo de una startup que necesita construir rápidamente un prototipo funcional de una aplicación web para la gestión de contactos personales.
El objetivo es que el sistema permita registrar, listar y visualizar contactos con nombre, correo y número telefónico. Debes estructurar correctamente el proyecto utilizando Spring Boot, asegurarte de que siga el modelo MVC, y aplicar buenas prácticas como inyección de dependencias, uso de anotaciones, y separación de capas.


Instrucciones

1. Creación del proyecto Spring Boot

Usando Spring Tool Suite (STS), crea un proyecto Spring Boot con el módulo spring-boot-starter-web.

Asegúrate de incluir soporte para la tecnología de vista que elijas (JSP o Thymeleaf) y anota por qué la seleccionaste.

Agrega al pom.xml las dependencias necesarias para tu vista, el servidor embebido (Tomcat), y pruebas con spring-boot-starter-test.

2. Configuraciones iniciales y log

Configura el application.properties para especificar:

Puerto del servidor

Ruta de vistas

Configuración del log (logging.level.org.springframework=DEBUG o similar)

3. Creación de entidades y beans

Crea una clase Contacto con los atributos nombre, correo, telefono.

Define esta clase como un Bean de Spring y asegúrate de usar anotaciones correctas.

Documenta cuál fue el propósito de las anotaciones utilizadas (@Component, @Bean, etc.)

4. Capa de servicio y controladores

Crea una interfaz ContactoService y una clase ContactoServiceImpl con una lista local de contactos (puede ser una lista estática por ahora).

Implementa métodos para registrar un contacto, obtener todos y buscar por nombre.

Anota la clase como @Service y utiliza @Autowired para inyectarla en el controlador.

Crea un controlador con al menos:

Una acción para mostrar el formulario

Una acción para recibir el formulario (POST)

Una acción para listar contactos registrados

5. Vistas y flujo de datos

Diseña al menos dos vistas: una para capturar datos y otra para mostrarlos en lista.

Utiliza JSTL o Thymeleaf (dependiendo de la configuración) para:

Mostrar mensajes con c:out o ${}

Condicionar contenido con c:if

Iterar contactos con c:forEach

Asegúrate de que los datos viajen del controlador a la vista y viceversa correctamente.

6. Validación y pruebas

Agrega validación básica en el formulario (campos obligatorios).

Crea una clase de prueba de unidad que verifique que el servicio agrega y lista contactos correctamente utilizando @Test.

7. Empaquetamiento final

Configura el proyecto para que pueda empaquetarse como un archivo .war.

Ejecuta el comando Maven correspondiente (mvn package) y documenta el archivo generado.


Entrega

Archivo zip o enlace a Github con el código.
Duración: 1 jornada de clases.
Ejecución: Individual.
