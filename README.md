# TuleApp QA Workflow

![TuleApp](https://img.shields.io/badge/TuleApp-F96E32?style=for-the-badge&logo=target&logoColor=white)
![QA](https://img.shields.io/badge/QA-Testing-green?style=for-the-badge)
![DevSecOps](https://img.shields.io/badge/DevSecOps-Pipeline-blue?style=for-the-badge)
![Cypress](https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&logo=cypress&logoColor=white)

Documentación del flujo de gestión QA para el proyecto DevSecOps, gestionado en TuleApp. Incluye plan de testing, plantillas de bug report, test cases y trazabilidad de requisitos.

---

## Board en TuleApp

![Board TuleApp](screenshots/board.png)

---

## Estructura del Repositorio

```
tuleapp-qa-workflow/
├── screenshots/
│   ├── board.png
│   ├── bugs.png
│   └── tasks.png
├── bug-report-template.md
├── test-case-template.md
├── test-plan.md
└── README.md
```

---

## Documentos

| Documento | Descripción |
|-----------|-------------|
| [Plan de Testing](test-plan.md) | Objetivo, alcance, tipos de prueba y criterios de aceptación |
| [Template Bug Report](bug-report-template.md) | Plantilla estándar para reportar bugs con ejemplos reales |
| [Template Test Case](test-case-template.md) | Plantilla estándar para casos de prueba con ejemplos reales |

---

## Resumen de Testing

| Tipo | Herramienta | Estado |
|------|-------------|--------|
| E2E | Cypress | ✅ 3 tests passing |
| SAST | Bandit | ✅ Sin issues críticos |
| SCA | Safety | ✅ Dependencias revisadas |
| Image Scan | Trivy | ✅ Reporte generado |
| DAST | OWASP ZAP | ✅ Análisis completado |

---

## Trazabilidad

Cada test case está vinculado a un requisito funcional y a los bugs reportados. Ver [test-plan.md](test-plan.md) para el detalle completo.

---

## Relación con otros repositorios

- Tests E2E automatizados: [cypress-e2e-suite](https://github.com/Yoselin-C/cypress-e2e-suite)
- Pipeline CI/CD: [jenkins-devsecops-pipeline](https://github.com/Yoselin-C/jenkins-devsecops-pipeline)

---

## Contacto

**Yulisa Calo**  
Systems Engineering Student — Universidad Mariano Gálvez de Guatemala  
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Yoselin-C)
