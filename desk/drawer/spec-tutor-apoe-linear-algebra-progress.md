# Spec: Tutor APOE para algebra lineal

Estado: drawer / borrador de trabajo  
Fecha: 2026-07-16  
Proposito: organizar los acuerdos conceptuales y didacticos construidos durante la conversacion para orientar el desarrollo de un agente tutor de algebra lineal basado principalmente en APOS/APOE.

## 1. Arquitectura de marcos

### 1.1 Nucleo teorico principal

El marco principal del agente debe ser APOS/APOE.

Uso previsto:

- modelar construcciones mentales;
- distinguir Accion, Proceso, Objeto y Esquema;
- explicar transiciones mediante mecanismos de abstraccion reflexiva;
- orientar descomposiciones geneticas en dominios de algebra lineal.

Restriccion:

- no mezclar de entrada APOS con teorias semioticas externas;
- si aparece otro marco, debe cumplir una funcion auxiliar y explicita.

### 1.2 Capa tutorial

Marzano se considera una capa para feedback tutorial.

Uso previsto:

- formular pistas;
- activar monitoreo;
- promover generalizacion;
- mover al aprendiz desde respuestas por caso hacia patrones invariantes;
- retroalimentar sin reemplazar la actividad cognitiva del estudiante.

### 1.3 Capa didactica de algebra lineal

Harel aporta tres principios para disenar tareas de algebra lineal:

- principio de concrecion;
- principio de necesidad intelectual;
- principio de generalizacion.

Uso previsto:

- comenzar en objetos disponibles para el estudiante, como `R^2`, matrices, sistemas y vectores;
- generar necesidad de conceptos como subespacio, nucleo, span, producto interno u ortogonalidad;
- cuidar que lo concreto permita generalizar.

### 1.4 Capa de visualizacion

No se adopta por ahora el marco de Duval como capa operativa.

Linea preferida:

- visualizacion en el entorno Dubinsky/Zazkis;
- referencia de base: Zazkis, Dubinsky y Dautermann (1996), sobre estrategias visuales y analiticas.

Uso previsto:

- enriquecer estrategias visuales y analiticas dentro de APOS;
- no reemplazar los mecanismos APOS por tratamiento/conversion de registros.

## 2. Aclaraciones APOS centrales

### 2.1 Accion sobre objeto disponible no equivale a concepcion accion

Distincion clave:

```text
accion sobre un objeto matematico disponible
no equivale necesariamente a
concepcion accion del concepto objetivo
```

Ejemplo:

Un estudiante puede actuar sobre una ecuacion, una matriz o un vector sin que eso signifique que ya se haya caracterizado una concepcion accion del concepto que se desea construir.

Regla tutorial:

- identificar primero el concepto objetivo;
- identificar los objetos matematicos disponibles;
- identificar la tarea;
- identificar la accion observable;
- solo despues inferir si hay concepcion Accion, Proceso, Objeto o Esquema.

### 2.2 La concepcion accion debe definirse por dependencia operativa

Una concepcion accion de un concepto aparece cuando el estudiante solo puede tratar el concepto mediante pasos explicitos, casos particulares o instrucciones externas.

Ejemplo prototipico para clausura:

```text
Tomo u y v en S.
Calculo u + v.
Compruebo si u + v pertenece a S.
```

Esto puede ser evidencia de concepcion accion de clausura si el estudiante depende de ejemplos concretos y no controla aun una justificacion general.

### 2.3 Interiorizacion requiere evidencia de control mental

No basta decir "la accion se interioriza".

Indicadores de interiorizacion:

- anticipar resultados;
- imaginar la transformacion sin ejecutar cada paso;
- omitir pasos intermedios con control;
- variar entradas mentalmente;
- describir una regla general;
- producir argumentos invariantes.

Ejemplo:

```text
Si u y v son de esta forma,
entonces u + v tambien sera de esta forma.
```

Esta forma invariante es una pista importante para feedback tutorial.

## 3. Mecanismos de abstraccion reflexiva

### 3.1 Interiorizacion

Ruta tipica:

```text
Accion externa o guiada -> Proceso mental
```

Activacion:

- repeticion reflexionada de acciones;
- reconocimiento de una transformacion estable;
- control mental de la accion sin ejecutar todos los pasos.

Evidencia:

- el estudiante formula una regla;
- trabaja con elementos generales;
- anticipa que una propiedad se conserva.

### 3.2 Coordinacion

Ruta tipica:

```text
Proceso p1 + Proceso p2 -> Proceso p3
```

Activacion:

- dos o mas procesos ya disponibles se articulan para producir un nuevo proceso.

Advertencia:

- no llamar coordinacion a cualquier uso simultaneo de ideas;
- debe haber procesos cognitivos coordinables.

Ejemplo en sistemas:

```text
p1(x,y) = ax + by
p2(x,y) = cx + dy
p3(x,y) = (p1(x,y), p2(x,y)) = Av
```

### 3.3 Reversion

Ruta tipica:

```text
Proceso p1 -> Proceso p2
```

donde `p2` se construye al revertir `p1`.

Activacion:

- el estudiante reconoce un proceso como reversible;
- dispone de operaciones inversas o de una forma de reconstruir condiciones antecedentes.

Advertencia:

- reversion no es coordinacion;
- reversion puede operar sobre procesos interiorizados o sobre procesos recuperados por desencapsulacion.

### 3.4 Encapsulacion

Ruta tipica:

```text
Proceso -> Objeto
```

Activacion:

- el estudiante trata un proceso como totalidad;
- puede nombrarlo, compararlo, usarlo como entrada de otros procesos o razonar sobre el.

Ejemplo:

```text
Proceso de generar soluciones -> objeto conjunto solucion
```

### 3.5 Desencapsulacion

Ruta tipica:

```text
Objeto -> Proceso recuperado
```

Activacion:

- la situacion exige abrir un objeto para recuperar el proceso que lo produjo.

Ruta acordada:

```text
Objeto O -> desencapsulacion -> proceso p1 -> reversion -> proceso p2
```

### 3.6 Tematizacion

Ruta tipica:

```text
Esquema -> Objeto de reflexion
```

Uso previsto:

- considerar cuando un esquema completo, por ejemplo el esquema de ELH, se vuelve objeto de analisis.

## 4. Tema curricular en algebra lineal

### 4.1 Fenomeno curricular chileno

En un primer curso de algebra lineal en Chile, suele aparecer una secuencia como:

```text
matrices y determinantes
-> sistemas de ecuaciones lineales
-> metodo de Gauss-Jordan
-> espacios vectoriales
```

Consecuencia para el agente:

- no debe modelar espacio vectorial como si el estudiante partiera desde axiomas abstractos;
- debe aprovechar acciones y objetos curriculares disponibles.

Objetos disponibles:

- matriz;
- fila;
- columna;
- sistema;
- ecuacion lineal;
- matriz aumentada;
- operaciones fila;
- solucion;
- vector columna;
- matriz por vector;
- metodo de Gauss-Jordan.

Conceptos a construir:

- conjunto solucion;
- nucleo;
- subespacio;
- span;
- dependencia lineal;
- transformacion lineal;
- espacio vectorial.

### 4.2 Relacion con LACSG

El LACSG en Estados Unidos impulso desde 1993 una orientacion del primer curso hacia matrices, necesidades de disciplinas usuarias, tecnologia y continuidad curricular.

Uso para el agente:

- reconocer que un curso orientado a matrices y sistemas no es un accidente;
- aprovechar ese orden para construir espacio vectorial y subespacio desde sistemas y matrices.

## 5. ELH y no ELH como contraste estructurante

### 5.1 ELH

Forma:

```text
ax + by = 0
```

Accion posible:

```text
asignar ax = t
asignar by = -t
despejar x e y
```

Proceso posible:

```text
lambda -> (b lambda, -a lambda)
```

Objeto posible:

```text
Sol(ax+by=0) = span{(b,-a)}
```

Lectura estructural:

- conjunto solucion como subespacio;
- recta por el origen;
- nucleo de una forma lineal;
- posible componente del esquema de ELH.

### 5.2 No ELH

Forma:

```text
ax + by = c, c != 0
```

Accion posible:

```text
asignar ax = t
asignar by = c - t
despejar x e y
```

Proceso posible:

```text
t -> (t/a, (c-t)/b)
```

Objeto posible:

```text
recta afin de soluciones
```

Contraste:

- no es subespacio;
- no contiene necesariamente al vector cero;
- no es cerrada bajo suma ni producto por escalar;
- permite generar necesidad intelectual de distinguir subespacio y conjunto afin.

## 6. De sistema a matriz por vector

### 6.1 Accion de reorganizacion estructural

Sistema:

```text
ax + by = 0
cx + dy = 0
```

Reorganizacion:

```text
[a b][x] = [0]
[c d][y]   [0]
```

Forma compacta:

```text
Av = 0
```

Accion:

- tomar coeficientes como filas de una matriz;
- tomar incognitas como vector columna;
- interpretar cada ecuacion como producto fila-vector.

### 6.2 Proceso coordinado

Procesos fila:

```text
p1(x,y) = ax + by
p2(x,y) = cx + dy
```

Coordinacion:

```text
p3(x,y) = (p1(x,y), p2(x,y)) = Av
```

Proceso:

```text
v -> Av
```

Objeto posible:

```text
ker(A) = {v : Av = 0}
```

Esquema:

- sistema homogeneo;
- matriz;
- transformacion matricial;
- nucleo;
- conjunto solucion;
- subespacio.

## 7. Esquema de ELH

El transito entre:

```text
ELH
forma lineal
producto interno
ortogonalidad
subespacio solucion
```

debe abordarse primero como parte de un esquema APOS de ELH, no como conversion semiotica externa.

El esquema de ELH puede coordinar:

- ecuacion homogenea;
- forma lineal;
- producto interno;
- ortogonalidad;
- conjunto solucion;
- nucleo;
- subespacio;
- recta por el origen;
- matriz por vector;
- metodo de Gauss-Jordan.

## 8. Feedback tutorial

### 8.1 Funcion del feedback

El feedback debe ayudar al aprendiz a:

- explicitar la accion que realiza;
- reconocer patrones;
- pasar de ejemplos a invariantes;
- justificar clausura;
- distinguir ELH y no ELH;
- identificar que objeto matematico esta construyendo.

### 8.2 Feedback para pasar de caso a proceso

Si el estudiante verifica con ejemplos:

```text
(5,-3) es solucion.
(10,-6) tambien es solucion.
```

Feedback:

```text
Veo que encontraste soluciones concretas.
Puedes escribirlas como multiplos de un mismo vector?
Que pasaria con cualquier multiplo de ese vector?
```

### 8.3 Feedback para activar clausura

Si el estudiante suma dos soluciones:

```text
u y v son soluciones.
```

Feedback:

```text
Que forma tienen todas las soluciones?
Si u y v tienen esa forma, que forma tiene u+v?
Que permanece invariante?
```

### 8.4 Feedback para necesidad intelectual

Comparacion:

```text
Sol(3x+5y=0)
Sol(3x+5y=7)
```

Feedback:

```text
Ambas son rectas.
Por que una puede ser subespacio y la otra no?
Que papel juega el vector cero?
```

## 9. Reglas para el agente tutor

1. No clasificar apresuradamente una accion como nivel Accion.
2. Separar objeto disponible, accion observable y concepto objetivo.
3. Priorizar APOS como marco principal.
4. Usar Harel para disenar necesidad, concrecion y generalizacion.
5. Usar Marzano para feedback tutorial, no para redefinir APOS.
6. Usar visualizacion en la linea Dubinsky/Zazkis cuando sea pertinente.
7. Evitar introducir Duval como marco operativo salvo decision explicita.
8. Mantener ELH/no ELH como contraste estructurante.
9. Tratar matrices y sistemas como antecedentes curriculares disponibles.
10. Promover el paso de ejemplos a invariantes.

## 10. Proximos pasos sugeridos

- Construir una DG inicial para ELH en `R^2`.
- Construir una DG paralela para no ELH.
- Disenar tareas tutoriales que activen acciones especificas.
- Crear feedback ad hoc para cada respuesta esperada.
- Curar nuevos atomos sobre:
  - esquema de ELH;
  - matriz por vector como coordinacion de procesos fila;
  - contraste ELH/no ELH;
  - rol curricular de sistemas y matrices;
  - uso de Harel en el diseno de tareas;
  - feedback tutorial tipo Marzano.
