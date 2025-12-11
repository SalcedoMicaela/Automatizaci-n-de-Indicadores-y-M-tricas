# Evaluador Automático de Calidad del Proyecto

Una aplicación web interactiva para evaluar y monitorear la calidad de proyectos de software utilizando 8 métricas internacionales estandarizadas en tiempo real.

##  Descripción General

Este evaluador automatizado permite a equipos de desarrollo y quality assurance medir objetivamente la calidad de sus proyectos mediante métricas establecidas en estándares ISO y metodologías reconocidas internacionalmente. La herramienta proporciona feedback visual instantáneo con gráficos dinámicos, evaluación en tiempo real y reportes detallados.

**Ideal para:** Asignaturas de Aseguramiento de la Calidad, evaluación de proyectos académicos y auditoría de calidad de software.

---

## ✨ Características Principales

### 📈 8 Métricas de Calidad Integradas

1. **ICP (Cumplimiento de Procesos)** - ISO 29110
   - Fórmula: `(Realizadas / Planificadas) × 100`
   - Criterios: ≥80% (Óptimo), ≥50% (Mejorable), <50% (Deficiente)

2. **NC (No Conformidades)** - ISO 9001
   - Fórmula: `(Detectadas / Procesos) × 100`
   - Criterios: ≤10% (Óptimo), ≤30% (Moderado), >30% (Alto Riesgo)
   - *Inversa: menor es mejor*

3. **MTBF (Tiempo Medio Entre Fallos)** - Confiabilidad
   - Fórmula: `Tiempo / Fallos`
   - Criterios: ≥100h (Excelente), ≥30h (Aceptable), <30h (Crítico)

4. **TPR (Tiempo Por Solicitud)** - Rendimiento
   - Fórmula: `Tiempo(ms) / Solicitudes`
   - Criterios: ≤200ms (Óptimo), ≤600ms (Aceptable), >600ms (Lento)
   - *Inversa: menor es mejor*

5. **IVC (Índice de Vulnerabilidades Críticas)** - Seguridad
   - Fórmula: `(Críticas / Totales) × 100`
   - Criterios: ≤5% (Seguro), ≤15% (Alerta), >15% (Riesgo Alto)
   - *Inversa: menor es mejor*

6. **CC (Complejidad Ciclomática)** - Mantenibilidad
   - Fórmula: `E - N + 2P` (Aristas - Nodos + 2×Componentes)
   - Criterios: ≤10 (Simple), ≤20 (Moderado), >20 (Complejo)
   - *Inversa: menor es mejor*

7. **TS (Tasa de Éxito)** - Experiencia de Usuario
   - Fórmula: `(Completadas / Totales) × 100`
   - Criterios: ≥85% (Excelente), ≥60% (Aceptable), <60% (Bajo)

8. **IC (Índice de Compatibilidad)** - Portabilidad
   - Fórmula: `(Soportadas / Objetivo) × 100`
   - Criterios: ≥80% (Portátil), ≥50% (Limitada), <50% (No Portátil)

---

## 🚀 Cómo Usar

### Inicio Rápido

1. **Abre el archivo `index.html`** en tu navegador web
2. **Selecciona una categoría** usando los botones de tabs (Básicas, Calidad, Confiabilidad, etc.)
3. **Ingresa los valores** en los campos de entrada correspondientes
4. **Observa los cambios en tiempo real:**
   - Las gráficas se actualizan automáticamente
   - El estado del proyecto cambia en vivo
   - La tabla de resultados se rellena dinámicamente

### Interfaz por Secciones

#### 📝 Panel de Entrada (Izquierda)
- **Tabs de Categorías:** 8 categorías organizadas por tipo de métrica
- **Cards de Métrica:** Cada métrica en una tarjeta compacta con:
  - Campos de entrada validados
  - Mensajes de validación en tiempo real
  - Resultado calculado al instante

#### 📊 Panel de Visualización (Derecha)
- **Gráfico de Barras:** Muestra valores de cada métrica con colores por estado
- **Gráfico Doughnut:** Distribución de estados (Excelente/Moderado/Crítico)
- **Scroll Horizontal:** Navega entre gráficas usando la barra o arrastrando
- **Tarjetas de Puntuaciones:** Resumen visual de cada métrica

#### 📈 Evaluación en Tiempo Real
- **Contador de Estados:** Métricas excelentes, moderadas y críticas
- **Mensaje Dinámico:** Feedback del estado general del proyecto
  - 🟢 EXCELENTE (todas óptimas)
  - 🟡 MODERADO (con mejoras)
  - 🔴 CRÍTICO (problemas detectados)

#### 📋 Reporte Detallado
- **Tabla Completa:** Todas las métricas con fórmula, valor y estado
- **Badges de Color:** Identificación visual por estado
- **Actualización Dinámica:** Se genera mientras ingresas datos

#### 💡 Retroalimentación y Plan de Acción
- **Análisis Automático:** Evalúa prioridades basadas en resultados
- **Sistema de Priorización:**
  - 🔴 **P1 (CRÍTICO):** Métricas con estado "Crítico" - Acción inmediata
  - 🟡 **P2 (MODERADO):** Métricas con estado "Moderado" - Próximas iteraciones
  - 🟢 **P3 (ÓPTIMO):** Métricas con estado "Óptimo" - Mantener
- **Recomendaciones Específicas:** Para cada métrica con acciones concretas
- **Actualización en Tiempo Real:** Se genera conforme ingresas datos

---

## 🎨 Diseño y UX

### Esquema de Colores Minimalista
- **Azul (#3b82f6):** Elementos primarios y activos
- **Verde (#059669):** Estado óptimo/excelente
- **Naranja (#f97316):** Estado moderado/alerta
- **Rojo (#dc2626):** Estado crítico/riesgo
- **Gris Claro (#f5f7fa):** Fondo general
- **Blanco:** Contenedores principales

### Validación Visual
- ✅ **Verde:** Campo válido y completo
- ⚠️ **Naranja:** Advertencia (valor fuera de rango esperado)
- ❌ **Rojo:** Error (valor negativo o inválido)
- 📥 **Gris:** Esperando entrada

### Características de UX
- ✅ Validación en tiempo real (oninput)
- ✅ Mensajes de error contextualizados
- ✅ Scroll suave en gráficas
- ✅ Responsive design (adapta a pantallas pequeñas)
- ✅ Animaciones suaves en transiciones
- ✅ Feedback visual inmediato
- ✅ Retroalimentación automática con recomendaciones

---

## 💻 Requisitos Técnicos

### Navegadores Compatibles
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Dependencias
- **Chart.js 3.x** (CDN): Para visualización de gráficos
- **Navegador moderno** con soporte para ES6

### Sin Requerimientos de Backend
- Aplicación 100% cliente (no requiere servidor)
- Todos los cálculos se realizan localmente
- No se envía información a servidores externos

---

## 🔧 Estructura del Código

### Archivos
```
calculadora-automatizada/
├── index.html          # Aplicación completa (HTML + CSS + JS)
└── README.md          # Este archivo
```

### Arquitectura JavaScript

#### Variables Globales
```javascript
let chartBarras = null;      // Instancia del gráfico de barras
let chartPie = null;         // Instancia del gráfico de pastel
let datosMetricas = {};      // Objeto con datos de todas las métricas
```

#### Funciones Principales

| Función | Propósito |
|---------|-----------|
| `cambiarTab(tabName)` | Navega entre categorías de métricas |
| `validar(tipo)` | Valida entrada y calcula métrica |
| `obtenerEstado(tipo, valor)` | Determina estado (ok/warn/bad) |
| `actualizarGraficos()` | Regenera gráficos con datos nuevos |
| `actualizarEvaluacionEnTiempoReal()` | Actualiza contador y mensaje de estado |
| `actualizarTablaEnTiempoReal()` | Rellena tabla de resultados |
| `generarRetroalimentacion()` | **NUEVO:** Genera plan de acción con recomendaciones |
| `limpiar()` | Resetea toda la aplicación |

#### Objeto de Fórmulas
```javascript
const formulas = {
    icp: { nombre: "...", criterios: [...], inverso: false },
    nc: { nombre: "...", criterios: [...], inverso: true },
    // ... resto de métricas
}
```

#### Estructura de datosMetricas
```javascript
datosMetricas = {
    icp: {
        valor: 85.5,           // Valor normalizado
        original: 85.5,        // Valor calculado
        estado: "ok",          // Clase CSS (ok/warn/bad)
        estadoText: "OPTIMIZADO",
        nombre: "ICP",
        unidad: "%"
    }
    // ... otras métricas
}
```

---

## 📊 Flujo de Datos

```
Usuario ingresa datos
        ↓
Validación en tiempo real
        ↓
Cálculo de métrica
        ↓
Determinación de estado
        ↓
Actualización de:
  ├─ Gráfico de barras
  ├─ Gráfico de pastel
  ├─ Tarjetas de puntuaciones
  ├─ Tabla de resultados
  ├─ Mensaje de evaluación
  └─ Plan de acción con recomendaciones
```

---

## 💡 Sistema de Priorización y Retroalimentación

### Cómo Funciona

El sistema analiza automáticamente tus resultados y genera un plan de acción personalizado:

#### **Niveles de Prioridad**

1. **🔴 P1 - CRÍTICO (Acción Inmediata)**
   - Métricas con estado "Crítico"
   - Requieren intervención urgente
   - Ejemplo: IVC >15% (seguridad comprometida)
   - Acciones: Auditoría, parches, revisión inmediata

2. **🟡 P2 - MODERADO (Próximas Iteraciones)**
   - Métricas con estado "Moderado"
   - Incluir en plan de mejora a corto plazo
   - Ejemplo: TPR entre 200-600ms (rendimiento mejorable)
   - Acciones: Optimización, refactorización planificada

3. **🟢 P3 - ÓPTIMO (Mantener)**
   - Métricas con estado "Óptimo"
   - Continuar con prácticas actuales
   - Ejemplo: ICP ≥80% (procesos bien establecidos)
   - Acciones: Documentación, monitoreo

### Recomendaciones Específicas por Métrica

Cada métrica incluye recomendaciones contextualizadas:

- **ICP:** Procesos de planificación y seguimiento
- **NC:** Control de calidad y auditorías internas
- **MTBF:** Testing exhaustivo y manejo de errores
- **TPR:** Optimización, caché y base de datos
- **IVC:** Seguridad, encriptación y validación
- **CC:** Refactorización y design patterns
- **TS:** Testing de UX y diseño centrado en usuario
- **IC:** Compatibilidad multiplataforma

---

## 🎓 Caso de Uso Académico

### Para Estudiantes
- Evaluar la calidad de proyectos de software
- Entender métricas ISO y metodologías de QA
- Recibir feedback visual inmediato
- Obtener plan de acción para mejorar
- Generar reportes de calidad

### Para Docentes
- Calificar proyectos objetivamente
- Enseñar estándares de calidad internacionales
- Demostrar impacto de mejoras en código
- Proporcionar retroalimentación estructurada a estudiantes
- Crear evaluaciones estandarizadas

---

## 🚀 Mejoras Futuras Potenciales

- [ ] Exportar resultados a PDF
- [ ] Guardar/cargar evaluaciones previas
- [ ] Comparación entre evaluaciones
- [ ] Gráficos de tendencia temporal
- [ ] Integración con repositorios Git
- [ ] Calculadora de impacto de cambios
- [ ] Sugerencias automáticas de mejora
- [ ] Soporte para múltiples idiomas

---

## 📝 Notas Técnicas

### Validación Cruzada
Se implementan validaciones cruzadas para asegurar coherencia:
- ICP: Realizadas ≤ Planificadas
- NC: Detectadas ≤ Procesos
- MTBF, TPR, IVC, TS, IC: Valores crecientes coherentes

### Manejo de Errores
- Evita división por cero
- Valida valores negativos
- Requiere entrada antes de calcular
- Mensajes claros para cada tipo de error

### Performance
- Cálculos optimizados para ~60 FPS
- Gráficos destruidos antes de recrear (evita memory leaks)
- Scroll horizontal suave con hardware acceleration

---

## 👨‍💻 Desarrollo

### Para Modificar Métricas
1. Edita el objeto `formulas` en el `<script>`
2. Actualiza la función `validar()` si es necesario
3. Los gráficos se regeneran automáticamente

### Para Cambiar Estilos
- Modifica las variables de color en `<style>`
- Paleta minimalista ya optimizada
- Responsive con breakpoint en 1200px

---

## 📄 Licencia

Este proyecto es de código abierto para uso académico.

---

## 👥 Créditos

**Desarrollo:** Aplicación creada para la asignatura "Aseguramiento de la Calidad"  
**Estándares Utilizados:**
- ISO 29110 (Ingeniería de Software - Procesos)
- ISO 9001 (Gestión de Calidad)
- Métricas de Software reconocidas internacionalmente

---

## 📞 Soporte y Contacto

Para dudas o sugerencias sobre la calculadora, consulta con tu docente de la asignatura.

---

**Última Actualización:** Diciembre 2025  
**Versión:** 2.0 (Con scroll horizontal de gráficas)
