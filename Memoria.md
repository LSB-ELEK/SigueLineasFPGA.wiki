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
>>(IMAGEN)  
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
>>> (IMAGEN)  
>>### 1.8.2.- OR
>>> La puerta “OR”  tan solo necesita que una de las entradas sea HIGH para obtener un HIGH en la salida. Este tipo de puerta, aplica una suma booleana.  
>>> (IMAGEN)  
>>### 1.8.3.- NOT
>>> La puerta NOT es un inversor lógico, por lo que un HIGH en la entrada se convertirá en LOW en la salida.
>>> (IMAGEN)  
>>### 1.8.4.- XOR
>>> Con la puerta XOR (“Exclusive-OR”) tan solo tendremos un 1 como salida cuando una única entrada sea 1, por lo que cuando las dos entradas sean 0 tendremos 0 como salida y cuando las dos entradas sean 1 la salida también será 0.  
>>> (IMAGEN)  
>>### 1.8.5.- NAND
>>> La puerta NAND funciona como una puerta AND seguida de una puerta NOT.  
>>> (IMAGEN)  
>>### 1.8.6.- NOR
>>> Puerta OR con un inversor, por lo que tan solo será HIGH la salida cuando las dos entradas sean 0.  
>>> (IMAGEN)  
>>### 1.8.7.- XNOR
>>>La puerta XNOR es una puerta XOR seguida de un inversor. Por lo que la salida tan solo será HIGH cuando cuando las dos salidas sean HIGH o cuando las dos salidas sean LOW.  
>>> (IMAGEN) 
>## 1.9.- Sistemas combinacionales y secuenciales
>>   
>## 1.10.- Circuitos integrados
>>Un circuito integrado es un circuito electrónico montado sobre una pequeña placa de silicio. Todos los componentes que forman parte del circuito son un único chip. Gracias a su tamaño, su bajo coste y el bajo consumo de potencia que utilizan los circuitos integrados se han incorporado a los sistemas digitales con el paso del tiempo.  
>>#### Tecnología de los circuitos integrados
>>### 1.10.1.- TTL (“Lógica transistor a transistor”)
>>>La tecnología TTL usa resistencias, diodos y transistores bipolares para obtener funciones lógicas. Como se puede observar en la tabla, la tecnología TTL considera un 0 lógico (LOW) al rango de tensión que se sitúa entre 0V y 0.8V, como un 1 lógico (HIGH) al rango de tensión que está entre 2V y 5V. Hay un rango de tensión 0.8V a 2V el cual no se considera ni como HIGH ni cómo LOW. Por lo que a la hora de trabajar con esta tecnología debemos evitar ese rango de tensión.
>>### 1.10.2.- CMOS (“Semiconductor complementario de óxido metálico”)
>>>La tecnología CMOS utiliza transistores de efecto de campo (mosfet), los cuales son de tipo PMOS y NMOS. Esta tecnología reconoce como LOW los valores de tensión entre 0V y 1.5V, y reconoce como HIGH.
>## 1.11.- Biestables
>>
