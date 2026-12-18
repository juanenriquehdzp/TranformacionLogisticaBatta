## Transformación logística

### Intercambio de funciones entre CEDIS LEÓN y CEDIS GÓMEZ

Cambios autorizados por alta dirección:
- Recibir calzado y Ropa de importación en CEDIS GÓMEZ.
- Trasladar la operación de sub almacenes a CEDIS LEÓN.
- Renta de una tercera nave en Torreón, en un principio sirve para desalojar existencias de CEDIS GOM, a futuro se pretende operar la ensabladora de motos.

### Reglas que se tienen que cumplir:
- Evitar a toda costa el envío de existencias actuales de CEDIS GOM a CEDIS LEÓN. de ser necesario no debe de representar un número alto de existencias a mover.
- Oficialmente los cambios se aplican a partir del 01 de enero del 2027, se estima la primera recepción de retiros de las tiendas en la tercera semana de enero.
- CEDIS GOMÉZ deja de recibir el 100% de la logística inversa, incluyendo devoluciones de todos los rubros a partir del 01 de enero del 2027.
- Preferentemente no hacer cambios en el flujo logístico de las sucursales, de ser así deben de ser mínimos.
- Si los sub almacenes de CEDIS GOMÉZ no se vacían al 01 de junio del 2027, plantear estrategias de salida con salderos, donaciones u otros medios con una menor recuperación financiera.


### Aspectos a analizar:
Requerimientos de sistemas:
- ¿Es necesario abrir nuevos almacenes, Por ejemplo CEDIS_OUTLET_LEO, para realizar la transición?
- ¿Es posible evitar la creación de estos nuevos almacenes con una estrategia de salida?
- Evaluar las dos posibilidades y decidir cual sería la mejor estrategia.
- Se anunciaron(no tengo el plan) la apertura de 5 ofertazos nuevos para sacar mercancía de CEDIS_OUTLET, DEV. TRR y DEV. TRC. El problema aquí es que los ofertazos traen aproximadamente 20 mil unidades de existencia, por lo que solo saldrian 100 mil unidades en teoría y hay que cumplir con las reglas de regletas y estilos duplicados en las sucursales, por lo que la cantidad a enviar puede ser menor.

### Notas
- Yo me inclinaría por no abrir más almacenes, ya que eso implicaría modificar los flujos de trabajo con el departamento de compras quienes solicitan los retiros y el flujo logístico de tiendas quienes operan las transferencias.
- Evaluar el cambio en sistema para que los sub almacenes lógicos y físicos se integren a la arquitectura de almacenaje de CEDIS LEÓN.
Creo que este cambio lo pudieramos hacer con la "trampa" de los adicionales, por ejemplo CEDIS_OUTLET realiza TRAENVS a ADIC_CALZ01(Tenemos almacenes virtuales para segregar mercancía que aun no sabemos a donde terminará) estas traenvs se envían a CEDIS TORREON causando un efecto cross dock sin necesidad de desarmar los bultos. Una vez se decida a donde enviar la mercancía, para el caso del envío a ofertazo, se cancela el folio en bodega y se desarma la tarima/caja, el peor de los casos es llegar al primero de junio y sacarla por otro medio, pero ahí se aprovecha el folio en bodega para transferir/ajustar el contenido de la tarima/caja.
- No es posible transferir GÓMEZ-LEÓN duplicaríamos existencia y no vamos a caber.
- CEDIS LEON2 tiene que adoptar toda la operación de CEDIS GOM2.