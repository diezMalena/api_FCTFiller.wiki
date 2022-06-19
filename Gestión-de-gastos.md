**DE MOMENTO, SÓLO ANEXOS V Y VII**

**REUBICAR CUANDO SE INCLUYA EL RESTO DE DOCUMENTACIÓN**

### Confirmación de gastos - Anexo V
Una vez el alumno haya insertado sus gastos en el sistema, puede confirmarlos y generar el [Anexo V](https://github.com/diezMalena/api_FCTFiller/files/8935826/Anexo5.docx). Tras esto, puede subir el documento firmado en formato `.pdf`. Estas funcionalidades están sólo disponibles si el alumno tiene gastos superiores a 0€:

```html
<button (click)="confirmarGastos()" [disabled]="gasto?.total_gastos == 0 ? true : null">
```

El proceso que sigue la confirmación de gastos es el siguiente:
1. En `GestionGastosAlumnoComponent`, el método asíncrono `confirmarGastos()`, previa confirmación por parte del usuario, se subscribe al método `confirmarGastos` del servicio `GestionGastosService`, pasándole un objeto `Gasto` con los gastos del alumno. En caso de que haya ido bien, se invoca un diálogo de confirmación para preguntarle al usuario si quiere descargar el anexo generado; si no, se muestra un `toastr` en el que se pide al usuario que vuelva a intentarlo más tarde. La gestión de la descarga se hace mediante el método `descargarAnexoRuta` del servicio `CrudAnexoService`, que hace una petición `POST` al servidor con una ruta en el cuerpo de la petición, y devuelve un `Observable` con la señal de descarga.
2. En `GestionGastosService`, el método `confirmarGastos(gasto: Gasto)` hace una petición `POST` al servidor mediante la ruta `/confirmar_gastos`, enviándole el objeto de gastos y devolviendo un `Observable` con la respuesta del servidor, que contiene la ruta del anexo.
3. En el `ControladorAlumno` de la API se llama a la función `confirmarGastos(Request $req)`. Podemos dividir este paso en varias partes:
    1. Se actualiza el total de gastos en la tabla `gastos`, utilizando como filtros el DNI del alumno y el curso académico incluidos en el objeto de gastos recibido del cliente.
    2. Se recolectan de la BBDD todos los objetos necesarios para rellenar el Anexo V:
        * `Alumno`, a través de su DNI
        * `Fct`, a través del DNI del alumno y el curso académico
        * `CentroEstudios`, a través de la tabla `matricula`, mediante el DNI del alumno y el curso académico
        * Director (`Profesor`), a través del código del centro de estudios.
        * `Grupo`, a través del código de grupo de la matrícula del alumno
        * `FamiliaProfesional`, a través del grupo
        * Tutor (`Profesor`), a través de la tabla `tutorias`, mediante el grupo y el curso académico
        * `Empresa`, mediante `Fct`
    3. Tras convertir estos modelos en un solo array (ver [Model to array](https://github.com/diezMalena/api_FCTFiller/wiki/3.4.1.-Parametrizaci%C3%B3n-de-plantillas-de-anexos#set-de-funciones-modeltoarray)), se rellena el documento, se crea en la ruta para el alumno y se copia en el directorio de su tutor. Tras esto, se eliminan los registros de la tabla `anexos` que puedan referenciar a esos archivos y se vuelven a crear (uno para el alumno y otro para el profesor).
    4. Finalmente, se envía una respuesta JSON: 200 si ha ido todo bien, junto con la ruta del anexo; 400, si ha habido un error relacionado con la BBDD; o 500, si se trata de otro error del servidor.

El proceso que sigue la subida del anexo firmado es el siguiente:
1. En el componente, el método `subirAnexoV(event: any)` construye un objeto con el DNI del alumno, el curso académico y el archivo en Base64. Este objeto se lo pasa al método homónimo del servicio `FileUploadService`, al cual se subscribe. Dentro de la subscripción, únicamente se invoca un `toastr` informando del éxito o del error de la operación.
2. En `FileUploadService`, el método `subirAnexoV(datos: object)` hace una petición `POST` al servidor mediante la ruta `/firmar_anexo_v`, enviándole los datos en formato JSON y devolviendo un `Observable` con la respuesta del servidor.
3. En la API, se llama al método `subirAnexoV(Request $req)`, del controlador de alumnos. En este método sólo se hacen dos cosas: guardar el fichero en las rutas del alumno y de su tutor (`Auxiliar::guardarFichero`); y actualizar los registros correspondientes en la tabla de `anexos`, para que se cambie el `.docx` por `.pdf` en las rutas y aparezcan como firmados por el alumno. Finralmente, se envía la respuesta JSON con los códigos de estado típicos: 200, 400 o 500.

### Confirmación de trayectos - Anexo VII
Una vez los alumnos de un grupo hayan confirmado sus gastos de transporte privado, el tutor puede confirmar los trayectos que han realizado y subir el documento firmado por el director ([Anexo VII](https://github.com/diezMalena/api_FCTFiller/files/8935827/Anexo7.docx)).

La confirmación de trayectos sigue el siguiente proceso:
1. En `GestionGastosProfesorComponent`, el método asíncrono `confirmarTrayectos()`, previa confirmación por parte del usuario, se subscribe al método `confirmarTrayectos` del servicio `GestionGastosService`, pasándole un objeto `Gasto[]` con los gastos de los alumnos que tienen algún día de transporte privado computado. El resto del proceso es igual que en la confirmación de gastos
2. En `GestionGastosService`, el método `confirmarTrayectos(gastos: Gasto[])` hace una petición `POST` al servidor mediante la ruta `/confirmar_trayectos`, enviándole el vector de gastos y devolviendo un `Observable` con la respuesta del servidor, que contiene la ruta del anexo generado.
3. En el `ControladorTutorFCT` de la API se llama a la función `confirmarTrayectos(Request $req)`. El Anexo VII se conforma de una parte con datos generales (la cabecera y la firma) y otra con una tabla de 12 filas para los alumnos. Podemos dividir este paso en varias partes:
    1. Extracción de las variables generales para el documento: tutor (`Profesor`), centro (`CentroEstudios`), curso (`AuxCursoAcademico`), `Grupo`, `FamiliaProfesional` y director (`Profesor`). Estos datos, junto con los de la fecha, se establecen en el documento y se da paso a la siguiente parte.
    2. Recorrido del vector de gastos para el relleno de la tabla. 
        * Si en la posición del vector hay datos. Sólo se deben extraer los datos de la empresa (a través de la tabla `fct` y mediante el DNI del alumno y el curso académico) y calcular los campos de distancia diaria (`calcularSumaKMVehiculoPrivado`) y total de Kms.
        * Si no hay datos en la posición del vector, se establecen los datos como '-'.
    3. Se guarda el documento en el subdirectorio del Anexo VII del tutor y se crea un registro nuevo en la tabla `anexos` (previa eliminación por si ya hubiera otro con el mismo grupo).
    4. Se envía una response JSON con la ruta del anexo si todo ha salido bien y con los códigos de estado típicos.

La subida del documento firmado sigue un proceso muy similar al del Anexo V:
1. En el componente, el método `subirAnexoVII(event: any)` construye un objeto con el curso académico del primer alumno del vector (todos tendrán el mismo) y el archivo en Base64. Este objeto se lo pasa al método homónimo del servicio `FileUploadService`, al cual se subscribe. Dentro de la subscripción, únicamente se invoca un `toastr` informando del éxito o del error de la operación.
2. En `FileUploadService`, el método `subirAnexoVII(datos: object)` hace una petición `POST` al servidor mediante la ruta `/firmar_anexo_vii`, enviándole los datos en formato JSON y devolviendo un `Observable` con la respuesta del servidor.
3. En la API, se llama al método `subirAnexoVII(Request $req)`, del controlador de tutores. El proceso es el mismo que la subida del Anexo V.
