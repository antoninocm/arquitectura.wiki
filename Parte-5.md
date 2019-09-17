
**Utilizar HIVE/Elastic/Kafka/Mongo para insertar los datos extraídos durante el Sprint 2 y realizar operaciones con los mismos.**
**Indicar los pasos y las decisiones de diseño respecto a cómo organizar los datos.**



#### Paso 1
Creamos regla en el contafuegos para abrir el puerto 10000 de Hive
Abrimos la consola en google cloud 
Introducimos beeline -u jdbc:hive2://localhost:10000



![subir fichero](https://github.com/antoninocm/pruebas/blob/master/42subirficheroshecho.png)

#### Paso 2
Definimos la tarea, con la instrcción wordcount ,marcando la ruta al archivo subido y salida output

![](https://github.com/antoninocm/pruebas/blob/master/44paremetros%20tarea.png)

#### Paso 3
Enviamos la tarea y hecho

![](https://github.com/antoninocm/pruebas/blob/master/detalle%20tarea%20hecha.png)

![](https://github.com/antoninocm/pruebas/blob/master/tarea%20hecha.png)

