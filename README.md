# Práctica 1 - Ciclo básico DevOps con GitHub Actions
Alejandro García 

**Repositorio URL:** https://github.com/ftgzm9knrd-ship-it/devops-robot-demo

**Ejecución en GitHub Actions:**  https://github.com/ftgzm9knrd-ship-it/devops-robot-demo/actions/workflows/ci.yml


## Descripción
Este proyecto implementa un módulo básico de toma de decisiones para un robot móvil. El módulo recibe mediciones de distancia procedentes de un sensor y determina si el robot puede avanzar en función de un umbral.

El objetivo al finalizar la práctica:
1. Gestionar cambios con Issues, ramas y Pull Requests.
2. Implementar integración continua con GitHub Actions.
3. Interpretar una ejecución fallida y corregir el código. 
4. Generar un artefacto versionado tras superar las pruebas.
5. Distinguir CI, Continuous Delivery y Continuous Deployment.

```
devops-robot-demo/
├── robot.py
├── test_robot.py
├── requirements.txt
├── README.md
├── AI_USAGE.md
├── .gitignore
└── .github/
    └── workflows/
        ├── ci.yml
        └── release.yml
```

## Fase 1 - Crear el repositorio
**¿Qué ocurre exactamente en el valor límite de 0.5 metros?**
Cuando la distancia es exactamente de 0.5 metros, la función devuelve False, indicando que el robot debe detenerse. Esto ocurre porque la condición utiliza el operador >, que exige que la distancia sea estrictamente superior a 0.5. Si se usara >=, el robot podría avanzar cuando la distancia fuera exactamente de 0.5. 


## Fase 2 - Integración continua
**¿Qué evento dispara el pipeline?**
El pipeline se ejecuta automáticamente cuando se realiza un push al branch main o cuando se abre o actualiza un Pull Request dirigido a main. Esto permite verificar que los cambios no introducen errores antes de incorporarlos al branch principal.

**¿Qué ocurriría si se modifica el código sin ejecutar las pruebas localmente?**
GitHub ejecuta automáticamente las pruebas definidas en el workflow mediante Actions. Si alguna de las pruebas falla, la ejecución aparecerá como fallida.
Esto nos permite detectar errores incluso si no se ejecutaron las pruebas de forma local.


**Evidencias correspondientes**

* **Continuous Integration**
![1_ContinuousIntegration](images/1_ContinuousIntegration.png)


* **Workflow log**
![2_WorkflowLog](images/2_WorkflowLog.png)


* **Run Tests**
![3_RunTests](images/3_RunTests.png)


## Fase 3 - Provocar un fallo, reparar y revisar

Se modificó el programa robot.py y se creó un nuevo branch. Se abrió un Pull Request hacia el main y este falló.
**¿Qué ocurre cuando se introduce un cambio que provoca que fallen las pruebas?**
GitHub Actions ejecuta automáticamente el pipeline al abrir o actualizar un Pull Request. En este caso, al modificar el umbral de 0.5 a 0.1, dos pruebas fallaron (test_unsafe_distance y test_boundary_distance). El workflow detectó el error y marcó la ejecución como fallida.

**¿Por qué no modificar las pruebas para ocultar el error?**
Porque las pruebas representan el comportamiento esperado del programa. Modificarlas únicamente para conseguir que pasen ocultaría el error en lugar de solucionarlo. Lo correcto es corregir la implementación para que cumpla las pruebas establecidas.

**Evidencias del error en el Pull Request**

* **Pull Request después de la corrección**
![1_error_pull_request](images/1_error_pull_request.png)


* **Continuous Integration**
![2_error_continuousintegration_pull_request](images/2_error_continuousintegration_pull_request.png)


* **Workflow log**
![3_error_WorkflowLog_pull_request](images/3_error_WorkflowLog_pull_request.png)


* **Run Tests**
![4_error_run_tests_pull_request](images/4_error_run_tests_pull_request.png)



**Evidencias después de reparar el error en el Pull Request**

* **Error en pull request**
![1_pull_request](images/1_pull_request.png)


* **Continuous Integration**
![2_ContinuousIntegration_pull_request](images/2_ContinuousIntegration_pull_request.png)


* **Workflow log**
![3_Workflowlog_pull_request](images/3_Workflowlog_pull_request.png)


* **Run Tests**
![4_Run_tests_pull_request](images/4_Run_tests_pull_request.png)


## Fase 4 - Entrega automatizada

Después de haber realizado las acciones necesarias indicadas en la documentos se detectó lo siguiente:
1. El workflow se activa cuando se publica una etiqueta Git cuyo nombre comienza por v, por ejemplo, v1.0.0. Esto permite identificar versiones concretas del proyecto y generar automáticamente sus artefactos.
2. La Integración Continua comprueba automáticamente que los cambios en el código no introduzcan errores mediante la ejecución de pruebas. Continuous Delivery amplía este proceso al validar una versión del proyecto y generar un paquete descargable que puede utilizarse para su distribución.
3. El archivo robot-demo.tar.gz contiene los archivos robot.py y README.md, previamente copiados a la carpeta dist.

**¿Por qué una etiqueta de versión no equivale a desplegar en producción?**
Una etiqueta de versión no equivale a desplegar en producción porque únicamente identifica una versión específica del código, mientras que el despliegue implica instalar o publicar esa versión en un entorno real para que pueda ser utilizada por los usuarios. En esta práctica, la etiqueta v1.0.0 activa el workflow de Continuous Delivery, que valida el código y genera un paquete descargable, pero no lo instala ni lo ejecuta en un entorno de producción.


**Evidencias**

* **Continuous Integration**
![1_version_ContinuousIntegration](images/1_version_ContinuousIntegration.png)


* **Workflow log**
![2_version_workflow_1](images/2_version_workflow_1.png)
![2_version_workflow_2](images/2_version_workflow_2.png)


* **Run Tests**
![3_version_runtests](images/3_version_runtests.png)


* **Se generó un comprimido que al descargarlo contenía dos archivos:**

![robot-demo](images/robot-demo.png)


## Fase 5 - Reflexión

**1. ¿Qué ventajas ofrece ejecutar las pruebas mediante CI frente a ejecutarlas únicamente de forma local?**
CI no solamente sirve cuando olvidamos ejecutar las pruebas localmente. Su ventaja es que automatiza las comprobaciones en un entorno común, independientemente de que cada desarrollador las haya ejecutado en su equipo.

**2. ¿Qué ocurre cuando un Pull Request contiene cambios que hacen fallar las pruebas?**
Un Pull Request con pruebas fallidas no necesariamente bloquea el merge por sí solo. En nuestro caso, la regla de protección de main es la que impide integrarlo mientras el check test no pase.

**3. ¿Por qué es importante proteger la rama main y exigir que el check test pase antes de permitir un merge?**
Nos funciona como una medida preventiva para evitar ingresar código no testeado en la rama principal.

**4. ¿Cuál es la diferencia entre CI, Continuous Delivery y Continuous Deployment?**
• Continuous Integration (CI): integra cambios frecuentemente y ejecuta comprobaciones automatizadas, como pruebas unitarias, para detectar errores cuanto antes.
• Continuous Delivery: mantiene el software en condiciones de ser publicado y genera versiones preparadas para su distribución. El paso a producción puede requerir aprobación manual.
• Continuous Deployment: automatiza también el despliegue en producción cuando todos los controles del pipeline se superan, sin necesitar una aprobación manual.

**5. ¿Consideras que cuatro pruebas unitarias son suficientes para desplegar un robot real? ¿Qué otras comprobaciones añadirías?**
No, considero que cuatro pruebas unitarias no son suficientes para desplegar un robot real, ya que únicamente comprueban algunos comportamientos específicos del programa, pero no garantizan que todo el sistema funcione correctamente en condiciones reales.

Añadiría pruebas de integración para comprobar la comunicación entre los sensores, el software y los motores; pruebas de funcionamiento con diferentes distancias y condiciones ambientales; pruebas de seguridad para verificar que el robot se detenga ante obstáculos o situaciones inesperadas; y pruebas de rendimiento y resistencia para comprobar su comportamiento durante periodos prolongados de funcionamiento.

También utilizaría simulaciones antes de realizar pruebas físicas, para reducir riesgos y detectar posibles fallos sin poner en peligro a personas o equipos.


## Fase 6 - Complemento de seguridad
## pip-audit

Como mejora adicional del pipeline de integración continua, se incorporó pip-audit, una herramienta que permite identificar vulnerabilidades de seguridad conocidas en las dependencias de Python del proyecto.

Primero se realizó una auditoría local mediante el comando pip-audit -r requirements.txt. El resultado fue No known vulnerabilities found, por lo que no se identificaron vulnerabilidades conocidas en las dependencias analizadas.

Posteriormente, se integró esta comprobación en el workflow ci.yml de GitHub Actions, de manera que la auditoría se ejecuta automáticamente junto con las pruebas unitarias.


**Evidencias**

* **Auditoría local de dependencias.**
![1_PipAuditLocal](images/1_PipAuditLocal.png)


* **Ejecución satisfactoria de pip-audit en GitHub Actions.**
![2_PipAuditGitHubActions](images/2_PipAuditGitHubActions.png)


* **Registro del paso de auditoría dentro del pipeline.**
![3_PipAuditLog](images/3_PipAuditLog.png)


* **Commit con la incorporación de la comprobación de seguridad.**
![4_PipAuditCommit](images/4_PipAuditCommit.png)


## GitHub CodeQL

Como mejora adicional del proyecto, se habilitó GitHub CodeQL para realizar análisis estático del código fuente e identificar posibles vulnerabilidades y patrones de programación inseguros.

Se utilizó la configuración predeterminada (Default setup) de GitHub, que permite automatizar el análisis sin necesidad de crear o mantener manualmente un workflow adicional.

Se configuró el análisis para el lenguaje Python. Tras revisar el apartado de Code Scanning, no se encontraron alertas de seguridad.


**Evidencias**

* **Activación CodeQL**
![1_CodeQLActivation](images/1_CodeQLActivation.png)


* **CodeQL Workflow**
![2_CodeQLWorflow](images/2_CodeQLWorflow.png)


* **CodeQL Summary**
![3_CodeQLSummary](images/3_CodeQLSummary.png)


## ¿Qué controles añadirías antes de autorizar un despliegue real en un robot móvil?
Antes de autorizar el despliegue real de un robot móvil, las pruebas unitarias y el análisis estático no bastan; es necesario incorporar validación de sensores y detección de obstáculos, pruebas de simulación en escenarios críticos y mecanismos de seguridad física. 

En definitiva, garantizar un despliegue seguro exige integrar pruebas de software y seguridad física, ya que en un robot móvil un fallo no solo interrumpe un servicio, sino que puede provocar daños materiales o poner en riesgo a las personas.


## Diagrama del flujo de trabajo

```mermaid
flowchart TD
    A["Repositorio en GitHub"]
    A --> B["Crear rama feature/obstacle-detection"]
    B --> C["Desarrollar mejora"]
    C --> D["Subir cambios (Push)"]
    D --> E["Crear Pull Request hacia main"]
    E --> F["GitHub Actions - CI"]
    F --> G["Auditoría de dependencias (pip-audit)"]
    G --> H["Pruebas unitarias (pytest)"]
    H --> I{"¿Todas las comprobaciones pasan?"}
    I -->|No| J["Corregir errores"]
    J --> D
    I -->|Sí| K["Merge en main"]
    K --> L["Crear etiqueta v1.0.0"]
    L --> M["GitHub Actions - CD"]
    M --> N["Validar el proyecto"]
    N --> O["Generar artefacto robot-demo.tar.gz"]

    A -.-> P["CodeQL"]
    P -.-> Q["Análisis estático del código"]
```

### Descripción del proceso

1. **Control de versiones:** se utilizó Git para gestionar los cambios del proyecto y GitHub para alojar el repositorio.
2. **Desarrollo mediante ramas:** se creó la rama `feature/obstacle-detection` para implementar y probar una mejora sin modificar directamente `main`.
3. **Integración continua (CI):** al abrir o actualizar un Pull Request hacia `main`, GitHub Actions ejecutó la auditoría de dependencias mediante `pip-audit` y las pruebas unitarias con `pytest`.
4. **Revisión e integración:** después de corregir los errores detectados y obtener resultados satisfactorios, se integraron los cambios en `main` mediante un Pull Request.
5. **Seguridad:** se incorporó CodeQL para realizar análisis estático del código fuente y detectar posibles problemas de seguridad.
6. **Entrega continua (CD):** se creó la etiqueta `v1.0.0`, que activó el workflow de entrega. Este validó el proyecto y generó el artefacto `robot-demo.tar.gz`.

Este flujo permite automatizar comprobaciones de calidad y seguridad, mantener un historial de cambios y generar una versión empaquetada del proyecto.