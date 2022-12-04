# Dialogflow
### Es necesario tener una cuenta en google cloud
* Para usar los servicios que proporciona Google Cloud, debes crear un proyecto utilizando la consola de google cloud.
* Debes habilitar la API de Dialogflow en tu proyecto.
* Debes configurar la autenticación con una cuenta de servicio en donde habilites el uso de la API de Dialogflow.
* Para congfigurar el chatbot debes entrar a la página [Dialogflow](dialogflow.cloud.google.com), crear un agente así como sus intenciones y entidades dependiendo del problema que se quiera resolver.

![df1](https://user-images.githubusercontent.com/96556497/205473342-b4c18302-5400-4065-8276-7b0d0461b59e.PNG)

* Dentro de cada intención puedes definir contextos para darle seguimiento a un mismo flujo de conversación así como darle las frase que el usuario va a ingresar para darle seguimiento a esa misma intención, estas frases sirven como entrenamiento para el mismo chatbot.

![df2](https://user-images.githubusercontent.com/96556497/205473394-59f08ae4-da7b-4037-bd63-4627d45fc866.PNG)

* Finalmente para hacerle peticiones a la API por medio de python se debe instalar la librería **pip install google-cloud-dialogflow**.
* Se debe crear un entorno con las claves de la cuenta de servicio previamente creada utilzando el JSON que se proporciona.


[Fuentes](https://cloud.google.com/dialogflow/cx/docs/quick/api?hl=es)

# Speech to text
### Es necesario tener una cuenta en google cloud
* Para usar los servicios que proporciona Google Cloud, debes crear un proyecto utilizando la consola de google cloud.
* Debes habilitar la API de Speech to text en tu proyecto.
* Debes configurar la autenticación con una cuenta de servicio en donde habilites el uso de la API de Speech to text.
* Debes instalar la librería **pip3 install --user --upgrade google-cloud-speech**
* Se debe crear un entorno con las claves de la cuenta de servicio previamente creada utilzando el JSON que se proporciona.
* Puedes elegir entre diferentes idiomas.

[Fuentes](https://codelabs.developers.google.com/codelabs/cloud-speech-text-python3#6)

# Text to speech
### Es necesario tener una cuenta en google cloud
* Para usar los servicios que proporciona Google Cloud, debes crear un proyecto utilizando la consola de google cloud.
* Debes habilitar la API de Text to speech en tu proyecto.
* Debes configurar la autenticación con una cuenta de servicio en donde habilites el uso de la API de Text to speech.
* Debes instalar la librería **google-cloud-texttospeech 2.12.3**
* Se debe crear un entorno con las claves de la cuenta de servicio previamente creada utilzando el JSON que se proporciona.
* Puedes elegir entre diferentes idiomas y voces.

[Fuentes](https://cloud.google.com/text-to-speech/docs/libraries)