## Ejercicio práctico
Realizado con Asp.Net Core 2.1 (MVC)

Esta aplicación puede ser cargada con el IDE Visual Studio o con IIS Express.
* StartUp Project: Alumno.Presentation

### Pasos para la inicialización de los datos
1. Cuando el usuario inicie la aplicación, le aparecerá un input para que pueda teclear la dirección en disco del fichero con el que se desea trabajar. Posteriormente presiona el botón, el cual enviará al servidor dicha dirección.

![Presentación](https://user-images.githubusercontent.com/11047149/59570845-39acbb80-906c-11e9-804a-5567e41b719a.png)

2. Cuando el servidor adquiere la dirección, lee el fichero en busca de las hojas que este posee.
3. Si el fichero es correcto, la aplicación le muestra al usuario un modal para que seleccione la hoja del excel en la que este trabajará.

![Seleccione hoja](https://user-images.githubusercontent.com/11047149/59570853-4c26f500-906c-11e9-9bc1-5b2f55162d61.png)

4. Cuando la información llega al servidor, el primer paso que se realiza es hacer un cálculo de las estadísticas, paso necesario para las vistas de la aplicación. Seguidamente se carga solamente 5 estudiantes en memoria para la vista de **Listado** (Se regula desde la vista de **Listado**)
5. Una vez cargados los datos se tendrá acceso a las vistas de **Listado** y **Estadísticas**. La aplicación automáticamente redirige al usuario a la página de **Listado**
6. Si el usuario desea cambiar la hoja actual o el fichero, debe regresar al **Home** del usuario y realizar los pasos nuevamente.

### Vista _Listado_
En esta vista se visualizará el contenido del fichero con el que se está trabajando (paginado).

![Listado](https://user-images.githubusercontent.com/11047149/59570858-5812b700-906c-11e9-9fe6-d88282db84d3.png)

* Se tendrá acceso a la clave del usuario
* Se podrá aplicar la operación de rotación de los caracteres individualmente a cada clave.
* Se podrá cambiar la cantidad de elementos a mostrar por página

### Vista _Estadísticas_
Se visualizará las estadísticas de las notas de los estudiantes

![Estadísticas](https://user-images.githubusercontent.com/11047149/59570862-5b0da780-906c-11e9-98dd-915e4c37b79c.png)

* Mayor y menor calificación, además del promedio de notas
* Tabla con las frecuencias de las notas

### Clima
* La aplicación posee información del clima mostrada en la sessión inmediata inferior al nav bar

![Clima](https://user-images.githubusercontent.com/11047149/59570959-7dec8b80-906d-11e9-9cd4-3a7038e03b31.png)