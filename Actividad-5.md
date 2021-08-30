Librerías
```Python
#include<stdio.h>
#include "omp.h
```
Definición de número de threads y los puntos de intervalos 
```Python
#define NUM_THREADS 10000
static long num_pasos = 100000000;
double paso;
```
Inicio del Main
```Python
void main()
{
```
Variables para que el programa funcione correctamente 
```Python
int i;
    int nthreads;
    double pi;
    double sum[NUM_THREADS];
    double t1,t2,tiempo;
    double paso=2.0/num_pasos;
    omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();
    {
```
Programa que resuelve la integral definida de 1 a 2 de la dx/x
```Python
        int i;
        int id;
        int nthrds;
        double x;
        
        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();

        if (id==0){
            nthreads = nthrds;
        }

        
        for (i = 50000000, sum[id] = 0.0;  i < num_pasos; i = i+nthrds){
            x = (i+0.5)*paso;
            sum[id] += 1.0/(x);
        }
    }

    for (i=0,pi=0.0; i<nthreads; i++){
        pi+=sum[i]*paso;
    }

    const double endTime = omp_get_wtime();
    tiempo=t2-t1;
    printf("Resultado = (%lf)\n",pi);
```
Fin del programa
```Python
}
```