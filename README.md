# 🧪 Testing Funcional - UNSCH Intranet
## 👨‍💻 Autor

**Miguel Matheos Palomino Cárdenas**  
Estudiante de Ingeniería de Sistemas - UNSCH


## 📌 Descripción del Proyecto
Este repositorio contiene el diseño y documentación de **casos de prueba funcionales** para el sistema **UNSCH Intranet**, enfocados en validar los módulos críticos del sistema académico.

El objetivo es asegurar la calidad del software mediante técnicas de testing como:
- Partición de Equivalencia (PE)
- Análisis de Valores Límite (AVL)
- Casos Edge

---

## 🎯 Objetivos
- Validar reglas de negocio del sistema académico
- Detectar errores funcionales antes de producción
- Documentar evidencias de pruebas
- Aplicar buenas prácticas de QA

---

## 🧱 Estructura del Proyecto:
- Presentamos los siguiente módulos de la estructura.

## 🧩 Módulos Evaluados

### 📘 Módulo I: Matrícula en Línea
- TC-MAT-001: Matrícula al límite de créditos
- TC-MAT-002: Exceso de créditos
- TC-MAT-011: Cruce de horarios

### 📗 Módulo II: Consulta de Notas
- TC-NOT-003: Consulta válida
- TC-NOT-004: Semestre sin notas

### 💰 Módulo III: Pagos / Tesorería
- TC-PAG-005: Estado solvente
- TC-PAG-006: Deuda activa
- TC-PAG-012: Bloqueo por deuda

### 📊 Módulo IV: Historial Académico
- TC-HIS-007: Generación PDF
- TC-HIS-008: Sesión expirada

### 📄 Módulo V: Documentos
- TC-DOC-009: Descarga válida
- TC-DOC-010: Sin matrícula

---

## 🛠️ Técnicas de Testing Aplicadas

| Técnica | Descripción |
|--------|------------|
| AVL | Pruebas en valores límite (ej: 22 créditos) |
| PE | Clases válidas e inválidas |
| Edge Case | Casos extremos (ej: sesión expirada) |

---

## 🚦 Estados de Prueba

- ✅ PASS: Caso aprobado
- ❌ FAIL: Error detectado
- ⏳ PEND: Pendiente de ejecución

---

## 🔗 Integración con Jira

Los casos de prueba están gestionados también en **Jira**, donde se realiza:
- Seguimiento de historias de usuario
- Registro de bugs
- Gestión de evidencias

## 🔗 Gestión de Pruebas en Jira

Los casos de prueba y su seguimiento se gestionan en Jira:

https://unsch-team-kkrox8jd.atlassian.net/jira/software/projects/LT/boards/34?atlOrigin=eyJpIjoiMzhhYTE2Y2FkMmNiNDQxMzk3YmI1ZjVmY2E1M2Q0ZTQiLCJwIjoiaiJ9

## 🔗 Evidencias

![alt text](image.png)
![alt text](image-1.png)