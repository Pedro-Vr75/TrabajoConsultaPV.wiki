## **Programación Funcional y Reactiva**

**Objetivos:**  
- Aplicar los conocimientos sobre funciones de orden superior.  
- Enviar una función como parámetro.  

-------------------------------------------------------------------------------------------------------------------------------------
## Descripción:     

Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese método estable lo siguiente:  
<img width="672" height="207" alt="image" src="https://github.com/user-attachments/assets/33942131-439c-4514-a307-d617fd200443" />  

¿Qué es la Regla de Simpson 1/3? 
La Regla de Simpson 1/3 es un método de integración numérica, es decir, una forma de aproximar el valor de una integral definida.  

Se la utiliza cuando:   
-No es fácil calcularla analíticament.    
-Queremos una aproximación rápida.   
-La función no tiene integral exacta conocida.  
-------------------------------------------------------------------------------------------------------------------------------------

## **1. Función de Integración: Simpson 1/3**  

def integracion(a: Double, b: Double, f: Double => Double): Double = {  
  val xMedio = (a + b) / 2.0  
  (b - a) * (f(a) + 4 * f(xMedio) + f(b)) / 6.0  
}  

a | Límite inferior de la integral  
b | Límite superior de la integral  
f | Función a integrar (tipo Double => Double)  

-------------------------------------------------------------------------------------------------------------------------------------
## **2. Función para calcular el error aproximado**  

def errorAprox(valorEsperado: Double, valorObtenido: Double): Double = valorEsperado - valorObtenido  

-------------------------------------------------------------------------------------------------------------------------------------
## **3. Funciones utilizadas para las integrales**  

En este caso yo utilice funciones con nombre, para hacer un código mas claro y fácil de entender.  
def f1(x: Double): Double = -x * x + 8 * x - 12  
def f2(x: Double): Double = 3 * x * x  
def f3(x: Double): Double = x + 2 * x * x - x * x * x + 5 * Math.pow(x, 4)  
def f4(x: Double): Double = (2 * x + 1) / (x * x + x)  
def f5(x: Double): Double = Math.exp(x)  
def f6(x: Double): Double = 1.0 / (x - 1)  
def f7(x: Double): Double = 1.0 / (1 + x * x)  

-------------------------------------------------------------------------------------------------------------------------------------
## **4. Resultados de las Integrales con Simpson 1/3**  

Cada integral muestra:  
-Valor obtenido por la aproximación numérica  
-Valor esperado (referencia teórica o calculada)  
-Error aproximado   
<img width="532" height="902" alt="image" src="https://github.com/user-attachments/assets/385171b4-4d45-4176-b2b1-bfd7629838f7" />


