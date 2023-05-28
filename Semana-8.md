
## Diagrama de despliegue 
Se tiene el despliegue de la capa web, en este caso el conversorapi, en cloud run service, una plataforma totalmente administrada, en la que no se tiene que aprovisionar infraestructura por adelantado, para esto se usó un contenedor para su implementación.
La capa web almacena los datos en cloud sql, esta usa una base de datos relacion de PostgreSQL.
Adicional, de acuerdo al diagrama, se tiene que el cloud run de la capa web, esta enviando mensajes a cloud pub/sub, indicandole información de un nuevo archivo, asimismo, cloud run (conversorapi) almacena el nuevo archivo en cloud storage. 

De igual modo, se tiene un cloud run en el que esta alojado la capa worker, que esta leyendo constantemente el cloud pub/sub, extrayendo los mensaje para procesar. Este worker lee el mensaje, realiza el proceso de conversión de arhivos al formato deseado, y carga el archivo convertido en cloud storage y finalmente actualiza en la base de datos el estado del archivo de 0 a 1, 1 indicando que este fue convertido en el formato solicitado. 

En compute engine se alojo el jmter para la realización de las pruebas de carga.

![Diagrama final](https://github.com/JuliethQP/SoftwareNube/assets/60898371/600c9739-bdb4-4a96-a722-d2b8925bcb0b)

## Consideraciones y limitaciones 

* Hay que tener en cuenta que, para el desarrollo de esta etapa del proyecto, los recursos de Google cloud llegaron a su máximo, por lo cual fue necesario en otra cuenta diferente a la utilizada en las semanas anteriores, crear un nuevo proyecto, crear una nueva base de datos, y crear un cloud run en que se alojó la capa web.
* Una equivocación en el uso de la plataforma puede salir costoso, por ende es importante tener configuraciones que permitan estar alerta a los costos generados, en que y quién esta y el costo de lo que se hace.
* Los provedores Saas, incluyen el autoservicio, información integrada de facturación, monitoreo y uso que brinda a los clientes una vista unificada de lo que están pagando y recibiendo.
* Es importante tener en cuenta que, al realizar pruebas de carga, u operaciones masivas puede tener un alto consumo de los recursos que fueron otorgados por Google cloud. A continuación, se muestra una imagen de los sobre cargos adicionales a los créditos en la cuenta suspendida

![image](https://github.com/JuliethQP/SoftwareNube/assets/60898371/cca7c39d-bd10-4c88-b2b5-779509d1890b)

## Ventajas de usar servicios en la nube 
* Migrar a la nube ahorra costos de gastos de capital en las instalacione
* Se incluyen actualizaciones y mantenimiento continuo.
* La configuración puede ocurrir mientras se deja la base del código subyacente sin cambios

## Vídeo
url: 

## Postman 
Consideraciones: Se realizó solo una parte del diagrama

* Creacion de base de datos usando cloud sql
* Despliegue en cloud run de la capa web (conversorapi)

url: https://uniandes-my.sharepoint.com/:u:/g/personal/j_quinchia_uniandes_edu_co/EU8u6kUJY5lFuMW_5NuA6gUBDimWWEmn7kATTmOf4KDbQQ?e=M2HPHj
