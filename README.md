# TEST Pruebas Integrales: Integración Continua en DevOps.

Repositorio donde alojaran las Pruebas Automatizadas a Realizarse en los Workflow de CI/CD.

La estructura para este Repositorio es la siguiente:

- **Rama(Branch)**: Se deberá crear una rama con el nombre en **Minúscula** del valor de la **Variable** de cada repositorio de proyecto tiene definida. Esta variable es **DEPLOYMENT_NAME**. Está información puede ser consultada al Jefe de Proyectos y/o algún Desarrollador. Ejemplo nombre de rama: 
  - **test/apibancario** 
  - **test/apirequestdolar**
  - **test/simpleweb**
<BR>

- **Directorio Proyecto**: Crear un directorio con el mismo nombre en **Minúscula** de la **Variable** de cada repositorio de proyecto tiene definida en su rama **test/[proyecto]**, esta variable es **DEPLOYMENT_NAME**. Esta información puede ser consultada al Jefe de Proyectos y/o algún Desarrollador. Ejemplo de nombre de directorio (El directorio debe crearse en minúscula):
  - **apibancario** 
  - **apirequestdolar**
  - **simpleweb**
<BR>

   **Otra alternativa, es copiar el Directorio template, que posee la estructura de trabajo, y renombre este directorio copiado al nombre del proyecto.**


En el directorio creado, deberá tener la siguiente estructura de directorios para las Pruebas Integradas en CI/CD.

```mermaid
flowchart TD
    integrated-testing@{ shape: bow-rect } --> javaselenium@{ shape: bow-rect }

    integrated-testing@{ shape: bow-rect } --> jmeter@{ shape: bow-rect }
	
    integrated-testing@{ shape: bow-rect } --> postman@{ shape: bow-rect }

    integrated-testing@{ shape: bow-rect } --> seleniumide@{ shape: bow-rect }

```
---
- **javaselenium**: Directorio que tendrá la o las pruebas automatizadas sobre los proyectos FrontEnd. El nombre del directorio siempre en minúscula.

```mermaid
flowchart TD
    integrated-testing@{ shape: bow-rect } --> javaselenium@{ shape: bow-rect }
    javaselenium                        --> resultjavaselenium[archivos]
    javaselenium                        --> srcjavaselenium[src]
    srcjavaselenium                     --> mainjavaselenium[main]
    srcjavaselenium                     --> testjavaselenium[test]
    resultjavaselenium                  --> datajavaselenium[data]
    resultjavaselenium                  --> docsjavaselenium[documentos]
    resultjavaselenium                  --> drivesjavaselenium[drivers]
    resultjavaselenium                  --> reportjavaselenium[reporte]
    resultjavaselenium                  --> screenjavaselenium[screenshots]
    screenjavaselenium                  --> evidenciajavaselenium[evidencia]
    screenjavaselenium                  --> failedjavaselenium[failed]
    screenjavaselenium                  --> passedjavaselenium[passed]
    screenjavaselenium                  --> sinregjavaselenium[sin_registro]
    javaselenium                        --> tagetjavaselenium[target]
    javaselenium                        --> testoutjavaselenium[test-output]

```
---
- **jmeter**: Directorio que tendrá la o las pruebas automatizadas con la herramienta JMeter. El nombre del directorio siempre en minúscula.

```mermaid
flowchart TD
    integrated-testing@{ shape: bow-rect } --> jmeter@{ shape: bow-rect }
    jmeter                              --> resultjmeter[resultado]
    resultjmeter                        --> reportjmeter@{ shape: paper-tape, label: "Resultado Test"}

    jmeter       --> testjmeter@{ shape: docs, label: "Script Test"} 
```
---
- **postman**: Directorio que tendrá la o las pruebas sobre los proyectos que contengan API's. El nombre del directorio siempre en minúscula.

```mermaid
flowchart TD
    integrated-testing@{ shape: bow-rect } --> postman@{ shape: bow-rect }
    postman                             --> resultpostman[resultado]
    resultpostman                       --> reportpostman@{ shape: paper-tape, label: "Resultado Test"}

    postman      --> testpostman@{ shape: docs, label: "Script Test"} 
```
---
- **seleniumide**: Directorio que tendrá la o las pruebas automatizadas sobre los proyectos FrontEnd. El nombre del directorio siempre en minúscula.

```mermaid
flowchart TD
    integrated-testing@{ shape: bow-rect } --> seleniumide@{ shape: bow-rect }
    seleniumide                         --> resultselenium[resultado]
    resultselenium                      --> reportselenium@{ shape: paper-tape, label: "Resultado Test"}

    seleniumide  --> testselenium@{ shape: docs, label: "Script Test"} 
```

---
Para aclarar la definición, damos como ejemplo:

- Para el proyecto **ApiArquitectura**, el valor de la variable **DEPLOYMENT_NAME** es: **ApiArquitectura**. Por lo cual, el directorio raíz del proyecto que se desea realizar el conjunto de pruebas automatizadas, deberá ser el nombre de esta variable. Dado que este nombre es referencial en los workflow de CI/CD.
- En este caso este proyecto ejemplo tiene prueba Integrales de Postman/Newman y JMeter.

La Estructura quedaría así:

```mermaid
flowchart TD
    apiarquitectura@{ shape: bow-rect } --> jmeter@{ shape: bow-rect }
    apiarquitectura@{ shape: bow-rect } --> postman@{ shape: bow-rect }
    jmeter                              --> resultjmeter[resultado]
    resultjmeter                        --> reportjmeter@{ shape: paper-tape, label: "Resultado Test"}
    jmeter       --> testjmeter@{ shape: docs, label: "Script Test"} 
    postman                             --> resultpostman[resultado]
    resultpostman                       --> reportpostman@{ shape: paper-tape, label: "Resultado Test"}
    postman      --> testpostman@{ shape: docs, label: "Script Test"} 
```
<BR>
<BR>

En el directorio **template** de este repositorio, hay un esquema representativo para cada directorio representativo de las pruebas integrales.

---
# QA-TEST: Ejecutando el Workflow.

Si se ha realizado el clonamiento del Branch (rama) **main** al Branch de trabajo, encontraras en el directorio **.git\workflow\\** un archivo denominado **run-testing.yml**, al cual, deberás parametrizar según la configuración de tu proyecto de Pruebas que ejecutaras.

Deberás adecuar a tu proyecto los siguientes parámetros:

```
    ...
    with:
      package-name:     "Branch_Name_Obligatorio"
      deployment-name:  "Branch_Name_Obligatorio"
      runjavaselenium:  false o true # Opcional
      runjmeter:        false o true # Opcional  
      runpostman:       false o true # Opcional
      runseleniumide:   false o true # Opcional
```
Si se omites alguno de los parámetros **run\***, el valor por defecto es **false**, que indicará que no ejecutaras pruebas de esa herramienta.

Por ejemplo:
```
    ...
    with:
      package-name:     "br_testing_simpleweb"
      deployment-name:  "br_testing_simpleweb"
      runjavaselenium:  true
      runjmeter:        true
```
Basado en el ejemplo anterior, solo ejecutaras las pruebas de **JavaSelenium** y **JMeter** para el proyecto (branch) **br_testing_simpleweb**.

### Como se ejecuta, post-configuración:
Una vez configurado y realizado el **git push** de tu Branch(rama), deberás ir a github del repositorio https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas, a la opción **Action** del menú de Github.
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action1.jpg)
<BR>

Una vez en esta opción (**Action**), se desplegará en el lado izquierdo los **Actions** disponibles para tu repositorio.
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action2.jpg)
<BR>

Deberá seleccionar o hacer Click en el Action **run-testing** y a su lado derecho de aparecerá un ComboBox llamado **Run workflow**.
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action3.jpg)
<BR>

Realizar Click en el ComboBox **Run workflow**, se desplegará 2 opciones:
- 1ero, la lista de **Branch** del repositorio **test-integracion-pruebas**.
- 2do, el botón **Run workflow**
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action4.jpg)
<BR>

De la lista de **Branch**(rama) deberá seleccionar el Brach que corresponda ejecutar o el nombre del proyecto que debería denominarse **test/\<Proyecto>**. Para el proyecto ejemplo anterior, se deberá seleccionar **test/br_testing_simpleweb**.
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action5.jpg)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action6.jpg)
<BR>

Una vez seleccionado, realizar un Click en el botón **Run Workflow**. Con esto se da comienzo a la Ejecución de las Pruebas del Branch seleccionado.
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action7.jpg)
<BR>

Para revisar la ejecución, deberás seleccionar nuevamente la opción **Action** del Menú.
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action1.jpg)
<BR>

Donde aparecerá la ejecución de tu Action para tu repositorio. Para el ejemplo anterior, sería para **test/br_testing_simpleweb**.
![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action8.jpg)
<BR>

Para revisar el log's de la ejecución, realizar Click en **run-testing** de la ejecución de tu Branch **test/br_testing_simpleweb**. También, podrás Cancelar la ejecución del Workflow, haciendo Click en el botón **Cancel workflow**, Se recomienda realizar esta acción 2 o 3 veces para cancelar la ejecución del workflow. 
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action9.jpg)
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action10.jpg)
<BR>

Si la ejecución es exitosa, independiente del resultado del Testing ejecutado, el workflow deberá estar OK (ticket en color verde). Cualquier situación, informar para su revisión por ticket.
<BR>

![](https://github.com/mario-fribla-gonzalez/wkf-test-integracion-pruebas/blob/main/.github/workflows/imagen/action11.jpg)
<BR>


---
Mario Fribla

***DevOps***
