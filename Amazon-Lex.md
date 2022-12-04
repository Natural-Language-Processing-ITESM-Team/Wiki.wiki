Para este proyecto, tuvimos que configurar varios chatbots. Uno de ellos fue Amazon Lex. Para configurar Amazon Lex, es necesario crear un bot. 
### Los pasos clave que seguí para configurar el bot (dejar las demás opciones como la opción por defecto).

(Se considera que ya se tiene una cuenta de AWS)
1. Escribir en el buscador de la consola de AWS: lex; entrar a Lex.
2. Crear bot en blanco
3. Asignar nombre al bot.
4. Escoger lenguaje adecuado (yo escogí Español de Latinoamérica por la naturaleza del proyecto)


### Los pasos clave para configurar los intents que soportan la conversación con el cliente:
1. Seleccionar al bot creado
2. Entrar a los intents bajo el lenguaje escogido del bot

<img width="265" alt="Screen Shot 2022-12-04 at 11 33 16" src="https://user-images.githubusercontent.com/113742153/205506152-01b621eb-d202-4f47-9017-ff97159c5de2.png">

3. Añadir intent vacío (Add empty intent)

Para cada intent yo usé el nuevo "Visual Builder" porque permite configurar de forma más veloz el flujo de la conversación. Los intents que generé son los siguientes y en conjunto sirven para saludar y dar información al cliente sobre carreras en el Tecnológico de Monterrey:
* ConfirmarConocerOferta
* Saludo
* DecidirTipoInfoSistemas
* EscogerCarrera
* EscogerProyecto
* EscogerTipoInfoRobotica
* DecidirTipoInfoArq

### Un ejemplo de un flujo del intent para escoger una carrera:
<img width="1053" alt="Screen Shot 2022-12-04 at 11 36 45" src="https://user-images.githubusercontent.com/113742153/205506326-69523f3a-b521-44ef-a7a4-9c950343e7ec.png">

En este caso es muy sencillo de entender en la forma del visual builder, porque se notan las ramas que emergen después de que Alex (el bot) le pregunta al cliente: ¿Cuál carrera en específico le interesa? Yo le puedo hablar sobre arquitectura, ingeniería en sistemas digitales y robótica o ingeniería en tecnologías computacionales. 

Dependiendo de lo que responda el cliente, Alex va a llamar ya sea al intent de EscogerTipoInfoRobotica si el cliente escoge robotica, DecidirTipoInfoArq, si el cliente escoge arquitectura o DecidirTipoInfoSistemas si el cliente escoge tecnologías computacionales. Si Alex no entiende o no logra clasificar la respuesta hacia alguna de las carreras que Alex conoce, entonces se llama al intent confirmar conocer oferta, que es el paso anterior, donde el cliente debe confirmar que efectivamente quiere saber sobre la oferta educativa del Tec.

