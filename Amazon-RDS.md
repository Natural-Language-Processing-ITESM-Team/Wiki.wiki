Para poder guardar información sobre los servicios de STT (speech to text) y TTS (text to speech), utilizamos el servicio de RDS. En este caso usamos este servicio porque puede almacenar tablas con una estructura relacional, y para hacer consultas condicionadas sobre algún servicio en específico, o sobre alguna métrica en especial combinada con algún servicio, entonces esta opción es más adecuada que una tabla en DynamoDB, por ejemplo.

### Este es el diagrama relacional de la base de datos que creamos en RDS. 

![ERDChatbots drawio](https://user-images.githubusercontent.com/113742153/205507359-fdb65ab3-4644-4407-ae38-63c6c0d0a996.png)

Utilizamos el cliente de SQL en python PyMySql para hacer las inserciones, las consultas y para crear la estructura de la base de datos. 

### La configuración de la base de datos en la consola: 
(Se considera que ya se tiene una cuenta de AWS)
1. Escribir en el buscador de la consola de AWS: rds; escoger Amazon RDS.
2. Seleccionar bases de datos.
<img width="277" alt="Screen Shot 2022-12-04 at 12 00 51" src="https://user-images.githubusercontent.com/113742153/205507453-0eaeaca5-67b2-4c02-8d0a-dc5f26d55032.png">

3. Crear base de datos.
4. Seleccionar tipo de motor MySQL
<img width="759" alt="Screen Shot 2022-12-04 at 12 01 31" src="https://user-images.githubusercontent.com/113742153/205507495-12d579d1-e880-4bc3-9a6b-e257cb424ba4.png">

5. Escoger template de versión gratuita.
<img width="773" alt="Screen Shot 2022-12-04 at 12 02 10" src="https://user-images.githubusercontent.com/113742153/205507525-8485d30c-51a1-4932-85a3-aabbf4a24800.png">

6. Asignar identificador a base de datos.
7. Escribir nombre de usuario y contraseña.

8. Permitir acceso público.
<img width="777" alt="Screen Shot 2022-12-04 at 12 04 16" src="https://user-images.githubusercontent.com/113742153/205507631-e95534c9-5339-4ba2-9c61-7aa57c8d14f0.png">

9. Habilitar autenticación por contraseña.
<img width="766" alt="Screen Shot 2022-12-04 at 12 04 32" src="https://user-images.githubusercontent.com/113742153/205507645-87bb4d30-fff5-4770-acea-d2a4ab807dac.png">

10. Crear base de datos.
