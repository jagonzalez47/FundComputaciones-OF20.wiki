# Del Libro de Mancilla, pag.60 convertir los ejercicios desde el 3.7 al 3.15 en Miniespecificaciones.
## Ejemplo 3.7 calculo del área de un triangulo.
### Diseñar un algoritmo para calcular el área de un triangulo.

Inicio

//Declaración de variables

b,h,a[0-9]

//Inicialización de variables

b<-0

h<-0

a<-0

//Ingreso de datos

<<"Ingresar el valor de la base del triangulo:"

b

<<"Ingresar el valor de la altura del triangulo:"

h

//Proceso

area<-(b*h)/2

//Salida

<<"El area del triangulo es:"+area

Fin.

## Ejemplo 3.8 calculo de la longitud de una circunferencia de radio r.
### Diseñar un algoritmo para calcular el área de un triangulo.

Inicio

//Declaración de variables

Pi,ra,L,d[0-9]

//Inicialización de variables

Pi<-0

ra<-0

L<-0

//Ingreso de datos

<<"Ingresar el valor del radio de la circunferencia:"

ra

//Proceso

L<-(2Pira)

//Salida

<<"La longitud de la circunferencia es:"+L

Fin.

## Ejemplo 3.9 calculo del volumen de un cono
### Diseñar un algoritmo para calcular el volumen de un cono teniendo como datos de entrada generatriz (g) del cono y su radio (r)

//Declaración de variables

Pi,h,ra,V,d[0-9]

//Inicialización de variables

Pi<-0

h<-0

ra<-0

V<-0

//Ingreso de datos

<<"Ingrese el valor del radio del cono:"

ra

<<"Ingrese el valor de la altura del cono:"

h

//Proceso

V<-(Pi*ra*h)/3

//Salida

<<"Volumen del cono es:"+V

Fin.

## Ejemplo 3.10 Numero total de servidores de una red.
### Dado un conjunto de n servidores que apoyen una red de computadores, diseñe un algoritmo para calcular el numero total de conexiones entre los servidores que soportan la red.

Inicio

//Declaración de variables

NS,NTC,d[0-9]

//Inicialización de variables.

NC<-0

NS<-0

NTC<-0

//Ingreso de datos

<<"Ingrese la cantidad de servidores:"

NS

//Proceso

NTC<-NS*(NS-1)/2

//Salida

<<"El numero total de conexiones es:"+NTC

Fin.

## Ejemplo 3.11 calculo del numero numero de metros cúbicos contaminados por una pila.
### Si es posible que una sola pila contamine 175 000 litros de agua, ¿cuantos metros cúbicos de agua serán contaminados por la población de una ciudad de n millones de habitantes en un año si cada persona utiliza 2 pilas al semestre?

Inicio

//Declaración de variables

Habit,MtrsC,d[0-9]

//Inicialización de variables

Habit<-0

MtrsC<-0

//Ingreso de datos

<<"Ingrese el valor de habitantes de la ciudad:"

Habit

//Proceso

MtrsC<-4800Habit

//Salida

<<"El numero de metros cúbicos contaminados es:"+MtrsC

Fin.

## Ejemplo 3.12 Calculo de la resistencia total de un circuito en paralelo.
### Suponga que un circuito eléctrico tiene dos resistencias en paralelo, R1 y R2, diseñe un algoritmo para calcular la resistencia total del circuito. Análisis: La resistencia total de un circuito en paralelo de n resistencias 2 esta representada por la ecuación.

//Declaración de variables

R1,d[0-9]
R2,d[0-9]
Rt,d[0-9]

//Inicialización de variables

R1<-0
R2<-0
RT<-0

//Ingreso de datos

<<"Ingrese el valor del primer resistor:"

R1

<<"Ingrese el valor del segundo resistor:"

R2

//Proceso

Rt<-1/((1/R1)+(1/R2))

//Salida

<<"La resistencia total del circuito en paralelo es:"+Rt

Fin.

## Ejemplo 3.13 Área del trapecio circular
### Dado el radio mayor (R) y el radio menor (r) de un trapecio circular de amplitud en grados igual a g grados, diseñe un algoritmo que calcule el área del trapecio circular.

Inicio

//Declaración de variables

Rma,Rme,g,A,d[0-n]

//Inicialización de variables

Pi<-0

Rma<-0

Rme<-0

g<-0

A<-0

//Ingreso de datos

<<"Ingrese el valor del Radio mayor del Trapecio:"

Rma

<<"Ingrese el valor del Radio menor del Trapecio:"

Rme

<<"Ingrese el valor de la amplitud en grados del Trapecio:"

g

//Proceso

A<- (Pi*(RmaRma-RmeRme)g)/360

//Salida

<<"El área del Trapecio circular es:"+A

Fin.

## Ejemplo 3.14 Calculo del valor presente
Suponga que un inversionista invierte un capital C a una tasa de interés t durante n años. Si el interés de inversión es del 7 %, diseñe un algoritmo que calcule el valor presente del capital invertido al final del año K de la inversión.

Inicio

//Declaración de variables

C,anios,d[0-n]

inte,d[7/100]

//Inicialización de Variables

C<-0

inte<-0

anios<-0

//Proceso

VP<- (C/(1+inte)anios

//Salida

<<"El valor presente del capital invertido a final del año de la inversion es:"+Vp

Fin.

## Ejemplo 3.15 Metodo de ciframiento del Caesar
### Suponga el sistema de numeros digitales [0 al 9]; en un sistema de seguridad utilizan el metodo de cifrado llamado Caesar Method con un desplazamiento de n (1 = n = 9); si se captura un digito fuente igual a d, diseñe un algoritmo para cifrar el digito.

//Declaración de variables

C,d,n,i[0-n]

//Inicialización de variables

C<-0

d<-0

n<-0

//Ingreso de datos

<<"Ingresar el numero de digitos:"

d

<<"Ingresar el numero de posiciones:"

n

//Proceso

C<-(d+n)mod10

//salida

<<"El digito cifrado es:"+C

Fin.











