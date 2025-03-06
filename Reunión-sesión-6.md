## Fecha: 06/03/2025

## Lista de participantes:
- Cervero
- Pablo
- Néstor
- Marcos
- Gael

## Acuerdo en el Reparto de trabajo adoptados para la próxima sesión.

Cervero--->Arreglar el Front-End de la ventana de Juego, añadirle css y probar su despliegue en local. Añadir generación de pistas mediante LLM

Pablo-----> Conectar Back-End con Front-End para que aparezcan las preguntas. Encargarse de la sesión de usuario.

Gael---->Añadir generación de pistas mediante LLM

Néstor---->Meter las preguntas de WikiData en la Base de Datos

Marcos----->Desplegar la aplicación una vez esté completado el prototipo y hacer una ventana de Perfil para el front-end

Miguel----->Realizar algunos test iniciales para las clases ya existentes y que estas no den error en SonarQube

## Revisión de estado de tareas en reuniones anteriores

[Crear la ventana Home y demás clases del front-end, casi todo el prototipo](https://github.com/Arquisoft/wichat_es5a/pull/91) 

[Ventana de juego con temporizador](https://github.com/Arquisoft/wichat_es5a/pull/93)

[Arreglar la API_KEY filtrada](https://github.com/Arquisoft/wichat_es5a/pull/89)

[Archivos y modificado para añadir wikiService](https://github.com/Arquisoft/wichat_es5a/pull/95)

[Validación Base de Datos](https://github.com/Arquisoft/wichat_es5a/pull/94)

## Descripción de las decisiones tomadas

Hemos decidido no utilizar TypeScript para la aplicación y quedarnos solo con JavaScript, esto es debido a que nos sentimos más cómodos trabajando en este lenguaje, además de que muchas de las clases del esqueleto venían ya en JavaScript y hemos estado implementando partes del Front-End y de la comunicación con WikiData con JavaScript.

Hemos decidido que para un prototipo más avanzado haya internacionalización en la aplicación y control de la sesión de usuarios en la aplicación.

En vista del prototipo de la siguiente semana hemos decidido juntar todas las partes del Front-End con un esquema de aplicación funcional, realizar algunos test, juntarlo con la comunicación con WikiData para así poder sacar las preguntas y tener un estado de juego inicial y desplegar el proyecto y hacer una release.
