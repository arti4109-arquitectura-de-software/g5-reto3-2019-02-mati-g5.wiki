# Welcome to the g5-reto3-2019-02-mati-g5 wiki!

# Descripcion del experimento de Flexibilidad:

Para el experimento, se realizará la inclusión de un nuevo componente de reportería, el cual inicialmente no se encontraba desplegado. El componente deberá autodescubrirse e informar al api Gateway (Zull Server) de su entrada en funcionamiento, adicionalmente deberá ir a recopilar los datos de configuración desde el servidor de configuración y deberá darse de "alta" mediante un heartbeat y un proceso de registro al servidor Eureka.

Adicionalmente, se realizará un cambio en la configuración del servicio y éste deberá actualizarse en línea, con el fin de garantizar que es flexible a los cambios. El cambio será uno de los parámetros de log level, pero también podría extenderse hasta un cambio de Base de datos por ejemplo.

## Que hipotesis (Punto Crítico) va a validarse en flexibilidad: 

Se desea validar que la entrada, eliminación o creación de una nueva instancia de los componentes, no requiere que la aplicación se baje o vuelva a subir. Lo que se espera es que mediante el Api Gateway se enrute todas las peticiones del nuevo servicio y que adicionalmente, éste se anuncie, se ponga en marcha de forma automática y pueda permitir cambios en su configuración. 

## La arquitectura del experimento se describe a continuación: 

![Arquitectura del Experimento de Flexibilidad](https://github.com/arti4109-arquitectura-de-software/g5-reto3-2019-02-mati-g5/blob/master/Reto%203.png?raw=true)

El vídeo del experimento se enlaza a continuación:

[Experimento Flexibilidad Reto 3](https://youtu.be/0yPurHahov4)

# Descripcion del experimento de Interoperabilidad:

Para el experimento, se recibirán diferentes formatos de HL7 que se encuentran actualmente en el mercado, con el fin de recibir la información de todas las EPS e IPS pertenecientes a la Holding. Para ello, se simularán diferentes formatos de HL7 y se canonizará la información, de modo qué, pueda convertirse a un formato estándar dentro de la Holding, para ello, se dispondrá de formatos como Json y XML. 

## Que hipotesis (Punto Crítico) va a validarse en interoperabilidad: 

Se desea validar que ante la entrada de diferentes formatos de HL7, podemos realizar la interpretación hacia un formato conocido para la holding (json o xml) con el fin de lograr la unificación de la historia clínica cardíaca para los pacientes de la holding. 

[Experimento Interoperabilidad Reto 3](https://youtu.be/zU3Mnvm95sc)

El diagrama de contexto que explica cómo se concibió el reto es:

![Diagrama de Contexto](https://github.com/arti4109-arquitectura-de-software/g5-reto3-2019-02-mati-g5/blob/master/Diagrama%20de%20Contexto%20(2).png)

El diagrama de componentes que explica cómo se concibió el reto es:
![Diagrama de Componentes](https://github.com/arti4109-arquitectura-de-software/g5-reto3-2019-02-mati-g5/blob/master/Vista%20Funcional%20-%20Componentes%20-%20Diagrama_componente_integrador.jpeg)