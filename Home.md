## Ejercicio práctico
Realizado con Asp.Net Core 2.1 (MVC)

Esta aplicación puede ser cargada con el IDE Visual Studio o con IIS Express.
* StartUp Project: Alumno.Presentation

### Pasos para la inicialización de los datos
1. Cuando el usuario inicie la aplicación le aparecerá un input para que teclea la dirección en disco del fichero con el que se desea trabajar. Posteriormente presiona el botón, el cual enviará al servidor dicha dirección.
2. Cuando el servidor adquiere la dirección lee el fichero en busca de las hojas que este posea.
3. Si el fichero era correcto la aplicación le muestra al usuario un modal para que seleccione la hoja del excel en la que este trabajará.
4. Cuando la información llega al servidor, el primer paso que se realiza es realizar un calculo de las estadísticas necesarias para las vistas de la aplicación y se carga solamente 5 estudiantes en memoria para la vista de **Listado** (Se regula desde la vista de **Listado**)
5. Una vez cargado los datos se tendrá acceso a las vistas de **Listado** y **Estadísticas**. Si el usuario desea cambiar la hoja actual o el fichero, debe regresar al **Home** del usuario y realizar los pasos nuevamente.

### Vista _Listado_
En esta vista se visualizará el contenido del fichero con el que se está trabajando (paginado).
* Se tendrá acceso a la clave del usuario
* Se podrá aplicar la operación de rotación de los caracteres individualmente a cada clave.
* Se podrá cambiar la cantidad de elementos a mostrar por página

### Vista _Estadísticas_
Se visualizará las estadísticas de la aplicación
* Mejor y menor calificación además del promedio de notas
* Tabla con las frecuencias de las notas

### Clima
* La aplicación posee información del clima mostrada en la sessión inmediata inferior al nav bar

