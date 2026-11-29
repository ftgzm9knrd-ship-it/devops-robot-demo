# Práctica 1 - Ciclo básico DevOps con GitHub Actions
Alejandro García 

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
El pipeline se ejecuta automáticamente cuando se hace un push o se realiza un push al branch main. Esto permite verificar que los cambios no introducen errores antes de incorporarlos al branch principal.

**¿Qué ocurriría si se modifica el código sin ejecutar las pruebas localmente?**
GitHub ejecuta automáticamente las pruebas definidas en el workflow mediante Actions. Si alguna de las pruebas falla, la ejecución aparecerá como fallida.
Esto nos permite detectar errores incluso si no se ejecutaron las pruebas de forma local.

**Ejecución en GitHub Actions:** 
https://github.com/ftgzm9knrd-ship-it/devops-robot-demo/actions/workflows/ci.yml

**Evidencias correspondientes**

Continuous Integration
![1_ContinuousIntegration](images/1_ContinuousIntegration.png)


Workflow log
![2_WorkflowLog](images/2_WorkflowLog.png)


Run Tests
![3_RunTests](images/3_RunTests.png)


## Fase 3 - Provocar un fallo, reparar y revisar

Se modificó el programa robot.py y se creó un nuevo branch. Se abrió un Pull Request hacia el main y este falló.
**¿Qué ocurre cuando se introduce un cambio que provoca que fallen las pruebas?**
GitHub Actions ejecuta automáticamente el pipeline al abrir o actualizar un Pull Request. En este caso, al modificar el umbral de 0.5 a 0.1, dos pruebas fallaron (test_unsafe_distance y test_boundary_distance). El workflow detectó el error y marcó la ejecución como fallida.

**¿Por qué no modificar las pruebas para ocultar el error?**
Porque las pruebas representan el comportamiento esperado del programa. Modificarlas únicamente para conseguir que pasen ocultaría el error en lugar de solucionarlo. Lo correcto es corregir la implementación para que cumpla las pruebas establecidas.

**Evidencias del error en el Pull Request**

Error en pull request
![1_error_pull_request](images/1_error_pull_request.png)

Continuous Integration
![2_error_continuousintegration_pull_request](images/2_error_continuousintegration_pull_request.png)


Workflow log
![3_error_WorkflowLog_pull_request](images/3_error_WorkflowLog_pull_request.png)


Run Tests
![4_error_run_tests_pull_request](images/4_error_run_tests_pull_request.png)



**Evidencias después de reparar el error en el Pull Request**

Error en pull request
![1_pull_request](images/1_pull_request.png)


Continuous Integration
![2_ContinuousIntegration_pull_request](images/2_ContinuousIntegration_pull_request.png)


Workflow log
![3_Workflowlog_pull_request](images/3_Workflowlog_pull_request.png)


Run Tests
![4_Run_tests_pull_request](images/4_Run_tests_pull_request.png)


## Fase 4 - Entrega automatizada
