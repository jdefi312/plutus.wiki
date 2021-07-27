Fecha de publicación: en mayo de 2020

Dirección al enlace original: https://iohk.io/en/research/library/papers/functional-blockchain-contracts/

Última fecha de revisión: 26/07/2021

**Introducción**

Concisa y clara intro sobre qué es una blockchain.
Nombra por orden cronológico a Bitcoin y a Ethereum. Las clasifica de manera implícita en primera y segunda generación de blockchains, para catalogar a Cardano como blockchain de tercera generación. Esto deja entrever que Cardano es mejor que las anteriores, pero eso habrá que demostrarlo. Son tiempos maravillosos para estudiar, comprender, demostrar y poner en práctica lo que todavía solo la comunidad parece ver. 

Sigue el paper proponiendo que la necesidad de evolución viene propiciada por las propias limitaciones de las cadenas de bloques de primera y segunda generación.
* Bitcoin: limitada por no poder usar una validación a medida, quedó reservada solo a una contabilidad básica.
* Ethereum(2014): Gavin Wood crea SOLIDITY para poder paliar la deficiencia de Bitcoin, pero usa un modelo computacional semánticamente complejo típico de la programación basada en objetos: objetos con estado mutable compartido. 

Para muestra un botón. Se incluye un enlace a una pregunta de STACKEXCHANGE con una magistral respuesta, desde mi humilde punto de vista, de Péter Török 
https://softwareengineering.stackexchange.com/questions/151733/if-immutable-objects-are-good-why-do-people-keep-creating-mutable-objects/151735#151735
 
Extracto del enlace anterior:

[...] la causa más probable por la que las personas siguen creando objetos mutables es la inercia de la mente, también conocida como resistencia al cambio. Tenga en cuenta que la mayoría de los desarrolladores de hoy en día se han capacitado mucho antes de que la inmutabilidad (y el paradigma que lo contiene, la programación funcional) se hayan "puesto de moda" en su esfera de influencia, y no mantienen sus conocimientos actualizados sobre las nuevas herramientas y métodos de nuestro comercio. De hecho, muchos de nosotros los humanos positivamente resistimos nuevas ideas y procesos. "He estado programando así durante nn años y no me importan las últimas estúpidas modas".

Siempre según lo que se propone en este paper, otra razón para cambiar el enfoque se basa en la creencia que crear un lenguaje personalizado para resolver los problemas observados en la blockchain de Ethereum no es la mejor solución por no ser un lenguaje con bagaje un por lo tanto expuesto a muchas vulnerabilidades. Muestra el ejemplo de la historia de DAO. Demoledor el ejemplo. Puedes consultar https://www.xataka.com/seguridad/the-dao-y-el-caso-del-robo-de-los-50-millones-de-dolares-en-ethereum-insert-coin-1x01 para una visión más naïve que la ofrecida por el documento del paper. A Charles Hoskinson le he escuchado usar como ejemplo el fallo de software del  Boeing 737 Max para ejemplificar la superioridad del planteamiento de Cardano sobre Ethereum y por lo tanto sobre Polkadot. Como dicen que dijo Mark Twain o más bien parafraseándolo: "Si tu única herramienta es un martillo, todo es un clavo". _El tiempo da y quita razones_.

Como se ha referido en párrafos anteriores, Cardano se propone como una solución de tercera generación basada con dos mejoras sustanciales:
 1. El uso de PoS(Proof of Stake), o prueba de participación, desarrollado en otro paper de 2017( OUROBOROS,Aggelos Kiayias)
 2. El uso de EUTxO(Extended UTxO)

# 2. El Modelo de programación Plutus


