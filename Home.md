# Welcome to the g5-reto3-2019-02-mati-g5 wiki!

Goal No 3: Software Architecture
## # Descripcion del experimento:

Para el experimento, se realizará la inclusión de un nuevo componente de reportería, el cual inicialmente no se encontraba desplegado. El componente deberá autodescubrirse e informar al api Gateway (Zull Server) de su entrada en funcionamiento, adicionalmente deberá ir a recopilar los datos de configuración desde el servidor de configuración y deberá darse de "alta" mediante un heartbeat y un proceso de registro al servidor Eureka.

Adicionalmente, se realizará un cambio en la configuración del servicio y éste deberá actualizarse en línea, con el fin de garantizar que es flexible a los cambios. El cambio será uno de los parámetros de log level, pero también podría extenderse hasta un cambio de Base de datos por ejemplo.

## Que hipotesis (Punto Crítico) va a validarse: 

Se desea validar que la entrada, eliminación o creación de una nueva instancia de los componentes, no requiere que la aplicación se baje o vuelva a subir. Lo que se espera es que mediante el Api Gateway se enrute todas las peticiones del nuevo servicio y que adicionalmente, éste se anuncie, se ponga en marcha de forma automática y pueda permitir cambios en su configuración. 

## La arquitectura del experimento se describe a continuación: 

![Arquitectura del Experimento de Flexibilidad](https://github.com/arti4109-arquitectura-de-software/g5-reto3-2019-02-mati-g5/blob/master/Reto%203.png?raw=true)

