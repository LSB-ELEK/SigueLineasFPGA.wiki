# Índice
>## [1- Conceptos de la Electrónica Digital](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#1--conceptos-de-la-electr%C3%B3nica-digital)  
>>### [1.1.- Introduccion](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#11--introduccion)  
>>### [1.2.- Señal digital y analógica](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#12--se%C3%B1al-digital-y-anal%C3%B3gica)  
>>### [1.3.- Dígitos Binario](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#13--d%C3%ADgitos-binario)  
>>### [1.4- Algebra booleana](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#14--algebra-booleana)  
>>### [1.5.- Niveles lógicos](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#15--niveles-l%C3%B3gicos)  
>>### [1.6.- Ondas digitales](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#16--ondas-digitales)  
>>### [1.7.-Transferencia de datos y almacenamiento de datos](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#17-transferencia-de-datos-y-almacenamiento-de-datos)  
>>### [1.8.- Puertas lógicas, simplificación y la tabla de la verdad.](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#18--puertas-l%C3%B3gicas-simplificaci%C3%B3n-y-la-tabla-de-la-verdad)  
>>> [1.8.1.- AND](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#181--and)  
>>> [1.8.2.- OR](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#182--or)  
>>> [1.8.3.- NOT](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#183--not)  
>>> [1.8.4.- XOR](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#184--xor)  
>>> [1.8.5.- NAND](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#185--nand)  
>>> [1.8.6.- NOR](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#186--nor)  
>>> [1.8.7.- XNOR](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#187--xnor)  
>>### [1.9.- Sistemas combinacionales y secuenciales](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#19--sistemas-combinacionales-y-secuenciales)  
>>### [1.10.- Circuitos integrados](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#110--circuitos-integrados)  
>>> [1.10.1.- TTL (“Lógica transistor a transistor”))](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#1101--ttl-l%C3%B3gica-transistor-a-transistor)  
>>> [1.10.2.- CMOS (“Semiconductor complementario de óxido metálico”))](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#1102--cmos-semiconductor-complementario-de-%C3%B3xido-met%C3%A1lico)  
>>### [1.11.- Biestables](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#111--biestables)  
>>> [1.11.1.- Biestables Síncronos](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#1111--biestables-s%C3%ADncronos)  
>>>> [1.11.1.1.- Biestable D Síncrono](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#11111--biestable-d-s%C3%ADncrono)  
>>>> [1.11.1.2.- Biestable T Síncrono](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#11112--biestable-t-s%C3%ADncrono)  
>>> [1.11.2.- Biestables Asíncronos](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#1112--biestables-as%C3%ADncronos)  
>>>> [1.11.2.1.- Biestable RS](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#11121--biestable-rs)  
>>>> [1.11.2.2.- Biestable JK](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#11122--biestable-jk)  
>>### [1.12.- Elementos electronica digital](https://github.com/LSB-ELEK/SigueLineasFPGA/wiki/Memoria#112--elementos-electronica-digital)  

# 1- Conceptos de la Electrónica Digital
>## 1.1.- Introduccion
>>La electrónica digital, o también conocida como electrónica discreta es un campo de la electrónica el cual trabaja mediante estados, también conocidos como bits. Aunque generalmente se dice que en digital tan solo se trabaja mediante los valores 0 y 1, podemos obtener más valores los cuales son generados mediante agrupaciones de bits.
>## 1.2.- Señal digital y analógica
>> Una magnitud analógica es aquella que toma valores continuos. Una magnitud digital es aquella que toma un conjunto de valores discretos. Es decir los valores que podemos encontrar en nuestra vida cotidiana(temperatura, sonido...) son valores analógicos pero esos valores pueden ser convertidos en digitales para una transmisión con menos pérdida.
Las señales digitales tienen un rango de dos valores, cero o uno, a cada dígito digital se le conoce como bit, y combinando diferentes bits podemos conseguir todos los valores que queramos
>## 1.3.- Dígitos Binario
>> En binario, como hemos mencionado anteriormente se trabaja con 1 y 0, a cada dígito se le llama bit. En los circuitos digitales, normalmente al valor 1 se le considera como el nivel de tensión más elevado, y al valor 0 al nivel de tensión más bajo. 
>## 1.4- Algebra booleana
>>El álgebra de Boole está formada por un conjunto de variables Booleanas, 0 y 1 abierto o cerrado, encendido o apagado, etc. Sirve para hacer cálculos en binario.  
>>Tiene diferentes definiciones como:  
>>>- Un literal (L) es una variable o su negada. Existen dos tipos: literales con signo positivo cuando representan el valor ‘1’
>>>- Una cláusula (C) está formada por un conjunto de literales enlazados mediante conectivas lógicas.
>>>- Una fórmula lógica (ϕ) está formada por conjuntos de cláusulas enlazadas mediante conectivas lógicas.
>> El álgebra de Boole está definido por 3 operaciones básicas: 
>>>- Complemento, es el negado de la función: y = a negada
>>>- Suma (OR), se representa con: y = a + b
>>>- Producto (AND), se representa con: y = a · b
>## 1.5.- Niveles lógicos
>> Hay 2 sistemas para representar los niveles lógicos en la electrónica digital, a estos se le denomina lógica negativa y lógica positiva, aunque la que usaremos normalmente será la positiva. La diferencia entre estos dos sistemas está en que casos se considera HIGH o LOW. En la lógica negativa se considera LOW cuando tenemos un 1 en la salida, al contrario que en la positiva.  
Los niveles lógicos son los niveles de tensión que se utilizan para representar el 1 lógico (HIGH) y el 0 lógico. Como se puede observar en la foto, cada tecnología tiene diferentes rangos de tensión. 
>## 1.6.- Ondas digitales
>>Las ondas digitales están formadas por impulsos, y representan los diferentes estados de la señal durante el tiempo. En la primera subida de la onda, podemos observar el impulso positivo que se genera cuando la tensión pasa de su estado “LOW” hasta el estado “HIGH”, a ese cambio de estado le llamamos impulso, y puede ser tanto como positivo como negativo.  
Un impulso tiene dos flancos, para un impulso positivo el estado anterior tendrá que estar en “LOW” y el estado siguiente estará en “HIGH”. Para un impulso negativo el estado anterior será “HIGH” y el estado posterior será “LOW”.  
>>
>><img style="text-align: center" src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/01.Grafico_flancos_ondas_digitales.png?raw=true"> 
>>
<!--FOTO FLANCOS ONDAS DIGITALES-->
>>
>>La mayoría de las ondas que se pueden encontrar en los sistemas digitales están formadas por series de impulsos. Esas series de impulsos pueden ser tanto como periódicas como no periódicas. Al tiempo que tarda la onda en repetirse se le llama periodo y se suele representar mediante la letra “T”, y la de veces que se repite la onda en 1 segundo se le llama frecuencia y se representa mediante la letra “f”.
>## 1.7.-Transferencia de datos y almacenamiento de datos
>>Los datos, son grupos de bits que transmiten información. Entre algunas de las ventajas más importantes de la electrónica digital frente a la analógica está la transferencia y almacenamiento de datos, la información que transportamos mediante la electrónica digital es más ligera y menos tolerante a ser distorsionada.  
>>El almacenamiento es una función muy importante y útil en los circuitos digitales, y su propósito es el de guardar los datos. Hay memorias de almacenamiento temporal (Memorias RAM) y de almacenamiento permanente (CD).
>## 1.8.- Puertas lógicas, simplificación y la tabla de la verdad.
>>Las puertas lógicas son elementos que se utilizan en los circuitos digitales, los cuales están basados en la álgebra booleana. Las puertas lógicas necesitan una, dos o más señales en la  entrada para poder funcionar y según la señal que reciban y la puerta lógica que se esté usando la salida variará. Las puertas lógicas más básicas son las puertas AND, NOT y OR, aunque en realidad hay más. Combinando estas puertas lógicas se pueden formar circuitos digitales más complejos con los cuales podemos hacer diferentes funciones lógicas, como pueden ser las comparaciones, modificaciones, la codificación, la decodificación y el almacenamiento.  
>>Las tablas de la verdad son una herramienta que utilizamos para saber la señal que conseguiremos en la salida dependiendo de la señal que metamos en la entrada.  
>>#### Tipos de puertas lógicas  
>>### 1.8.1.- AND
>>> Como se puede observar la puerta “AND” aplica una multiplicación a las entradas que le metamos, por lo que solo tendremos un HIGH en la salida cuando las 2 entradas sean HIGH.   
>>> <p style="text-align:center;"><img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/02.and_gate.png?raw=true">
>>### 1.8.2.- OR
>>> La puerta “OR”  tan solo necesita que una de las entradas sea HIGH para obtener un HIGH en la salida. Este tipo de puerta, aplica una suma booleana. 
>>> <p style="text-align:center;"><img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/03.or_gate.png?raw=true"> 
>>### 1.8.3.- NOT
>>> La puerta NOT es un inversor lógico, por lo que un HIGH en la entrada se convertirá en LOW en la salida.  
>>> <p style="text-align:center;"><img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/04.not_gate.png?raw=true"> 
>>### 1.8.4.- XOR
>>> Con la puerta XOR (“Exclusive-OR”) tan solo tendremos un 1 como salida cuando una única entrada sea 1, por lo que cuando las dos entradas sean 0 tendremos 0 como salida y cuando las dos entradas sean 1 la salida también será 0.  
>>> <p style="text-align:center;"><img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/05.xor_gate.png?raw=true">
>>### 1.8.5.- NAND
>>> La puerta NAND funciona como una puerta AND seguida de una puerta NOT.  
>>> <p style="text-align:center;"><img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/06.nand_gate.png?raw=true">
>>### 1.8.6.- NOR
>>> Puerta OR con un inversor, por lo que tan solo será HIGH la salida cuando las dos entradas sean 0.  
>>> <p style="text-align:center;"><img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/07.nor_gate.png?raw=true">
>>### 1.8.7.- XNOR
>>>La puerta XNOR es una puerta XOR seguida de un inversor. Por lo que la salida tan solo será HIGH cuando cuando las dos salidas sean HIGH o cuando las dos salidas sean LOW.  
>>> <p style="text-align:center;"><img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/08.Xnor_gate.png?raw=true">
>## 1.9.- Sistemas combinacionales y secuenciales
>> Los sistemas combinacionales están formados por un conjunto de compuertas interconectadas cuya salida, en un momento dado, está únicamente en función de cómo esté la entrada en ese mismo momento. Uno de los ejemplos típicos del circuito combinacional es el decodificador que se utiliza para transformar los datos del código binario en los datos del código decimal.  
>> Los sistemas secuenciales en cambio no sólo están únicamente en función de la entrada en el momento, sino que también de las entradas y las salidas anteriores o de las memorias que pueda tener guardadas.   
>> <p style="text-align:center;"><img src=https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/09.%20Sistemas%20Combi%20o%20secuen.png>
>>
>## 1.10.- Circuitos integrados
>> Un circuito integrado es un circuito electrónico montado sobre una pequeña placa de silicio. Todos los componentes que forman parte del circuito son un único chip. Gracias a su tamaño, su bajo coste y el bajo consumo de potencia que utilizan los circuitos integrados se han incorporado a los sistemas digitales con el paso del tiempo.  
>> <p style="text-align:center;"><img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/10.TTL_CMOS_Gaph.png">
>>
>>### 1.10.1.- TTL (“Lógica transistor a transistor”)
>>> La tecnología TTL usa resistencias, diodos y transistores bipolares para obtener funciones lógicas. Como se puede observar en la tabla, la tecnología TTL considera un 0 lógico (LOW) al rango de tensión que se sitúa entre 0V y 0.8V, como un 1 lógico (HIGH) al rango de tensión que está entre 2V y 5V. Hay un rango de tensión 0.8V a 2V el cual no se considera ni como HIGH ni cómo LOW. Por lo que a la hora de trabajar con esta tecnología debemos evitar ese rango de tensión.  
>>> <p style="text-align:center"><img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/11.Niveles_ttl.png">

>>### 1.10.2.- CMOS (“Semiconductor complementario de óxido metálico”)
>>> La tecnología CMOS utiliza transistores de efecto de campo (mosfet), los cuales son de tipo PMOS y NMOS. Esta tecnología reconoce como LOW los valores de tensión entre 0V y 1.5V, y reconoce como HIGH.  
>## 1.11.- Biestables
>>El Biestable es un circuito de almacenamiento temporal. Como dice su nombre tiene 2 estados estables, que son el 0 y 1 lógico. Los biestables pueden ser síncronos y asíncronos.  
>>### 1.11.1.- Biestables Síncronos
>>> Los biestables síncronos son aquellos circuitos que funcionan con un reloj, y la señal de salida será dependiente del reloj. El dato a almacenar en el biestable no se puede realizar en cualquier momento, por lo que para almacenar el dato el reloj deberá estar en el nivel lógico adecuado, al contrario que en los asíncronos que el dato se puede guardar en cualquier momento. Los biestables síncronos pueden activarse por nivel (latch), o por flanco(flip-flop).  
>>>Tipos de biestables Síncronos:  
>>>#### 1.11.1.1.- Biestable D Síncrono
>>>> El biestable D síncrono es un tipo de báscula que se utiliza para almacenar datos. En el caso del biestable de la imagen, se puede observar como en el pin del reloj tiene un pico con un circulo detras, eso significa que el dato cambiará cuando el reloj tenga un flanco negativo, si no tuviera el círculo cambiaria mediante flancos positivos.   
>>>> <p style= "text-align:center"><img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/12.D_flipflop_flanco_positivo.png">          
>>>>
>>>> Como se puede observar en este gráfico, es un biestable D que se activa por un flanco negativo, ya que el estado de la salida cambia cuando el reloj cambia del estado 1 al estado 0.  
>>>> <p style= "text-align: center"><img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/14.grafico_d_flipflop.png">  
>>>
>>>#### 1.11.1.2.- Biestable T Síncrono
>>>> El biestable T o también conocido como el biestable Toggle es un tipo de báscula que se suele utilizar como divisor de frecuencia. El biestable T cambia de estado cada vez que el reloj está en el nivel adecuado y la entrada T = 1, si T = 0 la memoria mantiene la información anterior.  
>>
>> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/15.t_fliflop_pinout.png" alt="Image" style="width:200;height:200px;"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/17.t_flipflop_truth_table.png" alt="Image" style="width:200;height:200px;">
>>
>>### 1.11.2.- Biestables Asíncronos
>>> En los biestables asíncronos los cambios se producen en el momento que las entradas RS y JK cambien. Al contrario que en los biestables síncronos, el bit que queremos almacenar se puede guardar en el momento que queramos, y para eso debemos cambiar la señal de entrada.  
>>>#### 1.11.2.1.- Biestable RS
>>>> Como representa la tabla de la verdad para que la salida sea 1 set tiene que estar en 1 y reset en 0. En este biestable nunca puede pasar que Set y Reset tengan como estado 1. 
>>>>- R = Reset  
>>>>- S = Set
>>>>- Q = Out   
<img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/18.rs_flipflop_pinout.png" style="width:150px; height:150px"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/19.rs_flipflop_truth_table.png" style="width:250px; height:250">
>>>#### 1.11.2.2.- Biestable JK
>>>> El biestable JK funciona como un biestable RS pero con la diferencia de que en el caso en el que J = 1 y K = 1 la salida será = 0  
>>>>- J = Set  
>>>>- K = Reset  
>>>>- Q = Out  
<img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/20.jk_flipflop_pinout.png" style="width:150px; height:150px"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/21.jk_flipflop_truth_table.png" style="width:150; height:190px">
>## 1.12.- Elementos electronica digital
>>- Multiplexor: Es un dispositivo que permite seleccionar entre varias señales haciendo así que de un solo cable de salida puedas sacar diferentes señales.  
>><p style= "text-align: center"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/22.multiplexor.png">
>>  
>>- Demultiplexor: Hace la función inversa al multiplexor, es decir, pasa de una entrada a 8 salidas dependiendo del selector.  
>> <p style= "text-align: center"> <img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/23.demiultiplexor.png?raw=true">  
>>
>>- Codificador: Un codificador es un circuito combinacional con un conjunto de entradas (2N) y un número de salidas N cuyo propósito es mostrar en la salida el código binario correspondiente a la entrada activada.  
>><p style= "text-align: center"> <img src="https://github.com/LSB-ELEK/SigueLineasFPGA/blob/main/img/24.codificador.png?raw=true">
>>
>>- Decodificador: Un decodificador es un circuito lógico que, mediante varias entradas y salidas, transforma una entrada codificada en un código, en una salida codificada en otro código distinto.Generalmente, el código de entrada tiene una cantidad menor de bits que el código de salida.  
>><p style= "text-align: center"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/25.decodificador.png">
***
# 2- FPGA
> Una FPGA es una matriz de puertas lógicas programable, lo que significa que es un elemento electrónico el cual se puede programar mediante un lenguaje de método descriptivo. Los tres elementos básicos que forman una FPGA son el bloque lógico, la interconexiones programables y los bloques de entrada y salida.  
>- Bloque Lógico:
>    + Son grupos de puertas lógicas que forman parte de los circuitos lógicos y permiten realizar operaciones lógicas.
>- Interconexiones programables:
>    + Las interconexiones programables proporcionan conexión entre los bloques lógicos y las entradas y salidas del FPGA.  
>><p style= "text-align: center"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/27.alhambra_II.png"> 
> 
>## 2.1. -  [Icezum Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA)
>
><p style= "text-align: center"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/26.fpga.png">
>
>> Características técnicas de Alhambra II FPGA board:
>>>- FPGA development board (iCE40HX4K-TQ144 from lattice)
>>>- Hardware abierto
>>>- Compatible con el icestorm toolchain que es open source y con Icestudio
>>>- Mismos pines que un Arduino Uno
>>>- Reutilizable con la mayoría de los shields disponibles
>>>- Control de robots/printbots desde una FPGA
>>>- Oscilador 12 MHZ MEMS
>>>- Interruptor ON/OFF
>>>- Alimentación USB. Dos conectores. Hasta 4.8A
>>>- Boot pins en frío accesibles desde el GPIO
>>>- Pines analógicos (a través del conversor i2c embeded A/D)
>>>- 20 pines Input/output 3.3v (tolera 5v)
>>>- Dispositivo FTDI 2232H USB que permite la programación FPGA y la interfaz UART a un PC
>>>- Botón Reset
>>>- 8 LEDs para propósitos generales (LEDs de usuarios)
>>>- 2 botones para propósitos generales
>>>- Memoria flash de 4MB  
>><p style= "text-align: center"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/28.alhambra_II_pinout.png">
>>
>### 2.2. - [Icestudio](https://github.com/FPGAwars/icestudio)  
>> Icestudio es un IDE gráfico creado por Jesús Arroyo para FPGA abierto. Incluye configuración de controladores, instalación de cadena de herramientas, diseño gráfico, compilación, verificación y carga en la placa de hardware FPGA.  
>> Es compatible con diferentes kits FPGA: IceZum Alhambra, iCEStick, TinyFPGA,…  
>><p style= "text-align: center"> <img src="https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/Entorno%20Icestudio.PNG">  
>>
***
# 3- Github
> GitHub es una plataforma de desarrollo colaborativo para realizar proyectos. Este usa un sistema de control de versiones Git, es decir te deja revisar y realizar cambios entre tus archivos o programas, así como marcar o ver el estado de los mismos.  
> Además, tiene un mecanismo de almacenamiento de los archivos, permitiendo editarlo desde el mismo sitio donde se guarda y teniendo un registro de todos los datos.  
> Más allá de eso, te permite crear “organizaciones” dentro de la plataforma, grupos donde puedes invitar gente para desarrollar uno o varios proyectos. Estos mismos se guardan en repositorios, los cuales pueden hacerse públicos como privados para compartir o guardar información.  
> ![](https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/Github.png)  
> Aquí podéis ver varios de nuestros repositorios  
>  
> En este reto hemos utilizado [github](https://github.com/) para alojar los archivos y para documentar nuestro trabajo.  
> Enlace a nuestro GitHub: https://github.com/LSB-ELEK
***
# 4- Trello
> Trello es un software y página web que se usa para organizar y administrar proyectos, tanto en equipo como en solitario.  
> Para este proyecto hemos decidido que sería una buena opción el probarlo para tener un planning general de lo que íbamos haciendo, así como para conversar entre nosotros sobre que iremos preparando y desarrollando. También lo usamos para saber cuando tendríamos que tenerlo terminado y quien se ocupa de cada tarea.  
> Su uso es muy sencillo, creas un tablero donde insertas un par de listas y añades en ellas notas cortas sobre las tareas a realizar.  
> ![](https://raw.githubusercontent.com/LSB-ELEK/SigueLineasFPGA/main/img/Trello.png)  
> Además de las funciones que hemos mencionado, puedes comentar cada nota para hacer saber al otro cualquier tipo de aviso o de mejora. Otro uso que se le puede dar es añadir archivos de Drive, Dropbox… para un fácil acceso a ellos.  
> Aquí nuestro Trello: https://trello.com/b/Z8UsgEr0/siguelineas 
***
# 5- Lap Timer
> Hemos diseñado y construido un cronometro de vueltas para obtener los tiempos en la carrera
> ![](https://github.com/LSB-ELEK/Lap_Timer/blob/main/img/Lap%20Timer%20(1).jpg?raw=true)  
> ![](https://github.com/LSB-ELEK/Lap_Timer/blob/main/img/Lap%20Timer%20(2).jpg?raw=true)  
> ![](https://github.com/LSB-ELEK/Lap_Timer/blob/main/img/Lap%20Timer%20(3).jpg?raw=true)
> Link del proyecto: https://github.com/LSB-ELEK/Lap_Timer  

