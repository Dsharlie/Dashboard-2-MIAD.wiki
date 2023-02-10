A continuación se presentan los pasos que se deben llevar a cabo para actualizar el dashboard y la base de datos:

**1. Extraer la base de datos**
 
Actualizada desde “Ask A Manager Salary Survey 2021” de AskAManager.org en el siguiente link [Base de datos en drive](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792)

**2. Limpiar los campos de “País donde trabaja” y “Ciudan donde trabaja”**

2.1. Para estos campos se trabajo directamente en el modelado de datos de lookerstudio, se dirigen a la parte de **Recursos** - luego **Gestionar las bases de datos añadidas** -  dar click en la base a **Editar**

En esta parte se puede editar y describir las variables.

Para este casos se debe cambiar el tipo de dato en ciudad y pais por datos geográficos, al quedar cambiados saldra una imagen del mundo que significa que ya quedo cambiado.

2.2. Para el campo de Estado en EEUU donde trabaja se hace un modelado un poco mas extenso, para este caso se uso un **script** como el siguiente

`CASE
WHEN TRIM(LOWER(País - Sucio)) IN ( "u.s.", "united states", "us", "america", "the united states", "the us", "u. s", "u. s.", "u.a.", "u.s", "u.s.", "u.s>", "u.sa", "ua", "u.s.a.", "usa", "u.s.a", "uxz", "united y", "united statss", "uniteed states", "usa (company is based in a us territory, i work remote)", "usa-- virgin islands", "usa, but for foreign gov't", "uniited states", "unite states", "united states", "united states of america", "unites states", "usa tomorrow", "unitef stated", "united states of american", "united stares", "united state", "united state of america", "united stated", "united stateds", "united states is america", "unitedstates" ) THEN "USA"
WHEN TRIM(LOWER(País - Sucio)) IN ( "united kingdom", "uk" ) THEN "UK"
ELSE TRIM(País - Sucio)
END`

* Para poner el script se debe añadir un nuevo campo, se le da un nuevo nombre en este caso **Estado en EEUU donde trabaja 2** , luego se copia y se pega el script verificando que quede bien redactado y con los campos de referencia correctos, finalmente se guardan los cambios, se cambia el tipo de dato por geo-ciudad y se oculta del modelo el campo que se acaba de mejorar.

2.3. Los campos geográficos quedaran correctamente modelados

**3. Calcular y modelar los campos de ingresos salariales**

Para poder calcular los datos numericos en monedas, se debe entender que los datos no son homogeneos de acuerdo a sus diferentes tipos de monedas, para ello se deben cambiar con un sript de la siguiente manera:

3.1. usar el siguiente **script** para el campo **Salario Anual en COP"

`CASE
  WHEN Tipo de moneda = "USD" THEN Salario anual * 3956.54
  WHEN Tipo de moneda = "CAD" THEN Salario anual * 3101.64
  WHEN Tipo de moneda = "GBP" THEN Salario anual * 5356.28
  WHEN Tipo de moneda = "EUR" THEN Salario anual * 4529.90
  WHEN Tipo de moneda = "AUD/NZD" THEN Salario anual * 2797.49
  WHEN Tipo de moneda = "CHF" THEN Salario anual * 4529.90
  WHEN Tipo de moneda = "SEK" THEN Salario anual * 447.63
  WHEN Tipo de moneda = "JPY" THEN Salario anual * 36.12
  WHEN Tipo de moneda = "ZAR" THEN Salario anual * 269.48
  WHEN Tipo de moneda = "HKD" THEN Salario anual * 602.29
  WHEN Tipo de moneda = "Other" AND Otra moneda = "USD" THEN Salario anual * 3956.54
  ELSE Salario anual
  END`

* Para poner el script se debe añadir un nuevo campo, se le da un nuevo nombre en este caso **Salario Anual en COP** , luego se copia y se pega el script verificando que quede bien redactado y con los campos de referencia correctos, finalmente se guardan los cambios, se cambia el tipo de dato por Moneda COP.

3.2. Usar el siguiente **script** para el campo **Compensaciones en COP**"

`CASE
  WHEN Tipo de moneda = "USD" THEN Compensaciones * 3956.54
  WHEN Tipo de moneda = "CAD" THEN Compensaciones * 3101.64
  WHEN Tipo de moneda = "GBP" THEN Compensaciones * 5356.28
  WHEN Tipo de moneda = "EUR" THEN Compensaciones * 4529.90
  WHEN Tipo de moneda = "AUD/NZD" THEN Compensaciones * 2797.49
  WHEN Tipo de moneda = "CHF" THEN Compensaciones * 4529.90
  WHEN Tipo de moneda = "SEK" THEN Compensaciones * 447.63
  WHEN Tipo de moneda = "JPY" THEN Compensaciones * 36.12
  WHEN Tipo de moneda = "ZAR" THEN Compensaciones * 269.48
  WHEN Tipo de moneda = "HKD" THEN Compensaciones * 602.29
  ELSE Compensaciones
  END`

* Para poner el script se debe añadir un nuevo campo, se le da un nuevo nombre en este caso **Compensaciones en COP** , luego se copia y se pega el script verificando que quede bien redactado y con los campos de referencia correctos, finalmente se guardan los cambios, se cambia el tipo de dato por Moneda COP.

**4. Para crear un campo adicional que nos de los ingresos totales se debe hacer lo siguiente**

4.1. Crear un campo nuevo y usar el siguiente **script**

`SUM(Salarion anual en COP+Compensaciones en COP)`

4.2.  Nombrar el campo **Ingresos totales en COP**" finalmente se guardan los cambios, se cambia el tipo de dato por Moneda COP.

**5. Cambiar los demas tipos de variables**

Para los demas campos que no correspondan al formato cargado desde que se sube la base de datos se debe cambiar el tipo y dar una descripción para entender mejor el campo de la siguiente manera:

<img width="443" alt="tabla 3" src="https://user-images.githubusercontent.com/124895740/217968604-9b1be04b-8d04-4edd-8e0b-0c0712a80dea.png">

