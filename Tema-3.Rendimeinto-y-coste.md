* MIPS: Millones de instrucciones por segundos.
* MFLOPS: 16000 petaflops.Millones de instrucciones en punto flotante por segundo.
No fijarse en ese dato porque depende mucho de sus flops en base a la ISA que está usando.Si son de ISAs distinto ese valor no es el mismo.Cuando tenemos ordenadores de la misma familia,si vale la pena,tener en cuenta los MFLOPS.
* MIPS de pico: El máximo de millones de instrucciónes por segundo de la que una máquina puede aspierar.
* MIPS relativos: MIPS de una máquina,  relativos a otra máquina de referencia.
* Ley de Amdahl:  nos da la posibilidad de calcular la aceleración, que depende de dos factores:
La fracción de tiempo de ejecución de la máquina original que podemos utilizar para aprovechar la mejora, (fracción_mejorada).La optimización lograda por el modo de ejecución mejorado: cuanto más rápido se
ejecuta una tarea si solamente se utilizara el modo mejorado (aceleración_mejorada).