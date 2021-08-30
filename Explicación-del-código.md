En este código, primero se incluyen los encabezados necesarios. Se usará la librería OpenMP para la paralelización.
```c
#include<stdio.h>
#include "omp.h"
```
Luego, dado que se tomarán en cuenta 1x10^8 puntos en el intervalo de integración, se define ese número de pasos. Además, se define el número de hilos a usar.
```c
static long num_pasos = 100000000;

#define NUM_THREADS 130
```
Se define la función a integrar. En este caso, la función es 1/x:
```c
double function(double valor_x){
    return (1.0/valor_x);
}
```
En el main, se definen ciertas variables a usar. En el arreglo `sum` se guardarán las sumas temporales individuales que calcule cada hilo. Además, se define `delta_x`. Se inicia también el conteo del tiempo:
```c
int main()
{   
    int i;
    int nthreads;
    double pi;
    double sum[NUM_THREADS];
    double t1;
    double t2;
    double tiempo;
    double delta_x = 1.0/num_pasos;
    
    omp_set_num_threads(NUM_THREADS);

    const double startTime = omp_get_wtime();
```
Este código, corresponde al código de la paralelización. Se crean ciertas variables de control para identificar al id del hilo, y el número de hilos en total que participarán en la obtención del resultado.
```c
    #pragma omp parallel
    {
        int id;
        int i;
        int nthrds;

        double x = 0.0;

        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();

        printf("id: %d , nthrds: %d\n", id, nthrds);

        if(id == 0)
            nthreads = nthrds;
```
Ahora bien, se ejecuta un ciclo for. Cada hilo resolverá una parte de la integral. Los resultados temporales que calcule cada hilo se guardarán en su respectivo espacio del arreglo `sum`:
 ```c
        for(i = id, sum[id] = 0.0; i<num_pasos; i = i+nthrds){
            x = ((i + 0.5) * delta_x)+1;    
            sum[id] += function(x);
        }        
    }
```
Luego, para obtener el resultado, se hace la suma de lo que hay en cada espacio del arreglo multiplicado por el valor de `delta_x`. El resultado final se guarda en una variable llamada "pi":
 ```c
    for(i = 0, pi = 0.0; i<nthreads; i++){
        pi+=sum[i] * delta_x;
    }
```
Finalmente, se calcula el tiempo que se tardó el programa en ejecutar con el numero de hilos seleccionado, e imprime el resultado final, que para esta integral definida debería ser 0.69314:
 ```c
    t2 = omp_get_num_threads();
    const double endTime = omp_get_wtime();
    tiempo = t2-t1;
    printf("pi = (%lf)\n", pi);
    printf("tomo (%lf) segundos\n", (endTime -startTime));

}
```