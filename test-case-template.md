# Test Case Template

## Información General

| Campo | Detalle |
|-------|---------|
| **ID** | TC-XXX |
| **Fecha** | DD/MM/YYYY |
| **Creado por** | Yulisa Calo |
| **Proyecto** | QA Workflow - DevSecOps |
| **Módulo** | [Módulo a probar] |

## Descripción

**Título:** [Nombre descriptivo del test case]

**Objetivo:** [Qué se quiere verificar]

**Precondiciones:** [Qué debe estar listo antes de ejecutar]

**Estado:** Draft / Ready / Pass / Fail

---

## Pasos de Ejecución

| # | Paso | Datos de Entrada | Resultado Esperado | Resultado Actual | Estado |
|---|------|-----------------|-------------------|-----------------|--------|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

---

## Ejemplos Reales del Proyecto

### TC-001 — Verificar login exitoso
| Campo | Detalle |
|-------|---------|
| **Módulo** | Autenticación |
| **Precondición** | Usuario registrado en el sistema |
| **Estado** | ✅ Pass |

| # | Paso | Entrada | Esperado | Actual | Estado |
|---|------|---------|----------|--------|--------|
| 1 | Ir a /login | URL válida | Pantalla de login | Pantalla de login | ✅ |
| 2 | Ingresar credenciales | usuario/contraseña válidos | Campos aceptados | Campos aceptados | ✅ |
| 3 | Clic en Submit | — | Redirigir al dashboard | Redirigir al dashboard | ✅ |

### TC-002 — Verificar login con credenciales inválidas
| Campo | Detalle |
|-------|---------|
| **Módulo** | Autenticación |
| **Precondición** | Aplicación disponible |
| **Estado** | ✅ Pass |

| # | Paso | Entrada | Esperado | Actual | Estado |
|---|------|---------|----------|--------|--------|
| 1 | Ir a /login | URL válida | Pantalla de login | Pantalla de login | ✅ |
| 2 | Ingresar credenciales inválidas | usuario/contraseña incorrectos | Campos aceptados | Campos aceptados | ✅ |
| 3 | Clic en Submit | — | Mensaje de error | Mensaje de error | ✅ |

### TC-003 — Verificar cierre de sesión
| Campo | Detalle |
|-------|---------|
| **Módulo** | Autenticación |
| **Precondición** | Usuario con sesión activa |
| **Estado** | ✅ Pass |

| # | Paso | Entrada | Esperado | Actual | Estado |
|---|------|---------|----------|--------|--------|
| 1 | Clic en logout | — | Cerrar sesión | Cerrar sesión | ✅ |
| 2 | Verificar redirección | — | Redirigir a /login | Redirigir a /login | ✅ |
