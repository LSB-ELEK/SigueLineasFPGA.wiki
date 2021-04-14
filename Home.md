Welcome to the SigueLineasFPGA wiki!


# Siguelineas con FPGA

## Introducción

Este proyecto tiene como objetivo hacer un robot siguelineas controlado mediante una placa FPGA. La placa que hemos usado es una [Icezum Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA)

## Herramientas utilizadas

Para el desarrollo del programa hemos utilizado [Icestudio](https://icestudio.io/#lk-download), que es un programa de software libre que tienen bastantes colecciones (librerías) y el cual es bastante intuitivo ya que en el se desarrolla mediante bloques. Para los esquemas eléctricos hemos usado Proteus 

## Electrónica

### Materiales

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

## 1- Conceptos de la Electrónica Digital
>### 1.1.- Introduccion
>>La electrónica digital, o también conocida como electrónica discreta es un campo de la electrónica el cual trabaja mediante estados, también conocidos como bits. Aunque generalmente se dice que en digital tan solo se trabaja mediante los valores 0 y 1, podemos obtener más valores los cuales son generados mediante agrupaciones de bits.
>### 1.2.- Señal digital y analógica
>> Una magnitud analógica es aquella que toma valores continuos. Una magnitud digital es aquella que toma un conjunto de valores discretos. Es decir los valores que podemos encontrar en nuestra vida cotidiana(temperatura, sonido...) son valores analógicos pero esos valores pueden ser convertidos en digitales para una transmisión con menos pérdida.
Las señales digitales tienen un rango de dos valores, cero o uno, a cada dígito digital se le conoce como bit, y combinando diferentes bits podemos conseguir todos los valores que queramos


