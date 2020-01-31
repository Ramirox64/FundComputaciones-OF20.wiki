INICIO

n,i(n-n)

n=0

<<"Digite el la cantidad de numeros"

n

num[n],i(n-n)

Para(i<-0;i<n;i++)Haga

<<" Ingrese el numero " , + (i+1) + ":"

num[i]

Fin_Para

Para (i<-0;i<n;i++)Haga

<<num[i]

Fin_Para

Para(i<-0;i<n;i--)Haga

<<num[i-1]

Fin_Para

FIN

INICIO

lim,sobre,deb,i(0-n)

prom,d(0-n)

lim<-0,sobre<-0,deb<-0,prom<-0

<<"Digite la cantidad de notas"

lim

notas[lim],d(0-n)

Para(i<-0;i<lim;i++)Haga

<<"Digite la nota " + (i+1) + ":"

notas[i]

Fin_Para

prom<-notas[i]/lim

Si(notas[i]==prom)entonces

sobre<-sobre+1

Sino

deb<-deb+1

Fin_Si

<< + sobre + " notas superan la media; " + deb + " notas estan por debajo de esta"

FIN

INICIO

lim,num2,mayor,i(0-n)

lim<-0,num2<-0,mayor<-0

<<"Digite la cantidad de numeros"

lim

lista2[lim],i(0-n)

Para(i<-0;i<lim;i++)Haga

<<"Digite el numero ",+ (i+1),+ ":"

lista2[i]

Fin_Para

<<"Ingrese un numero, sea del grupo de números o aleatorio"

num2

Para(i<-0;i<lim;i++)Haga

Si(lista[i]>num2)entonces

    mayor<- lista[i]
Sino

    mayor<-num2
Fin_Si

Fin_Para

<<"Los elementos mayores que ",+ num2 ,+ "son: " +, mayor

FIN

INICIO

lim,menor,i(0-n)

lim <- 0

<<"Digite la cantidad de números: "

lim

lista[lim],i(0-n)

Para(i<-0;i<lim;i++)Haga

<<"Digite el numero ",+ (i+1),+ ":"

lista[i]

Fin_Para

menor<-lista[0]

Para(i<-0;i<lim;i++)Haga

Si(lista[i]<menor)entonces

   menor<- lista[i]
Sino

   menor<-menor
Fin_Si

Fin_Para

<<"El elemento mínimo es: ",+ menor

FIN