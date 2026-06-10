# Plan de Testing — QA Workflow DevSecOps

## 1. Información General

| Campo | Detalle |
|-------|---------|
| **Proyecto** | QA Workflow - DevSecOps |
| **Versión** | 1.0 |
| **Fecha** | Junio 2026 |
| **Responsable** | Yulisa Calo |
| **Herramientas** | TuleApp, Cypress, Jenkins, Docker |

---

## 2. Objetivo

Verificar el correcto funcionamiento del pipeline DevSecOps y los módulos de autenticación de la aplicación, asegurando que los escaneos de seguridad y los tests E2E se ejecuten correctamente en cada ciclo de integración continua.

---

## 3. Alcance

**Incluido:**
- Módulo de autenticación (login, logout)
- Pipeline Jenkins (8 etapas)
- Escaneos de seguridad (SCA, SAST, Trivy, ZAP)
- Imagen Docker de la aplicación

**Excluido:**
- Módulos de administración
- Integraciones externas

---

## 4. Tipos de Prueba

| Tipo | Herramienta | Responsable |
|------|-------------|-------------|
| E2E | Cypress | Yulisa Calo |
| SAST | Bandit | Jenkins |
| SCA | Safety | Jenkins |
| Image Scan | Trivy | Jenkins |
| DAST | OWASP ZAP | Jenkins |

---

## 5. Casos de Prueba

| ID | Título | Tipo | Estado |
|----|--------|------|--------|
| TC-001 | Verificar login exitoso | E2E | ✅ Pass |
| TC-002 | Verificar login con credenciales inválidas | E2E | ✅ Pass |
| TC-003 | Verificar cierre de sesión | E2E | ✅ Pass |
| TC-004 | Pipeline completo sin errores críticos | CI/CD | ✅ Pass |
| TC-005 | Trivy sin vulnerabilidades CRITICAL bloqueantes | Security | ✅ Pass |
| TC-006 | ZAP sin alertas HIGH bloqueantes | Security | ✅ Pass |

---

## 6. Gestión de Bugs

| ID | Título | Severidad | Estado |
|----|--------|-----------|--------|
| BUG-001 | Login falla con credenciales válidas | High | Open |
| BUG-002 | Timeout en carga del dashboard | Medium | Open |

---

## 7. Criterios de Aceptación

- 100% de test cases E2E ejecutados
- 0 vulnerabilidades CRITICAL bloqueantes en Trivy
- Security Gate aprobado en Jenkins
- Pipeline ejecutado exitosamente de extremo a extremo

---

## 8. Trazabilidad

| Requisito | Test Case | Bug Relacionado |
|-----------|-----------|-----------------|
| Login funcional | TC-001, TC-002 | BUG-001 |
| Logout funcional | TC-003 | — |
| Pipeline seguro | TC-004, TC-005, TC-006 | — |
