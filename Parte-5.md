
**Utilizar HIVE/Elastic/Kafka/Mongo para insertar los datos extraídos durante el Sprint 2 y realizar operaciones con los mismos.**
**Indicar los pasos y las decisiones de diseño respecto a cómo organizar los datos.**



#### Paso 1
Creamos regla en el contafuegos para abrir el puerto 10000 de Hive

#### Paso 2

Abrimos la consola en google cloud e introducimos beeline -u jdbc:hive2://localhost:10000
![](https://github.com/antoninocm/pruebas/blob/master/4.png)


#### Paso 3
Creamos la tabla de airbnb


![](https://github.com/antoninocm/pruebas/blob/master/1.png)


#### Paso 4
introducimos LOAD DATA INPATH 'ruta al archivo en google cloud' INTO TABLE airbnb

![](https://github.com/antoninocm/pruebas/blob/master/2.png)

#### Paso 5
Tenemos cargada y podemos interactuar como otra base datos relacional.

![](https://github.com/antoninocm/pruebas/blob/master/3.png) 




