Para guardar los topics sobre los cuales están hablando diferentes clientes con nuestro sistema al mismo tiempo, utilizamos DynamoDB. Simplemente creamos una tabla, y hacemos consultas e inserciones a la tabla programáticamente.

### Configuración en consola para crear una tabla de DynamoDB
(Se considera que ya se tiene una cuenta de AWS)
1. Escribir en el buscador de la consola de AWS: dynamo; escoger DynamoDB.
2. Crear una tabla.
3. Asignar nombre.
4. Como llave de partición, tenemos un id del cliente: clientID que es de tipo string.
5. Crear tabla.

