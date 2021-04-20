Welcome to the SigueLineasFPGA wiki!

# Siguelineas con FPGA

## Introducción
Esta es la Wiki de nuestro proyecto siguelineas controlado mediante una FPGA. Aquí están todos los recursos necesarios para montarlo.  

<p style="text-align: center"> <img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/GIFSIGUELINEAS.gif?raw=true">


## Herramientas utilizadas
* ### [Icestudio](https://github.com/FPGAwars/icestudio)
Para la programación de la [Alhambra II]() utilizamos este software libre, es muy intuitivo ya que funciona por bloques. Además hay multitud de colecciones que facilitan mucho su uso.
* ### [Proteus](https://www.labcenter.com)
Proteus es un software de diseño de circuitos, PCB's y simulación de circuitos.
* ### [Trello](https://www.trello.com)
Trello es un software y página web que se usa para organizar y administrar proyectos.

## Electrónica y montaje      




### **Funcionamiento**


El funcionamiento de este siguelineas es bastante basico. Tenemos 4 sensores optico que son los que nos dan la señal de entrada para activar los motores, y esta es la tabla de la verdad en base a la que trabajamos.

<p style="text-align: center"> <img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/Tabla%20de%20la%20verdad.png?raw=true">

### **Materiales**

Materiales | Cantidad
------------ | -------------
[Icezum Alhambra II](https://alhambrabits.com/buy/) | x1
[Motor de 6v a 1500rpm con reductor 10:1 ](https://es.aliexpress.com/item/32922112793.html) | x2
[Driver de los motores TB6612FNG](https://es.aliexpress.com/item/1005001525289271.html?spm=a2g0o.productlist.0.0.5452310cXcyy9F&algo_pvid=2d4192c7-c8ee-4afb-bdb5-819bb0f8bd08&algo_expid=2d4192c7-c8ee-4afb-bdb5-819bb0f8bd08-1&btsid=2100bb4716183026320176522e83e3&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) | x1
[Batería Li-Po 7,4v 300mAh](https://hobbyking.com/es_es/turnigy-nano-tech-300mah-2s-45-90c-lipo-pack.html?countrycode=ES&gclid=Cj0KCQjwo-aCBhC-ARIsAAkNQit6YcuRo1StAD3ufEV43FD_Sv0yGTwpcxvwnYc1tI2yqc1Vh2glu2kaArKzEALw_wcB&gclsrc=aw.ds) | x1
[Fuente de alimentación regulable DC-DC LM2596](https://es.aliexpress.com/item/4000064597454.html?spm=a2g0o.productlist.0.0.3a337cd1Sf4trw&algo_pvid=8193faed-0f85-4e60-8bdc-c51024a14786&algo_expid=8193faed-0f85-4e60-8bdc-c51024a14786-1&btsid=2100bddd16183030584366774eb763&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) | x1
[Interruptor ON - OFF](https://es.aliexpress.com/item/33012530737.html?spm=a2g0o.productlist.0.0.524f4324izZir6&algo_pvid=5ac6ba28-3fd4-4be5-974a-6033bd87c371&algo_expid=5ac6ba28-3fd4-4be5-974a-6033bd87c371-16&btsid=0b0a0ac216183032573301011eaabc&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) | x1
[Conector USB hembra](https://es.aliexpress.com/item/32265708803.html?spm=a2g0o.productlist.0.0.b8645ecbIbHbwM&algo_pvid=67d503b7-de3c-40d4-9d07-8399bc2f8311&algo_expid=67d503b7-de3c-40d4-9d07-8399bc2f8311-2&btsid=0b0a0ac216183082606417298eaa9b&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) | x1
[Protoboard 400 pines](https://es.aliexpress.com/item/32430469610.html?spm=a2g0o.productlist.0.0.402f14b08J3tPc&algo_pvid=21b364e5-6668-4fd0-865b-a63ee596c3be&algo_expid=21b364e5-6668-4fd0-865b-a63ee596c3be-0&btsid=2100bb4c16183085169765997e95f7&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) | x1
[Sensor óptico CNY70](https://es.aliexpress.com/item/4000621831118.html?spm=a2g0o.productlist.0.0.2a075a7dN8QJ7y&algo_pvid=ae50bb66-f49d-48b5-ab2a-ff6b784eac10&algo_expid=ae50bb66-f49d-48b5-ab2a-ff6b784eac10-0&btsid=2100bdd016183085625588297ef2db&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) | x4
[Diodo 1N4006](https://es.aliexpress.com/item/1005001442602951.html?spm=a2g0o.productlist.0.0.47301232NbhVWi&algo_pvid=5482ae38-425b-41bc-8190-cf401522093d&algo_expid=5482ae38-425b-41bc-8190-cf401522093d-1&btsid=0b0a187b16183109058487364e486c&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) | x3
                                                                            
                                                                            
                                                                            
                                                                            
### Esquema eléctrico
[Esquema eléctrico general](https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/Schematics/proteus/sigue_lineas.pdsprj)

![Esquema eléctrico general](https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/Esquema_electrico_siguelineas.png?raw=true)


[Esquema eléctrico de los sensores ópticos](https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/Schematics/proteus/sigue_lineas.pdsprj)

![Esquema eléctrico de los sensores opticos](https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/esquema_sensores_siguelineas.png?raw=true)

### [Programa de IceStudio](https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/IntentoDeAlgoFinal_V2.ice)
![](https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/programa_icestudio.png?raw=true)
A la hora de hacer el programa hemos utilizado diferentes librerías, como han podido ser la del PWM y la de los biestables. Hemos utilizado el PWM para regular la velocidad del motor, y los biestables para guardar los últimos estados de los sensores y en base a eso hacer que el Siguelineas se mueva de una u otra manera cuando todos los sensores detecten blanco.

**[- Bloques que hemos utilizado](https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/Bloques%20diversos.rar)**