## Problema 1

### Respuesta

Clave, x(13)[5((A-Z),(a-z)),8(0-n).!(3,5,7)]

## Problema 2

### Respuesta

{~[(10/2)v(20*30(5+15-2)>2*4)]^[3^2>4^3]}

{~[5v60(18)>8]^[9>64]}

{~[5v1080>8]^[F]}

{~[5vV]^[F]}

## Problema 3

### Respuesta

//Algoritmo orientado a datos

nombre del cliente <- nombre, x[(A-Z),(a-z),(BS)]

tipo de cliente <- tipo, x[(A-Z),(a-z)]

cantidad de libros <- ,libros i[0-n]

total a pagar <- total, d[0-n]

descuento <- descuento, d[0-n]

neto a pagar <- neto_a_pagar, d[0-n]

costo del libro <- costo_del_libro, d[0-n]

//Miniespecificacion

//Declaración de variables

nombre, tipo, x[(A-Z), (a-z),(BS)]

libros, neto_a_pagar i[0-n]

total, descuento, costo, d[0-n]

//Inicializacion de variables

nombre<-0

tipo<-0

libros<-0

neto_a_pagar<-0

total<-0

descuento<-0

costo<-0

//Entrada de datos

<<"Ingrese el nombre del cliente"

>>nombre

<<"Ingrese el tipo de cliente"

>>tipo

<<"Ingrese la cantidad de libros"

>>libros

<<"Ingrese el valor del costo del libro"

>>costo

//Proceso

Si(tipo=1)Entonces

descuento<-neto_a_pagar*0.3 

Si(tipo=2)Entonces

descuento<-neto_a_pagar*0.2

Si(tipo=3)Entonces

descuento<-neto_a_pagar*0.2
FinSi

FinSi

FinSi

Si(libros>5 & libros <=10)Entonces

descuento<-descuento*0.04

Si(libros>10)Entonces

descuentos<-descuentos*0.08

FinSi

FinSi

FinalAlgortimo

![1](https://raw.githubusercontent.com/jagonzalez47/FundComputaciones-OF20/master/Parcial/1.jpg)

## Problema 4

### Respuesta

//Declaracion de variables

Definir cantidadAlumno Como Entero

Definir costo1, costo2, costo3 Como Real

Definir resultado Como Real

cantidadAlumno<-150

costo1<-65

costo2<-70

costo3<-95

resultado<-0

//Entrada de datos

Escribir"Ingrese la cantidad de estudiantes"

Leer cantidadAlumno

//Escribir cantidadAlumno

Si(cantidadAlumno>100)Entonces

Escribir"Lo que tiene que pagar cada alumno es:", costo1

resultado=cantidadAlumno*costo1

Escribir"El total a pagarle a la empresa de transporte es:", resultado

SiNo
Si(cantidadAlumno>50 & cantidadAlumno<99)Entonces

Escribir"Lo que tiene que pagar cada alumno es:", costo2

resultado=cantidadAlumno*costo2

Escribir"El total a pagarle a la empresa de transporte es:", resultado

SiNo

Si(cantidadAlumno>30 & cantidadAlumno<49)Entonces

Escribir"Lo que tiene que pagar cada alumno es:", costo3

resultado=cantidadAlumno*costo3

Escribir"EL total a pagarle a la empresa de transporte es:", resultado

SiNo

Si(cantidadAlumno<30)Entonces

resultado=cantidadAlumno/4000

Escribir"El total a pagar por alumno es:", resultado

//El valor a pagarle a la compañia de transporte es 4000


FinSi

FinSi

FinSi
		
FinSi
		
FinAlgoritmo

![2](https://raw.githubusercontent.com/jagonzalez47/FundComputaciones-OF20/master/Parcial/2.jpg)

## Problema 5 

### Respuesta

Inicio

//Declaración de variables

n.i[0-n]

//Inicializacion de variables

n<-0

//Entrada de datos

<<"Ingrese el numero a verificar"

>>n

//Proceso

Si(nMod2=0)Entonces

a<-par

Sino

a<-impar

FinSi

Si(n<0)Entonces

b<-negativo

SiNo

b<-positivo 

<<"El numero"+n+"es"+a+"\nElnumero"+n+"es"+b+

![3](https://raw.githubusercontent.com/jagonzalez47/FundComputaciones-OF20/master/Parcial/3.jpg)



