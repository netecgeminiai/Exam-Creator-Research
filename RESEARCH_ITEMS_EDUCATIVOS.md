# Investigación: Características de Items (Reactivos) en Exámenes Digitales
## 2026 - Estado de la Industria Educativa

---

## 1. DEFINICIÓN & ESTÁNDARES INTERNACIONALES

### 1.1 Qué es un "Item" o "Reactivo"

**Definición Formal:**
Un item (reactivo) es una **unidad de preguntas** dentro de un assessment o examen que:
- Representa una pregunta con una respuesta esperada
- Mide un aspecto específico del conocimiento, habilidad o competencia
- Contiene metadata sobre su dificultad, validez y confiabilidad
- Es reutilizable y versionalble

**Terminología:**
- **Inglés:** Question Item, Test Item, Assessment Item
- **Español:** Reactivo, Pregunta, Ítem evaluativo
- **Industria de certificaciones:** Question Stem (enunciado) + Distractors (opciones incorrectas)

### 1.2 Estándares Técnicos Internacionales

#### **IMS Question & Test Interoperability (QTI)** ⭐
- **Versión Actual:** QTI 3.0 (2020)
- **Organismo:** IMS Global Learning Consortium
- **Propósito:** Especificación abierta para intercambio de preguntas y tests entre plataformas
- **Elementos claves:**
  - Definición XML de items
  - Soporte para múltiples tipos de preguntas
  - Metadata de scoring y feedback
  - Interoperabilidad universal

**Referencia técnica QTI:**
```xml
<assessmentItem identifier="Q001" title="Biology Question">
  <itemBody>
    <p>¿Cuál es el proceso de fotosíntesis?</p>
    <choiceInteraction responseIdentifier="resp1" shuffle="true" maxChoices="1">
      <simpleChoice identifier="A">...</simpleChoice>
      <simpleChoice identifier="B">...</simpleChoice>
    </choiceInteraction>
  </itemBody>
</assessmentItem>
```

#### **SCORM (Sharable Content Object Reference Model)**
- **Versión:** SCORM 2004 (4th Edition)
- **Propósito:** Empaquetamiento y rastreabilidad de contenido educativo
- **Relación con items:** Define cómo se estructuran y rastrean los intentos de respuesta
- **Elementos:** 
  - cmi.objectives (objetivos de aprendizaje)
  - cmi.interactions (registros de respuestas)
  - cmi.score (calificaciones)

#### **xAPI (Experience API / Tin Can API)**
- **Versión:** 1.0.3 (2024)
- **Propósito:** Rastrear el aprendizaje en cualquier contexto
- **Uso en items:** Registra "Actor - Verb - Object" para cada respuesta
- **Ejemplo:**
  ```json
  {
    "actor": {"name": "Gabriel", "mbox": "mailto:gabriel@example.com"},
    "verb": {"id": "http://adlnet.gov/expapi/verbs/answered"},
    "object": {"id": "http://example.com/item/Q001"},
    "result": {"success": true, "score": {"raw": 1, "max": 1}}
  }
  ```

#### **ISO 19796-1:2017 - Information Technology for Learning & Education**
- Propósito: Calidad de información y procesos en sistemas de e-learning
- Cubre: Ciclo de vida, documentación, validación de contenido
- **Aplicación en items:** Validación de quality assurance, versionamiento, trazabilidad

#### **IEEE LTSC (Learning Technology Standards Committee)**
- LOM (Learning Object Metadata): Especifica 79 elementos de metadata para objetos de aprendizaje
- Incluye: Clasificación, dificultad, tipo de interacción, contexto educativo

#### **NIST (National Institute of Standards & Technology)**
- Guía SP 800-161 para ciberseguridad en plataformas educativas
- Aplicable a: Almacenamiento seguro de items, confidencialidad de contenido sensible

---

## 2. CARACTERÍSTICAS TÉCNICAS DE ITEMS

### 2.1 Tipos de Preguntas Soportados

| Tipo | Descripción | Caso de Uso | Complejidad |
|------|-------------|-----------|------------|
| **Opción Múltiple (SC)** | 1 respuesta correcta de N opciones | General, exámenes estandarizados | Baja |
| **Múltiple Respuesta (MC)** | N respuestas correctas posibles | Evaluación profunda | Media |
| **Verdadero/Falso** | Binaria | Conceptos básicos | Muy baja |
| **Respuesta Corta** | Texto libre, match exacto o parcial | Ortografía, términos clave | Media |
| **Ensayo** | Respuesta larga, evaluación manual | Escritura, análisis crítico | Alta |
| **Emparejamiento** | Relacionar dos listas | Vocabulario, conceptos | Media-Alta |
| **Ordenamiento** | Secuenciar elementos | Procesos, algoritmos | Media |
| **Rellenando espacios** | Insertar palabras/números | Gramática, fórmulas | Media |
| **Arrastrar & soltar** | Colocar elementos en posiciones | Diagramas, mapas | Alta |
| **Hotspot** | Hacer clic en áreas de imagen | Anatomía, mapas, planos | Alta |
| **Matriz/Grid** | Tabla de opciones múltiples | Evaluación múltiple de conceptos | Alta |
| **Numeric/Formula** | Respuesta numérica con tolerancia | Matemática, ciencias | Media |
| **Simulación/Lab** | Ambiente interactivo | Ciencias prácticas, ingeniería | Muy alta |

### 2.2 Metadatos Obligatorios (MÍNIMOS)

```json
{
  "item_id": "Q001-BIO-2024-001",
  "version": "1.0.0",
  "language": "es-MX",
  "created_date": "2024-01-15",
  "modified_date": "2024-01-15",
  "author": "Dr. García",
  "subject": "Biología",
  "learning_objective": "Explicar fotosíntesis",
  "difficulty_level": 2,  // 1-5 scale
  "time_estimate_minutes": 3,
  "question_type": "multiple_choice",
  "status": "published",
  "review_status": "approved_by_sme",
  "competency_code": "STEM-001",
  "taxonomy_level": "application",  // Bloom's
  "keywords": ["fotosíntesis", "plantas", "biología"]
}
```

### 2.3 Metadatos Psicométricos (POST-ANÁLISIS)

```json
{
  "difficulty_index": 0.72,      // P value: % de respondentes que acierta
  "discrimination_index": 0.35,  // D value: diferencia alto/bajo performers
  "point_biserial": 0.41,        // Correlación item-total
  "cronbach_alpha_if_deleted": 0.78,
  "distractor_effectiveness": {
    "A": 0.15,  // % que selecciona cada opción incorrecta
    "B": 0.08,
    "C": 0.05
  },
  "attempts_total": 1245,
  "correct_responses": 895,
  "confidence_interval": [0.68, 0.76]
}
```

### 2.4 Validación y Control de Calidad

**Checklist de Validación Pre-Publicación:**

- [ ] **Contenido**
  - [ ] Pregunta clara, sin ambigüedad
  - [ ] Opciones mutuamente excluyentes
  - [ ] Una y solo una respuesta correcta
  - [ ] Distractores plausibles (errores comunes)
  - [ ] Sin "pistas" visuales u obvias

- [ ] **Técnico**
  - [ ] Validez XML/QTI
  - [ ] Metadata completa
  - [ ] IDs únicos en el banco
  - [ ] Formato consistente con estándares

- [ ] **Pedagógico**
  - [ ] Alineado a objetivos de aprendizaje
  - [ ] Nivel Bloom apropiado
  - [ ] Sin sesgos culturales/de género
  - [ ] Accesibilidad (WCAG 2.1 AA)

- [ ] **Psicométrico**
  - [ ] Piloted con n ≥ 30 respondentes
  - [ ] Difficulty index 0.3-0.7 (ideal)
  - [ ] Discrimination index > 0.2
  - [ ] Point-biserial > 0.15

### 2.5 Estadísticas de Item (Post-Análisis)

**Índice de Dificultad (P):**
```
P = Número de respondentes correctos / Total de respondentes
Interpretación:
- P > 0.8 = Muy fácil (descrimina poco)
- P 0.3-0.7 = Óptimo
- P < 0.3 = Muy difícil (puede frustrar)
```

**Índice de Discriminación (D):**
```
D = (# correctos en grupo alto - # correctos en grupo bajo) / n grupo
Interpretación:
- D > 0.4 = Excelente
- D 0.2-0.4 = Aceptable
- D < 0.2 = Revisar
- D < 0 = Item invertido (revisar urgentemente)
```

**Correlación Punto-Biserial:**
- Mide relación entre acierto en item y calificación total
- Ideal: r > 0.25
- Indica si el item discrimina entre estudiantes fuertes y débiles

**Análisis de Distractores:**
```
Objetivo: % de respondentes que elige cada opción incorrecta
- Distractor con 0% de selección = No es plausible, revisar
- Distractor muy popular = Confunde concepto clave
- Distribución ideal: Opciones incorrectas con 5-15% cada una
```

---

## 3. PSICOMETRÍA & PEDAGOGÍA

### 3.1 Teoría de Respuesta al Item (IRT - Item Response Theory)

**Qué es IRT:**
Modelo matemático que relaciona la probabilidad de respuesta correcta con habilidad latente del respondente.

**Modelo Logístico de 1 Parámetro (Rasch):**
```
P(θ) = e^(θ - b) / (1 + e^(θ - b))

Donde:
- θ = habilidad del respondente (latent trait)
- b = dificultad del item
```

**Modelo de 3 Parámetros (3PL):**
```
P(θ) = c + (1 - c) * e^(a(θ-b)) / (1 + e^(a(θ-b)))

Donde:
- a = discriminación del item
- b = dificultad del item
- c = probabilidad adivinanza (pseudoguessing)
```

**Ventajas IRT:**
- Compara respondentes en escala común (abilities)
- Compara items independientemente de la muestra
- Permite CAT (Computer Adaptive Testing)
- Produce CCI (Curva Característica del Item)

### 3.2 Curva Característica del Item (CCI)

```
Probabilidad de Acierto
    1.0  │     ╱╱╱
    0.9  │   ╱╱
    0.8  │  ╱╱
    0.7  │ ╱╱
    0.6  │╱╱     ← Punto de inflexión = dificultad (b)
    0.5  │
    0.4  │
    0.3  │
    0.2  │
    0.1  │
    0.0  └─────────────────────
         -3   -1    0    1    2    3
              Habilidad (θ)
```

**Interpretación:**
- Pendiente pronunciada = Item discrimina bien
- Pendiente suave = Discriminación baja
- Asíntota inferior = Probabilidad adivinanza

### 3.3 Taxonomía de Bloom Revisada (2001)

Para mapear items a niveles cognitivos:

| Nivel | Verbo | Descripción | Ejemplo de Item |
|-------|-------|-------------|-----------------|
| **1. Recordar** | Define, Identifica, Lista | Memoria literal | "¿Cuál es el símbolo químico del oro?" |
| **2. Comprender** | Explica, Clasifica, Resume | Interpretación | "¿Por qué ocurre la fotosíntesis?" |
| **3. Aplicar** | Calcula, Resuelve, Construye | Usar información | "Calcula el pH de una solución..." |
| **4. Analizar** | Diferencia, Organiza, Atribuye | Descompone en partes | "Compara fotosíntesis vs. respiración" |
| **5. Evaluar** | Juzga, Critica, Defiende | Valor/juicio | "¿Es ético este procedimiento?" |
| **6. Crear** | Diseña, Construye, Genera | Nuevas combinaciones | "Diseña un experimento para..." |

**Distribución recomendada en examen:**
- Certificación: 50% Recordar+Comprender, 30% Aplicar, 20% Analizar+
- Educación superior: 30% Recordar, 40% Comprender+Aplicar, 30% Analizar+
- Postgrado: 20% Recordar, 30% Comprender, 50% Analizar+Crear

### 3.4 Análisis de Distractor Avanzado

**Distractor Analysis Table (DAT):**
```
Item Q001: ¿Cuál es la capital de Francia?

        Opción | % Grupo Alto | % Grupo Bajo | Interpretación
        -------|--------------|--------------|---------------
        A. París (✓) | 95% | 60% | Discrimina bien, respuesta correcta
        B. Londres | 3% | 25% | Distractor eficaz (error común)
        C. Berlín | 1% | 10% | Distractor débil, revisar
        D. Madrid | 1% | 5% | Distractor muy débil
```

**Indicadores de Problema:**
- Distractor con 0% de selección → No es creíble
- Distractor más popular que respuesta correcta → Item inválido
- Distribución aleatoria sin patrón → Pregunte si es clara

---

## 4. PLATAFORMAS EDUCATIVAS (2024-2026)

### 4.1 Canvas LMS

**Soporte de Items:**
- ✅ Opción múltiple, V/F, Respuesta corta, Ensayo
- ✅ Emparejamiento, Ordenamiento
- ✅ Rellenando espacios (con regex)
- ❌ Arrastrar-soltar nativo (requiere plugin)
- ❌ Hotspot (requiere integración)

**Metadata Soportada:**
```json
{
  "question_name": "string",
  "question_text": "html",
  "question_type": "multiple_choice|true_false|short_answer|essay|matching|ordering",
  "points_possible": float,
  "correct_comments": "html",
  "incorrect_comments": "html",
  "neutral_comments": "html",
  "correct_feedback": "html",
  "incorrect_feedback": "html"
}
```

**Limitaciones:**
- Sin metadata de dificultad nativa
- Sin psicometría integrada
- Importación: QTI 1.2 (no soporta QTI 3.0 completo)

### 4.2 Blackboard Learn

**Soporte de Items:**
- ✅ Todos los tipos estándar (MC, V/F, Corta, Ensayo)
- ✅ Hotspot, Arrastrar-soltar
- ✅ Matriz de respuestas
- ✅ Fórmulas/Numeric con tolerancia

**Metadata Avanzada:**
```json
{
  "item_id": "string",
  "item_name": "string",
  "difficulty_level": 1-5,
  "learning_objectives": ["array of LO"],
  "time_limit": "minutes",
  "partial_credit": boolean,
  "show_correct_answer": boolean,
  "randomize_answers": boolean,
  "image_url": "url"
}
```

**Ventajas:**
- Análisis psicométrico integrado (Difficulty, Discrimination)
- Exportación QTI 2.1
- Banco de preguntas robusto

### 4.3 Moodle

**Soporte de Items:**
- ✅ Muy flexible (múltiples plugins)
- ✅ Opción múltiple con multiple respuesta
- ✅ Emparejamiento, Ordenamiento
- ✅ Ensayos con rúbrica integrada
- ✅ Cloze (rellenando espacios)

**Metadata:**
```json
{
  "qtype": "multichoice|truefalse|shortanswer|essay|matching|cloze",
  "name": "string",
  "questiontext": "html",
  "generalfeedback": "html",
  "defaultmark": float,
  "penalty": float,
  "shuffleanswers": boolean,
  "answernumbering": "abc|123|iii|ABCD"
}
```

**Innovación Moodle:**
- Question Bank jerarquizado por categorías
- Análisis estadístico con plugin qbank_statistics

### 4.4 OpenEdX (edX)

**Soporte de Items:**
- ✅ OLX (Open Learning XML) nativo
- ✅ Múltiple elección, V/F, Respuesta numérica
- ✅ Ensayo (evaluación manual + AI)
- ✅ Problema (código, simulación)

**Metadata OpenEdX:**
```xml
<problem>
  <multiplechoiceresponse>
    <choicegroup label="Pregunta" type="MultipleChoice">
      <choice correct="true">Respuesta 1</choice>
      <choice correct="false">Opción A</choice>
    </choicegroup>
  </multiplechoiceresponse>
  <solution>
    <div class="solution-span">
      <p>Explicación...</p>
    </div>
  </solution>
</problem>
```

**Ventaja:** Permite problemas complejos con scripts Python

### 4.5 Coursera

**Soporte de Items:**
- ✅ Opción múltiple, V/F
- ✅ Respuesta corta con key phrases
- ✅ Programación (autograding)
- ✅ Ensayos (peer review + instructor)

**Metadata:**
```json
{
  "question_type": "mc|tf|sa|coding|essay",
  "difficulty": "beginner|intermediate|advanced",
  "estimated_time_minutes": int,
  "learning_objectives": ["array"],
  "hints": ["hint1", "hint2"],
  "solution_explanation": "html"
}
```

**Diferenciador:** Fuerte en peer assessment

### 4.6 Comparativa de Plataformas

| Feature | Canvas | Blackboard | Moodle | OpenEdX | Coursera |
|---------|--------|-----------|--------|---------|----------|
| QTI Import | 1.2 | 2.1 | 2.0+ | No | No |
| Análisis Psicométrico | Básico | Avanzado | Plugin | Básico | Básico |
| Banco de Preguntas | ✓ | ✓✓ | ✓ | ✓ | ✓ |
| Accesibilidad WCAG | AA | AA | AA+ | AA+ | AA |
| API Items | REST | SOAP/REST | REST | GraphQL | REST |
| Dificultad Nativa | ❌ | ✓ | Plugin | ❌ | ✓ |
| Discriminación Nativa | ❌ | ✓ | Plugin | ❌ | ❌ |

---

## 5. COMPOSICIÓN RECOMENDADA DE UN ITEM

### 5.1 Estructura Completa

```json
{
  "metadata": {
    "id": "CERT-CCNA-2024-001",
    "version": "1.0.0",
    "created_date": "2024-01-15T10:00:00Z",
    "modified_date": "2024-02-20T14:30:00Z",
    "created_by": "Dr. Jane Smith",
    "modified_by": "Dr. Jane Smith",
    "status": "published",
    "review_status": "approved_by_sme"
  },

  "pedagogical": {
    "language": "es-MX",
    "subject": "Redes de Computadoras",
    "learning_objectives": [
      "Configurar enrutadores OSPF",
      "Diagnosticar problemas de enrutamiento"
    ],
    "competency_codes": ["NET-ROUTING-001", "NET-OSPF-002"],
    "bloom_level": "apply",
    "time_estimate_seconds": 180,
    "keywords": ["OSPF", "enrutamiento", "redes"]
  },

  "question_content": {
    "stem": {
      "text": "En una red OSPF, ¿cuál es el propósito principal del protocolo de reconocimiento?",
      "image_url": null,
      "attachments": []
    },
    "item_type": "multiple_choice",
    "options": [
      {
        "id": "opt_a",
        "label": "A",
        "text": "Garantizar entrega de paquetes",
        "is_correct": false,
        "feedback": "Eso es función de TCP, no OSPF"
      },
      {
        "id": "opt_b",
        "label": "B",
        "text": "Intercambiar información de topología",
        "is_correct": true,
        "feedback": "✓ Correcto. OSPF usa HELLO packets para descubrir vecinos."
      },
      {
        "id": "opt_c",
        "label": "C",
        "text": "Encriptar tráfico de red",
        "is_correct": false,
        "feedback": "OSPF no encripta directamente; usa IPSec opcionalmente."
      }
    ],
    "scoring": {
      "correct_option_id": "opt_b",
      "points": 1.0,
      "partial_credit": false,
      "negative_marking": false
    }
  },

  "feedback": {
    "correct_answer_feedback": "Excelente. Los routers OSPF intercambian LSA (Link State Advertisements) para construir la topología completa de la red.",
    "incorrect_answer_feedback": "Revisa el funcionamiento de OSPF en la sección 3.2 del manual.",
    "general_feedback": "Este tema es crítico para certificación CCNA. Estudia RFC 2328."
  },

  "psychometric_data": {
    "difficulty_index": 0.68,
    "difficulty_classification": "moderate",
    "discrimination_index": 0.42,
    "point_biserial": 0.38,
    "distractor_analysis": {
      "opt_a": {"selection_rate": 0.12, "effectiveness": "good"},
      "opt_c": {"selection_rate": 0.20, "effectiveness": "good"}
    },
    "total_attempts": 342,
    "correct_count": 232,
    "recommended_action": "Keep. Discriminates well."
  },

  "qa_metadata": {
    "last_review_date": "2024-02-20",
    "last_reviewer": "Dr. Robert Chen (SME)",
    "bias_check_status": "passed",
    "accessibility_wcag": "AA",
    "validation_status": "passed",
    "ready_for_exam": true,
    "review_notes": "Item was piloted with 342 students. Performance metrics are strong. No bias issues detected."
  }
}
```

### 5.2 Ejemplo Minimalista (MÍNIMO VIABLE)

```json
{
  "id": "Q-001",
  "stem": "¿Cuál es la capital de España?",
  "type": "multiple_choice",
  "options": [
    {"label": "A", "text": "Barcelona", "correct": false},
    {"label": "B", "text": "Madrid", "correct": true},
    {"label": "C", "text": "Valencia", "correct": false}
  ],
  "learning_objective": "Geografía de España",
  "difficulty": 1,
  "points": 1
}
```

---

## 6. CONTROL DE CALIDAD

### 6.1 Checklist de Validación Completo

#### **FASE 1: Revisión de Contenido (Antes de Piloting)**

- [ ] **Claridad**
  - [ ] Pregunta no tiene palabras ambiguas
  - [ ] Lectura es apropiada para nivel de estudiante
  - [ ] Pregunta es una sola idea (no compuesta)

- [ ] **Validez de Contenido**
  - [ ] Item alineado a objetivo de aprendizaje específico
  - [ ] Respuesta correcta es internacionalmente aceptada
  - [ ] Sin sesgos demográficos (género, cultura, idioma)
  - [ ] Sin información clasificada/confidencial

- [ ] **Opciones de Respuesta**
  - [ ] Una y SOLO una opción es correcta
  - [ ] Opciones incorrectas son plausibles (errores típicos)
  - [ ] Opciones mutuamente excluyentes
  - [ ] Sin opciones obvias ("Todas las anteriores", "Ninguna")
  - [ ] Opciones similares en longitud
  - [ ] Sin pistas de lenguaje que apunten a respuesta

- [ ] **Formato Técnico**
  - [ ] Item cumple estándar QTI/SCORM
  - [ ] IDs únicos en banco
  - [ ] HTML válido (sin caracteres especiales rotos)
  - [ ] Imágenes comprimen < 500KB cada una
  - [ ] Variables de fórmulas/ecuaciones renderizan correctamente

#### **FASE 2: Revisión por Experto (SME Review)**

- [ ] SME revisa validez académica
- [ ] SME verifica respuesta correcta
- [ ] SME sugiere mejoras en redacción
- [ ] SME asigna nivel Bloom
- [ ] SME asigna dificultad estimada (1-5)

**Plantilla Revisión SME:**
```
Item ID: Q-001
Reviewer: Dr. García
Date: 2024-02-20

Content Validity: ☑ Valid ☐ Minor Issues ☐ Major Issues
Accuracy: ☑ Correct ☐ Needs Fix
Clarity: ☑ Clear ☐ Needs Revision
Bias Risk: ☑ None ☐ Potential ☐ Confirmed
Bloom Level: ☑ Recordar ☐ Comprender ☐ Aplicar ☐ Analizar ☐ Evaluar ☐ Crear
Difficulty: ☑ Easy (1) ☐ Medium (2-3) ☐ Hard (4-5)

Comments:
- Item is technically sound and pedagogically valid
- Suggestion: Add more technical distractors

Recommendation: ✓ Approve for Piloting
```

#### **FASE 3: Piloting (Con Muestra ≥30 Estudiantes)**

- [ ] Item piloted con n ≥ 30 respondentes
- [ ] Datos de respuesta recopilados
- [ ] Análisis psicométrico completado
- [ ] Valores dentro de rangos aceptables:
  - [ ] Difficulty 0.3-0.7
  - [ ] Discrimination > 0.2
  - [ ] Point-biserial > 0.15
  - [ ] Sin opciones con 0% de selección

#### **FASE 4: Análisis Post-Piloting**

- [ ] Generar reporte psicométrico
- [ ] Revisar si item necesita revisión
- [ ] Documentar recomendaciones

**Tabla de Decisión:**

| Dificultad | Discriminación | Acción |
|-----------|----------------|--------|
| 0.3-0.7 | >0.2 | ✓ Publicar |
| 0.2-0.3 o 0.7-0.8 | >0.2 | ✓ Publicar (monitorear) |
| <0.2 o >0.8 | >0.2 | ⚠ Revisar redacción |
| Cualquiera | <0.2 | ❌ Revisar urgente |
| Cualquiera | <0 | ❌ Rechazar (invertido) |

#### **FASE 5: Publicación**

- [ ] Item marcado como "published"
- [ ] Versionamiento iniciado (1.0.0)
- [ ] Fecha de publicación documentada
- [ ] Metadata completa en sistema

### 6.2 Análisis de Sesgo y Fairness

**Dimensiones a Revisar:**

```json
{
  "bias_dimensions": {
    "gender": {
      "check": "¿Item ventaja a un género?",
      "example": "Evitar referencias solo a deportes masculinos",
      "status": "passed"
    },
    "cultural": {
      "check": "¿Asume conocimiento cultural específico?",
      "example": "No usar referencias culturales locales sin contexto",
      "status": "passed"
    },
    "language": {
      "check": "¿Idioma es inclusivo?",
      "example": "Evitar argot local, usar vocabulario estándar",
      "status": "passed"
    },
    "ability": {
      "check": "¿Es accesible para estudiantes con discapacidades?",
      "example": "Texto alt para imágenes, contraste suficiente",
      "status": "needs_review"
    },
    "socioeconomic": {
      "check": "¿Asume contexto económico específico?",
      "example": "Evitar referencias solo a bienes de lujo",
      "status": "passed"
    }
  }
}
```

### 6.3 Validación de Accesibilidad (WCAG 2.1)

```
✓ 1.1.1 Alternativas de Texto (A)
   → Toda imagen tiene alt text descriptivo

✓ 1.3.1 Información y Relaciones (A)
   → Estructura HTML semántica (headings, lists)

✓ 1.4.3 Contraste (AA)
   → Ratio 4.5:1 para texto
   → Ratio 3:1 para elementos gráficos

✓ 1.4.5 Imágenes de Texto (AA)
   → Si es posible, usar texto real

✓ 2.1.1 Teclado (A)
   → Toda funcionalidad accesible sin ratón

✓ 2.4.3 Orden de Foco (A)
   → Tab order lógico

✓ 3.3.2 Etiquetas (A)
   → Inputs tienen labels asociados

✓ 4.1.3 Mensajes de Estado (AA)
   → Usuario notificado de resultado (correcto/incorrecto)
```

---

## 7. CASOS DE USO POR CONTEXTO

### 7.1 Certificaciones Profesionales (CompTIA, Cisco, etc.)

**Contexto:**
- Exámenes de alto riesgo (alta apuesta)
- Validez legal/profesional requerida
- Auditorías externas regulares

**Características de Items:**
```json
{
  "certification": "CompTIA Security+",
  "item_pool": "Item Analysis Report Q2 2024",
  
  "requirements": {
    "validation": "Revisión triple (SME + Psicometra + Legal)",
    "piloting": "Mínimo 500 respondentes",
    "difficulty": "0.40-0.60 (estrecho)",
    "discrimination": "> 0.30 (fuerte)",
    "bias_check": "Análisis formal de DIF (Differential Item Functioning)",
    "security": "Encriptación AES-256, versionamiento estricto"
  },

  "psychometric_rigor": {
    "irt_model": "3PL",
    "equating": "Concurrency / Anchor items",
    "reliability": "Cronbach's α > 0.85",
    "validity_evidence": "Content, Construct, Criterion-related"
  }
}
```

**Ciclo de vida:**
1. Desarrollo por SME (1 mes)
2. Revisión editorial (2 semanas)
3. Piloting formal (1-2 meses, 500+ respondentes)
4. Análisis psicométrico + DIF
5. Item banking (1 año mínimo antes de uso en exam)

### 7.2 Educación Superior (Universidades)

**Contexto:**
- Exámenes de curso
- Evaluación diagnóstica
- Validez moderada

**Características de Items:**
```json
{
  "course": "Biología 101",
  "institution": "Universidad Autónoma",
  
  "requirements": {
    "validation": "Revisión por profesor",
    "piloting": "Opcional (n ≥ 20 si se hace)",
    "difficulty": "0.30-0.80 (flexible)",
    "discrimination": "> 0.15 (aceptable)",
    "feedback": "Obligatorio (explicación de respuesta)",
    "bloom_distribution": "30% Recordar, 40% Comprender, 30% Aplicar+"
  },

  "metadata": {
    "learning_outcomes": ["Explicar mitosis", "Identificar fases"],
    "chapter": "Capítulo 2: Biología Celular",
    "prerequisite_knowledge": "Estructura de célula"
  }
}
```

**Innovación:**
- Learning analytics integrada
- Feedback automático basado en opción elegida
- Rúbricas para ensayos

### 7.3 Formación Corporativa

**Contexto:**
- Compliance training
- Onboarding
- Validez baja a moderada

**Características de Items:**
```json
{
  "company": "Acme Corp",
  "training_type": "Compliance: Data Privacy",
  
  "requirements": {
    "validation": "Revisión por Legal/Compliance",
    "difficulty": "0.70-0.90 (esperado alto)",
    "discrimination": "No crítica",
    "branching": "Rutas adaptativas según respuestas",
    "retry": "Permitido (formativo, no sumativo)",
    "time_limit": "Flexible"
  },

  "scoring": {
    "pass_threshold": 0.80,
    "certificate_issued": true,
    "expires_months": 12
  }
}
```

**Casos de uso:**
- "¿Ha revisado la política de seguridad?" (V/F)
- "En caso de data breach, ¿qué hace primero?" (Secuencia)

### 7.4 Autoaprendizaje (MOOCs, Cursos Online)

**Contexto:**
- Heterogeneous learners
- High volume
- Formative assessment

**Características de Items:**
```json
{
  "platform": "Coursera / Udemy",
  "course": "Machine Learning A-Z",
  
  "requirements": {
    "types": "MC, Coding, Ensayo (peer-graded)",
    "hints": "2-3 hints progresivos",
    "feedback": "Explicación detallada",
    "multiple_attempts": true,
    "penalty_per_attempt": 0.1,
    "branching": "Si incorrecto, videos de refuerzo recomendados"
  },

  "ai_integration": {
    "auto_feedback": "GPT-4 para ensayos",
    "hint_generation": "Basado en respuesta incorrecta",
    "learning_path": "Recomendación siguiente tema"
  }
}
```

---

## 8. RECOMENDACIONES PARA EXAM CREATOR

### 8.1 Campos MÍNIMOS Necesarios

**TIER 1: Absolutamente Esencial**
```json
{
  "id": "string (unique, alphanumeric)",
  "stem": "string (markdown/html)",
  "type": "enum: [multiple_choice, true_false, short_answer, essay, matching, ...]",
  "points": "float >= 0",
  "correct_answer": "string or array",
  "options": [
    {"label": "string", "text": "string", "correct": "boolean"}
  ]
}
```

**TIER 2: Altamente Recomendado**
```json
{
  "learning_objective": "string",
  "difficulty": "int 1-5 or float 0-1",
  "bloom_level": "enum: [remember, understand, apply, analyze, evaluate, create]",
  "feedback_correct": "string",
  "feedback_incorrect": "string",
  "time_estimate_seconds": "int",
  "language": "enum: [es, en, fr, ...]"
}
```

**TIER 3: Para Análisis Avanzado**
```json
{
  "discrimination_index": "float",
  "difficulty_index": "float",
  "point_biserial": "float",
  "total_attempts": "int",
  "correct_count": "int",
  "version": "semver",
  "created_date": "ISO8601",
  "modified_date": "ISO8601"
}
```

### 8.2 Validaciones a Implementar

```python
class ItemValidator:
    """Validaciones que Exam Creator DEBE ejecutar"""
    
    def validate_stem(self) -> List[ValidationError]:
        """
        - No vacío
        - Length 10-500 caracteres
        - Sin caracteres de control
        - Sin HTML malformado
        """
    
    def validate_options(self) -> List[ValidationError]:
        """
        - Mínimo 2 opciones (V/F) o 4 (MC)
        - Máximo 10 opciones
        - Una única opción correcta (si SC)
        - Opciones únicas (sin duplicados)
        - No todas correctas / todas incorrectas
        """
    
    def validate_type_compatibility(self) -> List[ValidationError]:
        """
        - Tipo V/F: Máximo 2 opciones
        - Matching: 4-10 pares
        - Ensayo: Sin opciones
        """
    
    def validate_metadata(self) -> List[ValidationError]:
        """
        - ID único en banco
        - Bloom_level válido si presente
        - Difficulty 1-5 o 0-1 (consistente)
        - Language en ISO 639-1
        """
    
    def validate_accessibility(self) -> List[ValidationError]:
        """
        - Imágenes tienen alt text
        - Contraste suficiente
        - Estructura HTML semántica
        """
```

### 8.3 Formato de Exportación/Importación

**Opción 1: QTI 3.0 (Estándar Universal)**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<assessmentItem xmlns="http://www.imsglobal.org/xsd/imsqti_v3p0"
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://www.imsglobal.org/xsd/imsqti_v3p0..."
                identifier="Q-001" title="Biology Question">
  <!-- Contenido completo del item -->
</assessmentItem>
```

**Opción 2: JSON (Más moderno, Exam Creator nativo)**
```json
{
  "$schema": "https://examcreator.io/schemas/item-v1.0.json",
  "id": "Q-001",
  // ... campos ...
}
```

**Opción 3: CSV (Para bulk import de items simples)**
```csv
id,stem,type,option_a,option_b,option_c,correct_option,points,learning_objective
Q-001,¿Capital de Francia?,multiple_choice,Barcelona,Madrid,Valencia,option_b,1,Geography
```

### 8.4 API de Items (REST Endpoints)

```
# CRUD Operaciones

POST /api/v1/items
  → Crear nuevo item
  → Request: Item JSON
  → Response: {id, version, created_date}

GET /api/v1/items/{id}
  → Obtener item específico
  → Response: Item JSON completo

PUT /api/v1/items/{id}
  → Actualizar item
  → Incrementa version automáticamente
  → Response: Item actualizado

DELETE /api/v1/items/{id}
  → Eliminar item (soft delete)
  → Status: "archived"

# Operaciones en Lote

POST /api/v1/items/bulk-import
  → Importar 100-1000 items
  → Request: Array[Item] o archivo QTI
  → Response: Import report con errores

GET /api/v1/items
  → Listar items con filtros
  → Params: ?learning_objective=X&difficulty=Y&type=Z
  → Response: Paginated array

# Análisis Psicométrico

POST /api/v1/items/{id}/analyze
  → Trigger análisis post-piloting
  → Request: {responses: [{respondent_id, selected_option}]}
  → Response: {difficulty_index, discrimination_index, ...}

GET /api/v1/items/{id}/psychometrics
  → Obtener datos psicométricos
  → Response: Psychometric data objeto
```

### 8.5 Ejemplo Completo: Crear Item vía API

```bash
curl -X POST https://api.examcreator.io/v1/items \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "CERT-2024-Q001",
    "stem": "¿Cuál es el puerto default de SSH?",
    "type": "multiple_choice",
    "options": [
      {"label": "A", "text": "20", "correct": false},
      {"label": "B", "text": "22", "correct": true},
      {"label": "C", "text": "443", "correct": false}
    ],
    "points": 1,
    "learning_objective": "Configurar servicios SSH",
    "difficulty": 2,
    "bloom_level": "remember",
    "feedback_correct": "Correcto. Puerto 22 es estándar para SSH.",
    "feedback_incorrect": "Revisa la documentación SSH."
  }'
```

**Response:**
```json
{
  "id": "CERT-2024-Q001",
  "version": "1.0.0",
  "status": "draft",
  "created_date": "2024-04-16T18:00:00Z",
  "url": "https://api.examcreator.io/v1/items/CERT-2024-Q001"
}
```

---

## 9. ROADMAP: PRÓXIMAS GENERACIONES (2025-2026)

### Tendencias Emergentes:

1. **AI-Powered Item Generation**
   - Generar opciones plausibles automáticamente
   - Validar sesgo con modelos NLP

2. **Adaptive Testing (CAT)**
   - Items servidos según habilidad estimada
   - Test más corto, igual confiabilidad

3. **Competency-Based Assessment**
   - Items mapean directamente a competencias OER/xAPI
   - No solo conocimiento, sino aplicabilidad

4. **Blockchain Credentials**
   - Items auditables e inmutables
   - Verificación de integridad de examen

5. **Learning Analytics**
   - Integración con LMS para feedback en tiempo real
   - Predictive analytics: "estudiante en riesgo"

---

## REFERENCIAS & ESTÁNDARES

### Organismos de Estandarización:
- **IMS Global**: www.imsglobal.org (QTI, SCORM, xAPI)
- **IEEE LTSC**: standards.ieee.org/standard/1484_1_2020.html
- **ISO**: iso.org (ISO 19796-1, ISO 9001)
- **NIST**: nist.gov (ciberseguridad educativa)

### Normas Relevantes:
- IMS QTI 3.0: https://www.imsglobal.org/spec/qti/v3p0/
- SCORM 2004: https://scorm.com/
- xAPI 1.0.3: https://xapi.com/
- ISO 19796-1:2017: Information technology for learning, education and training
- WCAG 2.1: https://www.w3.org/WAI/WCAG21/quickref/

### Literatura Académica:
- **Item Response Theory**: Baker, F.B. (2001). "The Basics of Item Response Theory"
- **Bloom's Taxonomy**: Anderson, L.W. & Krathwohl, D.R. (2001) "A Taxonomy for Learning, Teaching, and Assessing"
- **Classical Test Theory**: Crocker, L. & Algina, J. (1986). "Introduction to Classical & Modern Test Theory"

---

**Documento compilado:** 2024-04-16
**Versión:** 1.0.0
**Estado:** Listo para diseño de Exam Creator
