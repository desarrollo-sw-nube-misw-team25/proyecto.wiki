# Arquitectura base de la aplicación

## Entrega 1

### UML de las clases y sus relaciones:

![image](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/assets/69701714/196560e2-8ac2-4ecc-be6b-c4613d7ae7a2)

### Diagrama de componentes con sus respectivas comunicaciones

![image](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/assets/69701714/6cf8e2dc-7760-4080-9499-23a89599761a)

### Diagrama de docker compose y como maneja 5 contenedores.

![image](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/assets/69701714/36359e16-fb88-49e5-b093-b2f36cfd73fb)

## Entrega 2

![image](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/assets/69701714/9392f45d-505a-4364-80ec-6368ccf587fb)


En la nueva arquitectura implementada, se ha desplegado un conjunto de tres servicios principales en un entorno de Compute Engine de Google Cloud:

* Worker: Este componente es crucial para la manipulación de vídeos. Utiliza una API desarrollada en Flask que, al ser invocada a través de su endpoint, accede a un almacenamiento NFS para procesar el vídeo. Una vez procesado, el vídeo se almacena en la ubicación especificada. Este proceso garantiza la eficiencia y automatización del manejo de vídeo.
* Almacenamiento NFS: Hemos configurado un sistema de almacenamiento NFS en una instancia de Compute Engine. Este sistema es accesible tanto por el Worker como por el servidor web, permitiendo una interacción fluida y segura para cargar, procesar y descargar vídeos según sea necesario. La centralización del almacenamiento facilita la gestión y el acceso a los archivos.
* Servidor web: Actúa como el núcleo y el punto de acceso principal de la aplicación. Todas las interacciones con la aplicación se canalizan a través de este servidor, que se apoya en un Broker de Redis y un worker de Celery para gestionar y delegar las tareas de procesamiento de vídeo al Worker. Este diseño no solo centraliza las operaciones críticas sino que también optimiza el flujo de trabajo de procesamiento.

Además, la arquitectura incluye un servicio de Cloud SQL, utilizado para almacenar todos los datos de la aplicación, excepto los vídeos. Esta separación de almacenamiento asegura que la información crítica de la aplicación se maneje de manera eficiente y segura, mientras que los archivos de vídeo se gestionan de manera óptima en un sistema de almacenamiento especializado.

[home](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/wiki)


## Entrega 3

### DOCUMENTACIÓN – ARQUITECTURA DE LA APLICACIÓN - ENTREGA 3

[E3-G25-Arquitectura de la aplicación.pdf](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/files/15218153/E3-G25-Arquitectura.de.la.aplicacion.pdf)

 ### Diagrama

![image](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/assets/69701714/8d406c38-eb66-4699-81fb-0cda2e32d238)

### DOCUMENTACIÓN – ARQUITECTURA DE LA APLICACIÓN - ENTREGA 4

[Arquitectura_aplicacion_entrega_4.docx](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/files/15454034/Arquitectura_aplicacion_entrega_4.docx)

### Diagrama

![image](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/assets/69701714/1faa7e0a-fb3d-40bc-a7d6-440e0eb15e0c)

### DOCUMENTACIÓN – ARQUITECTURA DE LA APLICACIÓN - ENTREGA 5

[Arquitectura_aplicacion_entrega_5.docx](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/files/15454047/Arquitectura_aplicacion_entrega_5.docx)


### Diagrama

![image](https://github.com/desarrollo-sw-nube-misw-team25/proyecto/assets/69701714/bd2fc63a-0e4f-45eb-85b0-f892b38cb6da)

