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
**1. ¿Qué ocurre exactamente en el valor límite de 0.5 metros?**
Cuando la distancia es exactamente de 0.5 metros, la función devuelve False, indicando que el robot debe detenerse. Esto ocurre porque la condición utiliza el operador >, que exige que la distancia sea estrictamente superior a 0.5. Si se usara >=, el robot podría avanzar cuando la distancia fuera exactamente de 0.5. 


