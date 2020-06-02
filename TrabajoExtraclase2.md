4. Analicis del Problema
Detectar objetos -> valor1
 Valor2

Procesos ->
resta=0;
 while (valor1>=valor2){
 valor1=valor1-valor2;
 resta++

Salidas-> resta
Presentar: Resta
5. Diseño del Programa
1.Declarar Datos
Int valor1=0;
Int valor2 =0;
Int resta=0;
 2.Metodo Dividir()
 resta=0;
 while (valor1>=valor2){
 valor1=valor1-valor2;
 resta++;
Fin Metodo Dividir()
Fin clase RestaRepetitiva

RestaRepetitiva
-valo1
-valor2
-resta
+Dividir()
EjecutaResta
Clase EjecutaResta
1.Metodo Principal()
Declarar ,crear e inciar objeto
 RestaRepetitiva resta = new RestaRepetitiva()
Solicitar el ingreso del dividendo
Leer valor1
Solicitar el ingreso del divisor
Leer valor2
Establecer resta.Dividir()
Imprimir resta.Resta()
Fin Metodo principal
Fin Clase EjecutaResta
_________________________________________________________________________
1. DIAGRAMA DE CLASES
Modelo

 Controlador
 Vista?
2. Analicis del Problema
Detectar objetos -> valor1
 Valor2

Procesos ->
for (int i = 1; i <=valor2; i++) {
 producto = producto +valor1;
Salidas-> producto
Presentar: producto
MultiplicacionEnteros
-valo1
-valor2
-producto
+Dividir()
EjecutaMultiplicacion
3. Diseño del Programa
1.Declarar Datos
Int valor1=0;
Int valor2 =0;
Int producto=0;
 2.Metodo Multiplicar()
 for (int i = 1; i <=valor2; i++) {
 producto = producto +valor1;
Fin Metodo Multiplicar()
Fin clase MultiplicacionEnteros

Clase EjecutaMultiplicacion
1.Metodo Principal()
Declarar ,crear e inciar objeto
 MultiplicacionEnteros enteros = new MultiplicacionEnteros()
Solicitar el ingreso del valor1
Leer valor1
Solicitar el ingreso del valor2
Leer valor2
Establecer enteros.Dividir()
Imprimir resta.Multiplicar()
Fin Metodo principal
Fin Clase EjecutaMultiplicacion