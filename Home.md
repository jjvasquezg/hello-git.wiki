## Laboratorio 1

### Profesor: Milton Alfonso Martínez Negrete

### Integrantes
### Juan Jose Vasquez
### Sebastian Giraldo
### Santiago Alvarez
### Yesid Rivera

### 1. Asigne a una variable llamada U el numero 318
u <- 318

### 2. Imprima la variable u de modo que se muestre en el reporte
print(u)

### 3. Asigne a una variable llamada puntaje el numero 826, y agregue ;puntaje a la linea de codigo. Explique que efecto tuvo agregar ;puntaje
puntaje <- 826 ;puntaje
### el comando ;puntaje imprimió la variable

### 4. Genere una secuencia de numeros del 12 al 82 utilizando la funcion seq. ¿Utilizo print o ; para imprimir la secuencia? ¿Por que?
secuencia = seq(12, 82) ;secuencia
### Utilizamos ; por comodidad (aunque previamente se discutio que el llamado directo a la funcion print es normalmente mas eficiente).

### 5.Guarde en una varibale llamada v_1 una secuencia de numeros del 113 245. Imprima 
v_1 = seq(113, 245) ;v_1

### 6. Guarde en una variable v_2 una secuencia de numeros del 113 al 245 sin utilizar la funcion seq. Imprima - ¿Encuentra alguna diferencia con v_1?
v_2 = 113:245 ;v_2 

### No se encuentra ninguna diferencia a nivel impreso. El vector es el mismo.

### 7. Modifique la variable v_1 de tal forma que contenga la secuencia de numeros de 3 en 3. Asigne esta secuencia a la variable v_3. Imprima.

v_1 = seq(113, 245, 3) ;v_1
v_3 = v_1
print(v_3)

### 8. Intente desarrollar el ejercicio anterior con el codigo 113:245, by=3. ¿Funciona?
### v_3_different = 113:245, by=3;
### NO FUNCIONA. La coma no pertenece a la correcta sintaxis de este metodo para generar secuencias. Por eso se deja comentado.

### 9. Genere un vector con los numeros del 113 al 128 y guardelo en una variable llamada vector_1. Utilice la funcion matrix. Imprima. ¿Cual es la diferencia con v_1?
vector_1 = matrix((113:128)) ;vector_1
### La diferencia es la forma del arreglo. Mientras que seq genera archivos con multiples columnas, matriz genera un arreglo con una unica columna (y por ende la informacion se guarda en multiples filas).

### 10. Genere una matriz de 4 filas y 4 columnas con los numeros del 113 al 128 y guardela en un archivo llamado matriz_1. 
matriz_1 <- matrix((113:128), 4,4);matriz_1

### 11. Genere una variable llamada t con una secuencia de numeros del 1 al 20. Genere un vector con la funcion t**3  y asignele una variable llamada vector_2. Imprima.
t = seq(0, 20)
vector_2 = c(t)**3 ;vector_2

### 12. Haga una grafica de puntos de la variable t. 
plot(t, type="p")

### 13. Haga una gráfica de linea del vector_2.
plot(vector_2, type="o")

### 14. Modifique la matriz_1 cambiando la posición [3,2] de la matriz por un 118. Imprima nuevamente la matriz_1.
matriz_1[3,2] = 118;matriz_1

### 15. Haga un gráfico de puntos de la columna 2 de la matriz_1.
plot(matriz_1[,2], type = "p", pch = 16, col = "red", main= "Columna 2 Matriz_1")
