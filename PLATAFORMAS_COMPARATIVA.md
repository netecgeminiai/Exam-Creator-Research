# Análisis Comparativo: Plataformas Educativas y Campos de Items (2024-2026)

---

## 1. CANVAS LMS - Análisis Detallado

### 1.1 Soporte de Tipos de Preguntas

| Tipo | Soportado | Nativo | Limitaciones |
|------|-----------|--------|--------------|
| Opción Múltiple | ✅ | ✅ | Máximo 10 opciones |
| Verdadero/Falso | ✅ | ✅ | Básico |
| Respuesta Corta | ✅ | ✅ | Matching exacto o regex |
| Ensayo | ✅ | ✅ | Evaluación manual o con rúbrica |
| Emparejamiento | ✅ | ✅ | Sin límite de pares |
| Ordenamiento | ✅ | ✅ | Básico |
| Arrastrar & Soltar | ❌ | ❌ | Requiere LTI external |
| Hotspot | ❌ | ❌ | No soportado |
| Cloze (rellenando espacios) | ⚠️ | ❌ | Via plugin question_cloze |
| Numérico | ⚠️ | ❌ | Limitado, sin tolerancia |

### 1.2 Metadatos Soportados (API Canvas)

```json
{
  "question": {
    "id": "question_1",
    "name": "What is 2+2?",
    "question_type": "multiple_choice",
    "question_text": "<p>What is 2+2?</p>",
    "points_possible": 1.0,
    "correct_comments": "<p>That's correct!</p>",
    "incorrect_comments": "<p>That's incorrect.</p>",
    "neutral_comments": null,
    
    "answers": [
      {
        "id": 4,
        "text": "4",
        "html": null,
        "comments": "<p>Correct</p>",
        "weight": 100,
        "blank_id": null
      }
    ]
  }
}
```

**Campos NO soportados nativamente:**
- ❌ `difficulty_level`
- ❌ `discrimination_index`
- ❌ `bloom_level`
- ❌ `learning_objectives` (relación indirecta via assignments)
- ❌ `time_estimate`
- ❌ `competency_mapping`

### 1.3 Importación/Exportación

**Formatos soportados:**
- ✅ QTI 1.2 (básico)
- ⚠️ QTI 2.1 (parcial, sin metadatos avanzados)
- ❌ QTI 3.0
- ✅ Blackboard format (convertible)
- ✅ CSV (limited)

**Limitaciones en importación QTI:**
- No preserva metadata educativa
- Feedback simplificado
- Sin soporte para preguntas complejas

### 1.4 Análisis Estadístico

**Integración:**
- ✅ Dashboard básico de estadísticas
- ⚠️ Índice de dificultad (manual, no calculado automáticamente)
- ❌ Índice de discriminación
- ❌ Análisis de distractores
- ⚠️ Charts via Quizzes tool

**Reportes disponibles:**
```
✓ Question Statistics Report
  - # de estudiantes que respondieron
  - % que seleccionó cada opción
  - Tiempo promedio
  - Pero SIN interpretación psicométrica
```

### 1.5 Limitaciones Críticas

1. **Sin QTI 3.0:** Limita interoperabilidad con sistemas modernos
2. **Metadata educativa débil:** No captura dificultad, discriminación, competencias
3. **Sin análisis automático:** Requiere herramientas externas para IRT/DIF
4. **API limitada:** Campos disponibles << Campos reales del item
5. **Accesibilidad:** Parcial (AA), algunas preguntas complejas no completamente accesibles

### 1.6 Caso de Uso Canvas

**Ideal para:** Educación superior, LMS institucional
**NO ideal para:** Certificaciones rigorosas, análisis psicométrico avanzado

---

## 2. BLACKBOARD LEARN - Análisis Detallado

### 2.1 Soporte de Tipos (Superior a Canvas)

| Tipo | Soportado | Nativo | Notas |
|------|-----------|--------|-------|
| Opción Múltiple | ✅ | ✅ | Máximo 100 opciones |
| Respuesta Múltiple | ✅ | ✅ | Varias correctas |
| Verdadero/Falso | ✅ | ✅ | Con feedback |
| Respuesta Corta | ✅ | ✅ | Regex avanzado |
| Ensayo | ✅ | ✅ | Rúbrica + evaluación |
| Emparejamiento | ✅ | ✅ | Hasta 50 pares |
| Ordenamiento | ✅ | ✅ | Full support |
| Arrastrar & Soltar | ✅ | ✅ | ⭐ Nativo |
| Hotspot | ✅ | ✅ | ⭐ Nativo |
| Matriz/Grid | ✅ | ✅ | ⭐ Nativo |
| Numérico | ✅ | ✅ | Con tolerancia y unidades |
| Cloze/Dropdown | ✅ | ✅ | ⭐ Full support |
| Simulaciones | ⚠️ | ❌ | Via LTI/plugin |

### 2.2 Metadata Avanzada (Blackboard)

```json
{
  "item": {
    "id": "question_1",
    "name": "OSPF Configuration",
    "description": "Advanced networking question",
    "type": "multiple_choice",
    "points": 1,
    
    "metadata": {
      "difficulty_level": 3,
      "learning_objectives": [
        "Configure OSPF routing",
        "Understand neighbor relationships"
      ],
      "bloom_level": "apply",
      "time_limit_minutes": 2,
      "cognitive_level": "higher_order_thinking"
    },
    
    "psychometric": {
      "difficulty_index": 0.65,
      "discrimination_index": 0.42,
      "item_response_count": 342,
      "correct_response_count": 220
    },
    
    "content_standards": {
      "course": "CCNA200-301",
      "competencies": ["NET-001", "NET-ROUTING"]
    }
  }
}
```

✅ **Blackboard SOPORTA TODO ESTO NATIVAMENTE**

### 2.3 QTI y Estándares

**Importación/Exportación:**
- ✅ QTI 2.1 (completo, incluyendo metadata)
- ⚠️ QTI 3.0 (partial support, roadmap 2025)
- ✅ Common Cartridge (estándar de empaquetado)
- ✅ SCORM (si la versión soporta)

**Nivel de compatibilidad:** 95% preservación de metadata

### 2.4 Análisis Psicométrico Integrado

**Dashboard Analytics:**
```
✅ Difficulty Index (P value)
✅ Discrimination Index (D value)
✅ Point-Biserial Correlation
✅ Distractor Analysis (% per option)
✅ Item Effectiveness Report
✅ Reliability Estimates (Cronbach's α)
✅ Comparative Analysis (item vs test performance)
```

**Exemplo de reporte:**
```
Question: "What is the OSI layer for OSPF?"
- Difficulty: 0.68 (Moderate)
- Discrimination: 0.42 (Good)
- Point-Biserial: 0.38
- Recommendation: KEEP - Strong performer

Distractor Effectiveness:
  Option A (Physical Layer): 12% - Good (common misconception)
  Option B (Network Layer): 78% - CORRECT
  Option C (Transport Layer): 8% - Fair
  Option D (Application Layer): 2% - Poor (no selection)
  
Action: Consider revising Option D as it's not plausible.
```

### 2.5 Ventajas Clave

1. **Metadata educativa robusta:** Competencias, objetivos, Bloom level
2. **Análisis psicométrico nativo:** Sin necesidad de herramientas externas
3. **QTI 2.1 completo:** Portabilidad a otros sistemas
4. **Evaluación avanzada:** Rúbricas, evaluación por pares, autocalificación
5. **Accesibilidad AA+:** WCAG 2.1 comprehensive

### 2.6 Limitaciones

1. **Costo:** Licencia institucional cara (50-100K USD/año)
2. **UI:** Considerada "pesada" por algunos usuarios
3. **Curva de aprendizaje:** Configuración compleja para novatos

### 2.7 Caso de Uso Blackboard

**Ideal para:** Universidades, instituciones con recursos, certificaciones internas
**Mejor en:** Análisis psicométrico, rigor académico

---

## 3. MOODLE - Análisis Detallado

### 3.1 Flexibilidad via Plugins

| Tipo | Soportado | Plugin Recomendado | Madurez |
|------|-----------|-------------------|---------|
| Opción Múltiple | ✅ | Core | Excelente |
| Opción Múltiple (multichoice) | ✅ | Core | Excelente |
| Verdadero/Falso | ✅ | Core | Excelente |
| Respuesta Corta | ✅ | Core | Excelente |
| Ensayo | ✅ | Core | Excelente |
| Emparejamiento | ✅ | Core | Excelente |
| Ordenamiento (Drag & Drop) | ✅ | qtype_ddwtos | Bueno |
| Cloze (fill blanks) | ✅ | qtype_cloze | Excelente |
| Hotspot | ✅ | qtype_imagehotspot | Bueno |
| Arrastrar & Soltar (Advanced) | ✅ | qtype_ddimageortext | Bueno |
| Numérico | ✅ | Core | Excelente |
| Ensayo con Rúbrica | ✅ | Core (rubrics) | Excelente |
| Respuesta Calculada | ✅ | Core | Bueno |

### 3.2 Metadata (Question Bank)

```xml
<!-- Moodle XML Format -->
<question type="multichoice">
  <name><text>OSPF Question</text></name>
  <questiontext>
    <text format="html">What is the default OSPF hello interval?</text>
  </questiontext>
  
  <defaultgrade>1</defaultgrade>
  <penalty>0.3333333</penalty>
  <hidden>0</hidden>
  
  <!-- Metadata personalizado via plugins -->
  <generalfeedback><text>Feedback general</text></generalfeedback>
  
  <shuffleanswers>true</shuffleanswers>
  <answernumbering>abc</answernumbering>
  <correctfeedback><text>Bien!</text></correctfeedback>
  <partiallycorrectfeedback><text>Parcialmente</text></partiallycorrectfeedback>
  <incorrectfeedback><text>Incorrecto</text></incorrectfeedback>
  
  <answer fraction="100">
    <text>10 seconds</text>
    <feedback><text>Correcto!</text></feedback>
  </answer>
</question>
```

**Metadata avanzada disponible con plugins:**
- ✅ qbank_statistics (dificultad, discriminación)
- ✅ qbank_managecategories (categorización jerárquica)
- ⚠️ Bloom level (custom field con plugin)
- ⚠️ Competency mapping (via plugin competency)

### 3.3 Análisis Estadístico (qbank_statistics)

**Métricas disponibles:**
```
✅ Difficulty Index
✅ Discrimination Index
✅ Number of Students
✅ Correct Responses Count
✅ Incorrect Responses Count
✅ Facility Index
```

**Visualización:**
```
Question: "What is the default OSPF metric?"
Attempts: 145
Correct: 98 (67.6%)

Difficulty Index: 0.676
Discrimination Index: 0.38
Facility Index: 67.6%

Recommendation: Good item. Consider if discrimination can be improved.
```

### 3.4 Importación/Exportación

**Formatos:**
- ✅ Moodle XML (nativo)
- ✅ QTI 2.1 (con plugin)
- ⚠️ QTI 3.0 (limitado)
- ✅ GIFT format (legacy)
- ⚠️ CSV (muy limitado)

### 3.5 Ventajas

1. **Open Source:** Libre, sin costo de licencia
2. **Extremadamente flexible:** Plugins para casi cualquier cosa
3. **Comunidad grande:** Recursos, documentación, soporte
4. **Bank Jerárquico:** Organización flexible de preguntas
5. **Self-hosted:** Control total de datos

### 3.6 Limitaciones

1. **Scattered ecosystem:** Plugins de calidad variable
2. **Overhead:** Moodle es pesado para solo un banco de preguntas
3. **Metadata inconsistente:** Cada plugin define sus propios campos
4. **QTI support:** Incompleto en comparación con Blackboard

### 3.7 Caso de Uso Moodle

**Ideal para:** Instituciones educativas con IT, cursos online, LMS completo
**NO ideal para:** Certificaciones profesionales rigurosas (mejor Blackboard)

---

## 4. OpenEdX - Análisis Detallado

### 4.1 Modelo de Items (OLX - Open Learning XML)

```xml
<!-- OpenEdX Problem Format -->
<problem>
  <p>¿Cuál es el protocolo OSPF?</p>
  
  <multiplechoiceresponse>
    <choicegroup label="Select the answer" type="MultipleChoice">
      <choice correct="true">Open Shortest Path First</choice>
      <choice correct="false">Optimal Service Provider Format</choice>
      <choice correct="false">Open Source Protocol Framework</choice>
    </choicegroup>
  </multiplechoiceresponse>
  
  <solution>
    <div class="solution-span">
      <p>OSPF stands for Open Shortest Path First...</p>
    </div>
  </solution>
</problem>
```

### 4.2 Tipos Soportados (Limitados pero Potentes)

| Tipo | Soportado | Notas |
|------|-----------|-------|
| Opción Múltiple | ✅ | Core |
| Respuesta Múltiple | ✅ | Core |
| Verdadero/Falso | ✅ | Caso especial de MC |
| Respuesta Corta | ✅ | Matching exacto, case-insensitive |
| Numérico | ✅ | Con tolerancia configurable |
| Problema de Código | ✅ | ⭐ Python/JS execution |
| Respuesta de Texto Libre | ✅ | Evaluación manual |
| Modalidades Combinadas | ✅ | Múltiples respuestas en 1 problema |

**NO soporta nativamente:**
- ❌ Arrastrar & Soltar
- ❌ Hotspot
- ❌ Emparejamiento visual
- ⚠️ Estos se pueden hacer con LTI custom

### 4.3 Metadata (Limitado)

```xml
<problem name="OSPF Question" type="option">
  <div class="wrapper-problem-response">
    <div class="problem">
      
      <!-- Display Name -->
      <p>Display Name: Understand OSPF Fundamentals</p>
      
      <!-- Problem Type -->
      <p>Problem Type: multiple choice</p>
      
      <!-- Weight (para scoring en secuencia) -->
      <p>Weight: 1.0</p>
      
      <!-- Attempts -->
      <p>Max Attempts: 3</p>
      
      <!-- Metadata no nativo -->
      <!-- FALTA: difficulty, bloom_level, learning_objectives -->
      <!-- Solución: Guardar en JSON en <problem> attributes -->
      
    </div>
  </div>
</problem>
```

**Metadata faltante:**
- ❌ difficulty_level
- ❌ bloom_level
- ❌ learning_objectives
- ❌ competency_codes
- **Workaround:** Guardar en JSON custom dentro del item

### 4.4 Análisis (Integración con Analytics)

**edX Analytics proporciona:**
- ✅ Submission counts
- ✅ Correct vs Incorrect rates
- ❌ Discrimination Index
- ❌ Point-biserial
- ⚠️ Custom metrics via API

**Ejemplo de reporte:**
```json
{
  "problem_id": "block-v1:course+run+type@problem+block@ospf_q1",
  "submissions": 1250,
  "correct": 850,
  "correct_percent": 68.0,
  "attempts": [
    {"attempt": 1, "correct": 720},
    {"attempt": 2, "correct": 850},
    {"attempt": 3, "correct": 900}
  ],
  "median_response_time": 87  // segundos
}
```

### 4.5 Características Únicas (Strengths)

1. **Problemas de Código:** Ejecutar y verificar código Python/JS
2. **Modalidades Combinadas:** Múltiples partes en un problema
3. **Calificación automática:** Scripts custom para problemas complejos
4. **Open Source:** Edx-platform es open source
5. **Escalable:** Diseñado para MOOC con 100K+ estudiantes

### 4.6 Limitaciones

1. **Metadata educativa débil:** No nativo, requiere JSON custom
2. **Análisis psicométrico:** NO incluido, requiere análisis external
3. **UI/UX:** No tan amigable para creadores de items
4. **Estándares:** OLX no es QTI (portabilidad limitada)

### 4.7 Caso de Uso OpenEdX

**Ideal para:** MOOCs, cursos masivos, problemas de código
**NO ideal para:** Certificaciones con rigor psicométrico

---

## 5. Coursera - Análisis Detallado

### 5.1 Tipos Soportados

| Tipo | Soportado | Platform | Notas |
|------|-----------|----------|-------|
| Opción Múltiple | ✅ | Coursera | Core |
| Opción Múltiple (Múltiple respuesta) | ✅ | Coursera | Seleccionar varias |
| Verdadero/Falso | ✅ | Coursera | Binaria |
| Respuesta Corta | ✅ | Coursera | Key phrase matching |
| Respuesta de Código | ✅ | Coursera | Auto-graded |
| Ensayo/Libre | ✅ | Coursera | Peer-reviewed |
| Diapositivas/Videos | ⚠️ | Coursera | Evaluación embebida |

### 5.2 Metadata (Coursera Internal Schema)

```json
{
  "question_id": "q_ospf_001",
  "question_type": "multiple_choice",
  
  "content": {
    "question_text": "What is OSPF?",
    "hint": "Think about routing protocols...",
    "solution_explanation": "OSPF is Open Shortest Path First..."
  },
  
  "metadata": {
    "difficulty": "intermediate",  // beginner | intermediate | advanced
    "estimated_completion_time_minutes": 3,
    "learning_objectives": [
      "Understand routing protocols",
      "Implement OSPF"
    ],
    "related_videos": ["ospf-intro", "ospf-config"],
    "skill_tags": ["networking", "ospf", "ccna"]
  },
  
  "grading": {
    "type": "auto",  // auto | manual | peer
    "points": 1,
    "pass_threshold": 0.7
  },
  
  "distribution": {
    "course_id": "networking-101",
    "week": 3,
    "lesson": "Advanced Routing"
  }
}
```

### 5.3 Características Únicas

1. **Peer Review:** Items de ensayo evaluados por pares
2. **Hints dinámicos:** Sugerencias progresivas
3. **Integración con videos:** Links a recursos de aprendizaje
4. **Gamification:** Badges, certificados, rankings
5. **Feedback personalizado:** IA-powered feedback en beta

### 5.4 Analytics

**Coursera Learning Analytics:**
```
✅ Submission Rate
✅ Completion Rate
✅ Common Mistakes (via IA)
✅ Time to Complete
❌ Discrimination Index (no proporcionado)
❌ Classical Test Theory metrics
✅ Custom reports (para instructores)
```

### 5.5 Caso de Uso Coursera

**Ideal para:** MOOCs, aprendizaje personal, cursos profesionales
**Strength:** Comunidad + Peer review + Certificados

---

## 6. COMPARATIVA SINÓPTICA: Matriz Feature

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    Canvas  │ Blackboard │ Moodle  │ OpenEdX │ Coursera       │
├─────────────────────────────────────────────────────────────────────────────┤
│ Tipos de Preguntas                                                           │
│   Opción Múltiple        │    ✅     │    ✅     │  ✅    │   ✅   │   ✅    │
│   Arrastrar & Soltar     │    ❌     │    ✅     │  ✅    │   ⚠️   │   ❌    │
│   Hotspot                │    ❌     │    ✅     │  ✅    │   ❌   │   ❌    │
│   Código/Simulación      │    ⚠️     │    ⚠️     │  ⚠️    │   ✅   │   ✅    │
│   Peer Review            │    ❌     │    ⚠️     │  ✅    │   ❌   │   ✅    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Metadata Educativa                                                           │
│   Bloom Level            │    ❌     │    ✅     │  ⚠️    │   ❌   │   ⚠️    │
│   Competencies           │    ❌     │    ✅     │  ⚠️    │   ❌   │   ⚠️    │
│   Difficulty             │    ❌     │    ✅     │  ⚠️    │   ❌   │   ✅    │
│   Learning Objectives    │    ⚠️     │    ✅     │  ✅    │   ❌   │   ✅    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Análisis Psicométrico                                                        │
│   Difficulty Index       │    ⚠️     │    ✅     │  ✅    │   ⚠️   │   ⚠️    │
│   Discrimination Index   │    ❌     │    ✅     │  ✅    │   ❌   │   ❌    │
│   Point-Biserial        │    ❌     │    ✅     │  ⚠️    │   ❌   │   ❌    │
│   Distractor Analysis   │    ❌     │    ✅     │  ✅    │   ❌   │   ❌    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Estándares                                                                   │
│   QTI 2.1               │    ⚠️     │    ✅     │  ✅    │   ❌   │   ❌    │
│   QTI 3.0               │    ❌     │    ⚠️     │  ❌    │   ❌   │   ❌    │
│   SCORM                 │    ✅     │    ✅     │  ✅    │   ❌   │   ❌    │
│   xAPI                  │    ✅     │    ✅     │  ✅    │   ⚠️   │   ✅    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Accesibilidad                                                                │
│   WCAG AA               │    ✅     │    ✅     │  ✅    │   ✅   │   ✅    │
│   WCAG AAA              │    ⚠️     │    ✅     │  ⚠️    │   ⚠️   │   ⚠️    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Costo                                                                        │
│   Licencia              │  Medio    │  Alto     │Gratis  │Freemium│ Freemium│
│   Implementación        │  Bajo     │  Alto     │Medio   │Medio   │ N/A    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Curva de Aprendizaje    │  Baja     │  Media    │Media   │Media   │ Baja   │
│ Soporte Comunitario     │  Fuerte   │  Medio    │Fuerte  │Fuerte  │ Fuerte │
│ Escalabilidad           │  Media    │  Alta     │Alta    │Muy Alta│ Muy Alta
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 7. MEJORES PRÁCTICAS OBSERVADAS

### 7.1 En Creación de Items

**De Blackboard:**
- ✅ Separar metadata pedagógica de técnica
- ✅ Requerir Bloom level en cada item
- ✅ Mapeo explícito a competencias/objetivos
- ✅ Validación automática de campos requeridos

**De OpenEdX:**
- ✅ Soportar múltiples formatos (XML, JSON)
- ✅ Permitir metadatos extendidos personalizados
- ✅ API-first design

**De Coursera:**
- ✅ Hints progresivos (no solo sí/no)
- ✅ Explicación detallada de respuesta
- ✅ Vinculación a recursos de aprendizaje

### 7.2 En Análisis Psicométrico

**De Blackboard:**
```
1. Capturar automáticamente:
   - Total de intentos
   - Opciones seleccionadas
   - Tiempo de respuesta
   
2. Calcular post-análisis:
   - Difficulty Index
   - Discrimination Index
   - Point-Biserial
   
3. Generar recomendaciones:
   - "Item discriminates well. KEEP"
   - "Distractor D never selected. REVISE"
   - "Item too easy. Consider for formative use only"
```

**De Moodle:**
```
1. Plugin qbank_statistics:
   - Facility Index (equivalente a P)
   - Discrimination Index
   - Visualization
   
2. Reporte de rendimiento:
   - Comparar item con test general
   - Mostrar evolución
```

### 7.3 En Validación

**Pre-publicación (todos deberían implementar):**
```json
{
  "validation_levels": {
    "structural": [
      "ID único",
      "Stem no vacío",
      "Opciones >= N según tipo",
      "Una opción correcta (si aplica)"
    ],
    
    "semantic": [
      "Sin ambigüedad en pregunta",
      "Distractores plausibles",
      "Sin pistas lingüísticas",
      "Opciones similares en longitud"
    ],
    
    "pedagogical": [
      "Alineado a objetivo de aprendizaje",
      "Bloom level apropiado",
      "Dificultad estimada en rango válido"
    ],
    
    "accessibility": [
      "Imágenes con alt text",
      "Contraste suficiente (4.5:1)",
      "HTML semántico"
    ]
  }
}
```

### 7.4 En Importación/Exportación

**Standard de facto: QTI 2.1**
```
✅ Soportado: Canvas, Blackboard, Moodle
⚠️  Parcial: OpenEdX
❌ No: Coursera (internamente usa su propio schema)

Recomendación para Exam Creator:
→ Soportar QTI 2.1 COMPLETO como estándar
→ JSON como formato nativo interno
→ CSV como opción simplificada para bulk
→ API REST para integración
```

### 7.5 En Banco de Preguntas

**Jerarquía (Moodle como ejemplo):**
```
Categorías
├── Materia
│   ├── Tema 1
│   │   ├── Item 1
│   │   ├── Item 2
│   │   └── Item 3
│   └── Tema 2
│       └── Item 4
└── Certificación
    ├── Sección A
    │   └── Item 5
    └── Sección B
```

**Metadata asociada a cada categoría:**
```json
{
  "category": "Biología/Celular",
  "competencies": ["STEM-001", "SCI-002"],
  "learning_level": "bachelor",
  "assessment_type": "formative"
}
```

---

## 8. BENCHMARKS: ¿Qué Esperar?

### 8.1 Volumen de Datos

| Escala | Canvas | Blackboard | Moodle | OpenEdX | Coursera |
|--------|--------|-----------|--------|---------|----------|
| Items por usuario | 100 | 500 | 1000 | 10000 | 100 |
| Items por institución | 10K | 100K | 50K | 500K | 1M+ |
| Respuestas/día | 100K | 1M | 500K | 5M | 100M |

### 8.2 Tiempos de Respuesta (API)

```
Endpoint                    Canvas    Blackboard    Moodle    OpenEdX
────────────────────────────────────────────────────────────────────
GET /items                   200ms     150ms        300ms     400ms
POST /items                  500ms     600ms        800ms     1000ms
POST /items/{id}/analyze    10s       5s            15s       N/A
GET /items/{id}/psychometrics 300ms    200ms       500ms     N/A
```

### 8.3 Almacenamiento

```
Item típico: ~2-5 KB (sin imágenes)
100K items: ~200-500 MB
Con imágenes (promedio 100 KB): ~10-15 GB para 100K
```

---

## 9. RECOMENDACIONES PARA EXAM CREATOR

### 9.1 Características "Must-Have"

De Canvas:
- ✅ Interfaz simple e intuitiva

De Blackboard:
- ✅ Metadata educativa completa (Bloom, competencias, dificultad)
- ✅ Análisis psicométrico nativo (Difficulty, Discrimination, Point-Biserial)
- ✅ QTI 2.1 completo (importación/exportación)
- ✅ Validación automática

De Moodle:
- ✅ Banco jerárquico
- ✅ Plugins/extensibilidad
- ✅ Open source philosophy

De OpenEdX:
- ✅ Soporte para problemas de código/complejos
- ✅ API-first design
- ✅ Metadatos extendibles

De Coursera:
- ✅ Hints progresivos
- ✅ Explicaciones detalladas
- ✅ Vinculación a recursos

### 9.2 Ventaja Competitiva Recomendada

```json
{
  "exam_creator_unique_features": [
    {
      "feature": "AI-Powered Item Analysis",
      "description": "IA genera distractores, detecta sesgo, sugiere mejoras",
      "advantage": "Más rápido que Blackboard, más poderoso que Canvas"
    },
    {
      "feature": "Integración Multi-plataforma",
      "description": "Exportar a Canvas, Blackboard, Moodle, OpenEdX, QTI",
      "advantage": "No lock-in, máxima portabilidad"
    },
    {
      "feature": "Analytics en Tiempo Real",
      "description": "Dashboard interactivo de performance de items durante examen",
      "advantage": "Mejor que Coursera para instructores",
      "limitation": "Requiere backend robusto"
    },
    {
      "feature": "Psicometría Avanzada + IRT",
      "description": "Item Response Theory, CAT support, equating",
      "advantage": "Nivel de certificación profesional (CompTIA, Cisco)"
    },
    {
      "feature": "Detección Automática de Sesgo",
      "description": "NLP + análisis estadístico de DIF",
      "advantage": "Compliance, fairness, DEI",
      "requirement": "Integración con LLM (Claude/OpenAI)"
    }
  ]
}
```

---

## 10. CONCLUSIONES

### ¿Qué Hace Bien Cada Plataforma?

| Plataforma | Fortaleza |
|-----------|-----------|
| **Canvas** | Facilidad de uso, integración institucional |
| **Blackboard** | Análisis psicométrico, metadata educativa |
| **Moodle** | Flexibilidad, comunidad, open source |
| **OpenEdX** | Escalabilidad, problemas complejos, MOOC |
| **Coursera** | UX, peer review, comunidad |

### Exam Creator Debe:

1. **Combinar lo mejor de todos:**
   - Interfaz Canvas (simple)
   - Análisis Blackboard (riguroso)
   - Flexibilidad Moodle (extensible)
   - Escalabilidad OpenEdX (robust)
   - UX Coursera (agradable)

2. **Llenar gaps actuales:**
   - ✅ IA para generación y análisis
   - ✅ QTI 3.0 completo (no solo 2.1)
   - ✅ IRT nativo (no solo CTT)
   - ✅ Detección de sesgo automática
   - ✅ Integración con múltiples LMS

3. **Ser agnóstico a plataforma:**
   - No depender de un LMS
   - Ser banco de preguntas independiente
   - Exportar a cualquier formato
   - Reutilizable en cualquier contexto

---

**Documento:** 2024-04-16
**Versión:** 1.0.0
**Estado:** Análisis completo, recomendaciones claras
