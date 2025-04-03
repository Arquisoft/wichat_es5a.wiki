## Fecha: 03/04/2025

## Lista de participantes:
- Cervero
- Pablo
- Marcos
- Miguel
- Gael

## Acuerdo en el Reparto de trabajo adoptados para la próxima sesión.

- Cervero -----> Comprobaciones de datos en login y registrar usuarios. Doble autenticación (enviar correo con código de verificación?). Considerar incluir rachas (más puntos cuando llevas más de 3 preguntas seguidas correctas por ejemplo). Incluir el correo al registrarse y enviar correo de confirmación de creación de la cuenta.

- Pablo -------> test e2e. Incluir historial del usuario en el perfil. Crear ranking. 

- Gael --------> Deshabilitar el botón de hablar con el llm antes de empezar, establecer que solo se pueda usar una vez. Se podría hacer que influyese en la puntuación el hecho de usarlo o no.

- Marcos ------> Cambiar puerto de la aplicación (3000 --> 80?). Evitar que salgan preguntas duplicadas. Empezar internacionalización (mirar cuántos idiomas ponemos). Evitar imágenes arrastrables. Añadir más tests unitarios para subir aún más el coverage (AddUser por ejemplo).

- Miguel ------> Solucionar problemas con css de la aplicación y mejorar interfaz de la aplicación (del perfil). Gestionar mejor la dimensión de las imágenes de las preguntas. Evitar imágenes arrastrables.

## Descripción de las decisiones tomadas

- Deshabilitar el botón de hablar con el llm antes de empezar, establecer que solo se pueda usar una vez. Se podría hacer que influyese en la puntuación el hecho de usarlo o no.
- Hacer test e2e.
- Comprobaciones de datos en login y registrar usuarios. Doble autenticación (enviar correo con código de verificación?).
- Incluir el correo al registrarse y enviar correo de confirmación de creación de la cuenta.
- Cambiar puerto de la aplicación (3000 --> 80?).
- Evitar que salgan preguntas duplicadas.
- Evitar imágenes arrastrables.
- Gestionar mejor la dimensión de las imágenes de las preguntas.
- Empezar internacionalización.
- Solucionar problemas con css de la aplicación y mejorar interfaz de la aplicación (del perfil).
- Incluir historial del usuario en el perfil.
- Crear ranking.
- Añadir más tests unitarios para subir aún más el coverage (AddUser por ejemplo).

### Sin asignar

- Incluir en la documentación información sobre pruebas de usabilidad con usuarios reales.
- Revisar errores documentados por usuarios reales.
- Considerar incluir rachas (más puntos cuando llevas más de 3 preguntas seguidas correctas por ejemplo).
- Arreglar security hotspots (el de Node es un falso positivo).
- Revisar y mejorar el README.md
- Editar la documentación para que MongoDB figure como parte de nuestra aplicación (que no parezca que es algo externo). Primer diagrama punto 3 de la documentación.
- Modificar tiempos y dificultad del juego.
- Test de carga con Gatling.