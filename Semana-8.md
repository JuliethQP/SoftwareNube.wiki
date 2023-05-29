
## Diagrama de despliegue 
Se tiene el despliegue de la capa web, en este caso el conversorapi, en Cloud Run Service, una plataforma totalmente administrada, en la que no se tiene que aprovisionar infraestructura por adelantado, para lograr esto se usó un contenedor para su implementación.

La capa web almacena los datos en Cloud SQL que usa una base de datos relacional de PostgreSQL.

Adicionalmente, de acuerdo con el diagrama, se tiene que el Cloud Run de la capa web, está enviando mensajes a Cloud Pub/Sub, indicándole información de un nuevo archivo, asimismo, Cloud Run (conversorapi) almacena el nuevo archivo en Cloud Storage. 

Por otra parte, se tiene la capa worker la cual se encuentra alojada en otro Cloud Run que recibe las peticiones que envía el Cloud Pub/Sub con la información de los mensajes a procesar. Este worker lee el mensaje, realiza el proceso de conversión de archivos al formato deseado, y carga el archivo convertido en Cloud Storage y finalmente actualiza en la base de datos el estado del archivo de 0 a 1, donde 1 indica que este archivo fue comprimido en el formato solicitado. 

En Compute Engine se instancia una VM con la herramienta JMeter instalada para la realización de las pruebas de carga.
![Diagrama final](https://github.com/JuliethQP/SoftwareNube/assets/60898371/86109537-ea4a-4446-98c6-a7cdc762ce70)



## Consideraciones y limitaciones 

* Hay que tener en cuenta que, para el desarrollo de esta etapa del proyecto, los recursos de Google Cloud llegaron a su máximo, por lo cual fue necesario en otra cuenta diferente a la utilizada en las semanas anteriores, crear un nuevo proyecto, crear una nueva base de datos, y crear un Cloud Run en el que se alojó la capa web.
* Una equivocación en el uso de la plataforma puede salir costoso, por ende es importante tener configuraciones que permitan estar alerta a los costos generados, en qué, quién está y cuál es el costo de lo que se hace.
* Los provedores Saas, incluyen el autoservicio, información integrada de facturación, monitoreo y uso que brinda a los clientes una vista unificada de lo que están pagando y recibiendo.
* Es importante tener en cuenta que, al realizar pruebas de carga, u operaciones masivas puede tener un alto consumo de los recursos que fueron otorgados por Google Cloud. A continuación, se muestra una imagen de los sobre cargos adicionales a los créditos en la cuenta suspendida

![image](https://github.com/JuliethQP/SoftwareNube/assets/60898371/cca7c39d-bd10-4c88-b2b5-779509d1890b)

## Ventajas de usar servicios en la nube 
* Migrar a la nube ahorra costos de gastos de capital en las instalaciones.
* Se incluyen actualizaciones y mantenimiento continuo.
* La configuración puede ocurrir mientras se deja la base del código subyacente sin cambios

## Vídeo
url: https://uniandes-my.sharepoint.com/:v:/g/personal/m_guapacha_uniandes_edu_co/Ef3v_09M5atIirRYFZYOnWYBGTpjeQLk1fyOLD9s0jKnFQ?e=pvM1YI

## Postman 
Consideraciones: Se realizó solo una parte del diagrama

* Creacion de base de datos usando cloud sql
* Despliegue en Cloud Run de la capa web (conversorapi)

url: https://uniandes-my.sharepoint.com/:u:/g/personal/j_quinchia_uniandes_edu_co/EU8u6kUJY5lFuMW_5NuA6gUBDimWWEmn7kATTmOf4KDbQQ?e=M2HPHj
