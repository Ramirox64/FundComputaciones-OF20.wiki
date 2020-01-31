11

Inicio

i;j;n;sum,i[o-n]

[i,n,sum,j]<-0

<<ingrese el tamaño de la matriz

n

A[n][n],i[o-n]

para (i=0;i<=n;i++)hacer

para (j=0;j<=n;j++)hacer

  << "ingrese los elementos de la matriz"

    A[i][j]

fin_para
fin_para

para (i=0;i<=n;i++)hacer

para (j=0;j<=n;j++)hacer

  si (i==j)entonces

   sum<-sum+ A[i][j]

  fin_si

fin_para
fin_para

<<"la suma de la diagonal pricipal es: "+sum

Fin

12 Inicio

i,j,n,m,neg,pos,i[o-n],a[1000][1000],i[o-n]

[i,j,n,m,neg,pos]<-0

<<ingrese el numero de filas

>>n

<<ingrese el numero de columnas

>>m

para(i=0;i<n;i++)hacer

  para (j=0;j<m;j++)hacer

   <<ingrese los elemntos

   >>  a[i][j]

  fin_para

fin_para

para(i=0;i<n;i++)hacer

   para (j=0;j<m;j++)hacer

     si ( a[i][j]<0)entonces

      neg=neg+ a[i][j]

     sino

      pos=pos+ a[i][j]

     fin_si

   fin_para

 fin_para
<<la suma de los numeros positivos es: +pos

<<la suma de los numeros negativos es: +neg

Fin

15

inicio

i,j,m,i,k[o-n],a[1000][1000],i[o-n]

[i,j,m,k]<-0

<<ingrese el tamaño de la matriz

>>m

para (i=0;i<=n;i++)hacer

  para (j=0;j<=n;j++)hacer

    << "ingrese los elementos de la matriz"

    a[i][j]

  fin_para
fin_para

para (i=0;i<=n;i++)hacer

 para (j=0;j<=n;j++)hacer

   si(  a[i][j]==  a[i][j])

    k++

   fin_si

 fin_para
fin_para

si(k== (n^2))

<<la matriz es simetrica
sino

<<la matriz no es simetrica
fin_si

fin