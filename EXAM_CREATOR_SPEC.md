# Exam Creator - Especificación Técnica de Items
## Propuesta de Estructura de Datos & Validaciones

---

## 1. MODELO DE DATOS (JSON Schema)

### 1.1 Item Base Schema

```json
{
  "$schema": "https://examcreator.io/schemas/item-v1.0.json",
  "$id": "https://examcreator.io/schemas/item-v1.0.json",
  "type": "object",
  "title": "Assessment Item Schema",
  "description": "Item educativo con metadata completa para exámenes digitales",
  
  "required": ["id", "stem", "type", "points", "options"],
  
  "properties": {
    
    "id": {
      "type": "string",
      "pattern": "^[A-Za-z0-9_-]{3,50}$",
      "description": "Identificador único del item (ej: Q-001, CERT-2024-OSPF-01)",
      "examples": ["Q-001", "BIO-101-CH2-Q5", "CERT-CCNA-2024-001"]
    },
    
    "version": {
      "type": "string",
      "pattern": "^\\d+\\.\\d+\\.\\d+$",
      "default": "1.0.0",
      "description": "Versión semántica (MAJOR.MINOR.PATCH)"
    },
    
    "status": {
      "type": "string",
      "enum": ["draft", "review", "published", "archived"],
      "default": "draft",
      "description": "Estado del item en ciclo de vida"
    },
    
    "language": {
      "type": "string",
      "pattern": "^[a-z]{2}(-[A-Z]{2})?$",
      "default": "es",
      "description": "ISO 639-1 language code (es, en, fr, etc.)",
      "examples": ["es", "es-MX", "en", "en-US", "fr"]
    },
    
    "stem": {
      "type": "object",
      "description": "Contenido principal de la pregunta",
      "required": ["text"],
      "properties": {
        "text": {
          "type": "string",
          "minLength": 10,
          "maxLength": 2000,
          "description": "Texto de la pregunta (markdown o plain text)"
        },
        "html": {
          "type": "string",
          "description": "Versión HTML renderizada"
        },
        "image": {
          "type": "object",
          "properties": {
            "url": {"type": "string", "format": "uri"},
            "alt_text": {"type": "string", "description": "Texto alternativo (accesibilidad)"},
            "width": {"type": "integer"},
            "height": {"type": "integer"}
          }
        },
        "attachments": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "filename": {"type": "string"},
              "url": {"type": "string", "format": "uri"},
              "type": {"type": "string", "enum": ["pdf", "doc", "xlsx", "image"]}
            }
          }
        }
      }
    },
    
    "type": {
      "type": "string",
      "enum": [
        "multiple_choice",
        "true_false",
        "short_answer",
        "essay",
        "matching",
        "ordering",
        "fill_blank",
        "hotspot",
        "drag_drop",
        "numeric",
        "matrix",
        "cloze"
      ],
      "description": "Tipo de pregunta"
    },
    
    "options": {
      "type": "array",
      "minItems": 2,
      "maxItems": 10,
      "description": "Opciones de respuesta",
      "items": {
        "type": "object",
        "required": ["id", "text"],
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^[A-Za-z0-9_]{2,10}$",
            "description": "Identificador único de opción (opt_a, opt_1, etc.)"
          },
          "label": {
            "type": "string",
            "description": "Letra o número mostrado al usuario (A, B, C, 1, 2, 3)"
          },
          "text": {
            "type": "string",
            "minLength": 2,
            "maxLength": 500,
            "description": "Contenido de la opción"
          },
          "is_correct": {
            "type": "boolean",
            "description": "¿Es esta la respuesta correcta?"
          },
          "feedback": {
            "type": "string",
            "description": "Feedback específico si se elige esta opción"
          }
        }
      }
    },
    
    "scoring": {
      "type": "object",
      "properties": {
        "points": {
          "type": "number",
          "minimum": 0,
          "default": 1
        },
        "partial_credit": {
          "type": "boolean",
          "default": false,
          "description": "¿Soporta crédito parcial?"
        },
        "scoring_rule": {
          "type": "object",
          "description": "Regla personalizada de puntuación",
          "properties": {
            "type": "enum": ["all_or_nothing", "partial", "weighted"],
            "correct_points": {"type": "number"},
            "partial_weights": {"type": "object"}
          }
        }
      }
    },
    
    "feedback": {
      "type": "object",
      "properties": {
        "correct_feedback": {
          "type": "string",
          "description": "Feedback cuando respuesta es correcta"
        },
        "incorrect_feedback": {
          "type": "string",
          "description": "Feedback genérico para respuestas incorrectas"
        },
        "general_feedback": {
          "type": "string",
          "description": "Feedback mostrado siempre"
        },
        "show_correct_answer": {
          "type": "boolean",
          "default": true,
          "description": "¿Mostrar respuesta correcta después?"
        }
      }
    },
    
    "pedagogical": {
      "type": "object",
      "properties": {
        "learning_objectives": {
          "type": "array",
          "items": {"type": "string"},
          "description": "Objetivos de aprendizaje que mide"
        },
        "competency_codes": {
          "type": "array",
          "items": {"type": "string"},
          "description": "Códigos de competencia (ej: STEM-001)"
        },
        "subject": {
          "type": "string",
          "description": "Materia o disciplina (Biología, Redes, etc.)"
        },
        "bloom_level": {
          "type": "string",
          "enum": ["remember", "understand", "apply", "analyze", "evaluate", "create"],
          "description": "Taxonomía de Bloom revisada"
        },
        "difficulty_estimated": {
          "type": "integer",
          "minimum": 1,
          "maximum": 5,
          "description": "Dificultad estimada (1=muy fácil, 5=muy difícil)"
        },
        "time_estimate_seconds": {
          "type": "integer",
          "minimum": 10,
          "maximum": 900,
          "description": "Tiempo estimado para responder"
        },
        "keywords": {
          "type": "array",
          "items": {"type": "string"},
          "description": "Tags para búsqueda"
        }
      }
    },
    
    "psychometric": {
      "type": "object",
      "description": "Datos psicométricos POST-piloting",
      "properties": {
        "difficulty_index": {
          "type": "number",
          "minimum": 0,
          "maximum": 1,
          "description": "P-value: proporción que acierta"
        },
        "discrimination_index": {
          "type": "number",
          "minimum": -1,
          "maximum": 1,
          "description": "D-value: capacidad discriminativa"
        },
        "point_biserial": {
          "type": "number",
          "minimum": -1,
          "maximum": 1,
          "description": "Correlación item-total"
        },
        "distractor_effectiveness": {
          "type": "object",
          "additionalProperties": {"type": "number"},
          "description": "% de selección para cada distractor"
        },
        "total_attempts": {
          "type": "integer",
          "description": "Total de respuestas recopiladas"
        },
        "correct_count": {
          "type": "integer",
          "description": "Total de respuestas correctas"
        },
        "recommended_action": {
          "type": "string",
          "enum": ["keep", "monitor", "revise", "reject"],
          "description": "Recomendación post-análisis"
        }
      }
    },
    
    "metadata": {
      "type": "object",
      "properties": {
        "created_date": {
          "type": "string",
          "format": "date-time",
          "description": "Fecha de creación (ISO 8601)"
        },
        "modified_date": {
          "type": "string",
          "format": "date-time",
          "description": "Última modificación"
        },
        "created_by": {
          "type": "string",
          "description": "Usuario que creó el item"
        },
        "modified_by": {
          "type": "string",
          "description": "Último usuario que modificó"
        },
        "last_review_date": {
          "type": "string",
          "format": "date",
          "description": "Última fecha de revisión SME"
        },
        "last_reviewer": {
          "type": "string",
          "description": "SME que hizo última revisión"
        },
        "review_notes": {
          "type": "string",
          "description": "Notas/comentarios del revisor"
        },
        "bias_check_status": {
          "type": "string",
          "enum": ["not_checked", "pending", "passed", "needs_review", "flagged"],
          "description": "Estado de revisión de sesgo"
        },
        "accessibility_wcag": {
          "type": "string",
          "enum": ["A", "AA", "AAA", "not_tested"],
          "description": "Nivel WCAG alcanzado"
        },
        "validation_status": {
          "type": "string",
          "enum": ["passed", "warnings", "errors"],
          "description": "Resultado de validación técnica"
        },
        "validation_messages": {
          "type": "array",
          "items": {"type": "string"},
          "description": "Errores/advertencias de validación"
        }
      }
    }
  }
}
```

### 1.2 Ejemplo Completo en JSON

```json
{
  "id": "CERT-CCNA-2024-OSPF-001",
  "version": "1.0.1",
  "status": "published",
  "language": "es-MX",
  
  "stem": {
    "text": "En una red OSPF, ¿cuál es el propósito principal del protocolo HELLO?",
    "image": {
      "url": "https://images.examcreator.io/ospf-network.png",
      "alt_text": "Diagrama de red OSPF con 3 routers"
    }
  },
  
  "type": "multiple_choice",
  
  "options": [
    {
      "id": "opt_a",
      "label": "A",
      "text": "Garantizar entrega ordenada de paquetes",
      "is_correct": false,
      "feedback": "Eso es función de TCP, no OSPF. OSPF es un protocolo de enrutamiento de capa 3."
    },
    {
      "id": "opt_b",
      "label": "B",
      "text": "Intercambiar información de topología entre routers vecinos",
      "is_correct": true,
      "feedback": "✓ Correcto. HELLO es usado para descubrir vecinos y mantener adyacencias OSPF."
    },
    {
      "id": "opt_c",
      "label": "C",
      "text": "Encriptar el tráfico de enrutamiento",
      "is_correct": false,
      "feedback": "OSPF no encripta por defecto. Seguridad se proporciona mediante IPSec en la capa 3."
    }
  ],
  
  "scoring": {
    "points": 1,
    "partial_credit": false,
    "scoring_rule": {
      "type": "all_or_nothing",
      "correct_points": 1
    }
  },
  
  "feedback": {
    "correct_feedback": "Excelente respuesta. Los routers OSPF intercambian paquetes HELLO cada 10 segundos (por defecto) para descubrir y mantener adyacencias con vecinos directamente conectados.",
    "incorrect_feedback": "Por favor, revisa la sección 3.2 'OSPF Neighbor Discovery' en el material de estudio.",
    "general_feedback": "Este tema es crítico para la certificación CCNA. RFC 2328 contiene la especificación completa.",
    "show_correct_answer": true
  },
  
  "pedagogical": {
    "learning_objectives": [
      "Explicar el proceso de descubrimiento de vecinos en OSPF",
      "Identificar el propósito de paquetes HELLO"
    ],
    "competency_codes": ["NET-ROUTING-001", "NET-OSPF-002"],
    "subject": "Redes de Computadoras",
    "bloom_level": "understand",
    "difficulty_estimated": 2,
    "time_estimate_seconds": 90,
    "keywords": ["OSPF", "HELLO", "enrutamiento dinámico", "protocolos IGP"]
  },
  
  "psychometric": {
    "difficulty_index": 0.68,
    "discrimination_index": 0.42,
    "point_biserial": 0.38,
    "distractor_effectiveness": {
      "opt_a": 0.12,
      "opt_c": 0.20
    },
    "total_attempts": 342,
    "correct_count": 232,
    "recommended_action": "keep"
  },
  
  "metadata": {
    "created_date": "2024-01-15T10:00:00Z",
    "modified_date": "2024-02-20T14:30:00Z",
    "created_by": "dr-jane-smith",
    "modified_by": "dr-jane-smith",
    "last_review_date": "2024-02-20",
    "last_reviewer": "dr-robert-chen",
    "review_notes": "Item piloted with 342 students. Performance metrics are strong. No bias issues detected. Approved for production use.",
    "bias_check_status": "passed",
    "accessibility_wcag": "AA",
    "validation_status": "passed",
    "validation_messages": []
  }
}
```

---

## 2. VALIDACIONES A IMPLEMENTAR

### 2.1 Validador Core (TypeScript)

```typescript
interface ValidationError {
  field: string;
  severity: "error" | "warning" | "info";
  message: string;
  suggestion?: string;
}

class ItemValidator {
  validate(item: Item): ValidationError[] {
    const errors: ValidationError[] = [];
    
    // ID
    if (!item.id || !/^[A-Za-z0-9_-]{3,50}$/.test(item.id)) {
      errors.push({
        field: "id",
        severity: "error",
        message: "ID debe tener 3-50 caracteres alfanuméricos",
        suggestion: "Usa formato: Q-001, BIO-101-Q5, CERT-2024-001"
      });
    }
    
    // Unicidad de ID (requiere DB check)
    if (await this.idExists(item.id)) {
      errors.push({
        field: "id",
        severity: "error",
        message: `ID '${item.id}' ya existe en el banco`
      });
    }
    
    // Stem
    if (!item.stem?.text || item.stem.text.length < 10) {
      errors.push({
        field: "stem.text",
        severity: "error",
        message: "Pregunta debe tener mínimo 10 caracteres"
      });
    }
    
    if (item.stem.text.length > 2000) {
      errors.push({
        field: "stem.text",
        severity: "warning",
        message: "Pregunta es muy larga (>2000 caracteres). Considera simplificar."
      });
    }
    
    // Type
    const validTypes = [
      "multiple_choice", "true_false", "short_answer", "essay",
      "matching", "ordering", "fill_blank", "hotspot", "drag_drop",
      "numeric", "matrix", "cloze"
    ];
    
    if (!validTypes.includes(item.type)) {
      errors.push({
        field: "type",
        severity: "error",
        message: `Tipo '${item.type}' no es válido`
      });
    }
    
    // Validar options según type
    this.validateOptions(item, errors);
    
    // Scoring
    if (item.scoring?.points < 0) {
      errors.push({
        field: "scoring.points",
        severity: "error",
        message: "Puntos no pueden ser negativos"
      });
    }
    
    // Pedagogical
    if (item.pedagogical?.bloom_level) {
      const validBloom = ["remember", "understand", "apply", "analyze", "evaluate", "create"];
      if (!validBloom.includes(item.pedagogical.bloom_level)) {
        errors.push({
          field: "pedagogical.bloom_level",
          severity: "error",
          message: "Nivel Bloom no es válido"
        });
      }
    }
    
    if (item.pedagogical?.difficulty_estimated) {
      if (item.pedagogical.difficulty_estimated < 1 || item.pedagogical.difficulty_estimated > 5) {
        errors.push({
          field: "pedagogical.difficulty_estimated",
          severity: "error",
          message: "Dificultad debe estar entre 1 y 5"
        });
      }
    }
    
    // Accessibility
    this.validateAccessibility(item, errors);
    
    return errors;
  }
  
  private validateOptions(item: Item, errors: ValidationError[]): void {
    const minOptions = item.type === "true_false" ? 2 : 4;
    
    if (!item.options || item.options.length < minOptions) {
      errors.push({
        field: "options",
        severity: "error",
        message: `${item.type} requiere mínimo ${minOptions} opciones`
      });
      return;
    }
    
    if (item.options.length > 10) {
      errors.push({
        field: "options",
        severity: "warning",
        message: "Más de 10 opciones puede confundir al estudiante"
      });
    }
    
    // Verificar que hay al menos una opción correcta
    const correctCount = item.options.filter(o => o.is_correct).length;
    
    if (item.type === "multiple_choice" && correctCount !== 1) {
      errors.push({
        field: "options",
        severity: "error",
        message: `Multiple choice debe tener exactamente 1 opción correcta (encontradas ${correctCount})`
      });
    }
    
    if (item.type === "true_false" && correctCount !== 1) {
      errors.push({
        field: "options",
        severity: "error",
        message: "V/F debe tener exactamente 1 opción correcta"
      });
    }
    
    // Revisar duplicados
    const texts = item.options.map(o => o.text.toLowerCase());
    const duplicates = texts.filter((v, i) => texts.indexOf(v) !== i);
    
    if (duplicates.length > 0) {
      errors.push({
        field: "options",
        severity: "warning",
        message: `Opciones duplicadas encontradas: ${duplicates.join(", ")}`
      });
    }
    
    // Revisar pistas obvias
    item.options.forEach((opt, i) => {
      if (opt.is_correct && opt.text.length > item.options
        .filter(o => !o.is_correct)
        .map(o => o.text.length)
        .reduce((a, b) => Math.max(a, b), 0) * 1.5) {
        errors.push({
          field: `options[${i}].text`,
          severity: "warning",
          message: "Opción correcta es notoriamente más larga que distractores. Revisa si hay pista."
        });
      }
    });
  }
  
  private validateAccessibility(item: Item, errors: ValidationError[]): void {
    // Verificar alt text en imágenes
    if (item.stem?.image && !item.stem.image.alt_text) {
      errors.push({
        field: "stem.image.alt_text",
        severity: "error",
        message: "Las imágenes deben tener texto alternativo (WCAG 1.1.1)"
      });
    }
    
    // Verificar que hay metadata mínima
    if (!item.language) {
      errors.push({
        field: "language",
        severity: "warning",
        message: "Especifica idioma del item"
      });
    }
  }
}
```

### 2.2 Checklist de Validación Pre-Publicación

```javascript
const PRE_PUBLICATION_CHECKLIST = {
  "Contenido": {
    "Pregunta clara": { validator: checkClarityScore, threshold: 0.7 },
    "Una respuesta correcta": { validator: checkOneCorrect },
    "Distractores plausibles": { validator: checkDistractorPlausibility },
    "Sin pistas evidentes": { validator: checkForObviousCues },
    "Sin errores ortográficos": { validator: checkSpelling }
  },
  
  "Técnico": {
    "ID único": { validator: checkIdUnique },
    "Metadata completa": { validator: checkMetadataComplete },
    "HTML válido": { validator: validateHTML },
    "Imágenes < 500KB": { validator: checkImageSizes },
    "Fórmulas renderizan": { validator: testFormulaRendering }
  },
  
  "Pedagógico": {
    "Alineado a objetivo": { validator: checkLearningObjectiveAlignment },
    "Bloom level válido": { validator: validateBloomLevel },
    "Sin sesgo cultural": { validator: detectCulturalBias, threshold: 0.8 },
    "Sin sesgo de género": { validator: detectGenderBias, threshold: 0.8 },
    "Accesible (WCAG AA)": { validator: checkAccessibility }
  },
  
  "Psicométrico": {
    "Pilotado (n≥30)": { validator: checkPilotSize },
    "Dificultad 0.3-0.7": { validator: checkDifficulty },
    "Discriminación > 0.2": { validator: checkDiscrimination },
    "Point-biserial > 0.15": { validator: checkPointBiserial }
  }
};
```

---

## 3. FLUJO DE IMPLEMENTACIÓN (Roadmap)

### FASE 1: MVP (v0.1) - Básico pero Funcional

**Tiempo estimado:** 4-6 semanas

```json
{
  "features": [
    "CRUD básico de items",
    "Tipos: MC, V/F, Respuesta corta",
    "Validación de estructura JSON",
    "Almacenamiento en BD (PostgreSQL)",
    "API REST CRUD",
    "Exportación QTI 2.1"
  ],
  
  "schema_simplified": {
    "id": "string (required)",
    "stem": "string (required)",
    "type": "enum (required)",
    "options": "array (required)",
    "correct_answer": "string (required)",
    "points": "number (default: 1)",
    "learning_objective": "string"
  },
  
  "validations": [
    "ID único",
    "Stem no vacío",
    "Una respuesta correcta",
    "Options no vacías"
  ]
}
```

### FASE 2: Core (v1.0) - Profesional

**Tiempo estimado:** 8-10 semanas

```json
{
  "features": [
    "Todos los tipos de pregunta",
    "Metadata pedagógica completa",
    "Validaciones avanzadas",
    "Análisis psicométrico básico",
    "Banco de preguntas jerárquico",
    "Importación bulk (CSV/QTI)",
    "Versionamiento automático"
  ],
  
  "schema_full": "Completo como se define en sección 1.1",
  
  "validations": [
    "Todas las de FASE 1",
    "Validaciones pedagógicas (Bloom, dificultad)",
    "Validaciones de accesibilidad (WCAG AA)",
    "Detección básica de sesgo",
    "Análisis de distractores post-piloting"
  ]
}
```

### FASE 3: Advanced (v2.0) - Inteligente

**Tiempo estimado:** 12-16 semanas

```json
{
  "features": [
    "AI-powered feedback generation",
    "Análisis psicométrico avanzado (IRT)",
    "Detección automática de sesgo (NLP)",
    "Sugerencias de mejora con IA",
    "Integración con LMS (Canvas, Moodle)",
    "CAT (Adaptive Testing) support",
    "Analytics en tiempo real"
  ],
  
  "ai_capabilities": [
    "Generar distractores plausibles",
    "Detectar ambigüedad en pregunta",
    "Sugerir mejor redacción",
    "Comparar items similares",
    "Predecir dificultad"
  ]
}
```

---

## 4. BASE DE DATOS (PostgreSQL Schema)

```sql
-- Tabla principal de items
CREATE TABLE items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  item_code VARCHAR(50) UNIQUE NOT NULL,
  version VARCHAR(10) NOT NULL DEFAULT '1.0.0',
  status VARCHAR(20) DEFAULT 'draft',
  language VARCHAR(10) DEFAULT 'es',
  
  -- Contenido
  stem_text TEXT NOT NULL,
  stem_html TEXT,
  stem_image_url VARCHAR(500),
  
  type VARCHAR(30) NOT NULL,
  points DECIMAL(5, 2) DEFAULT 1.0,
  time_estimate_sec INT,
  
  -- Pedagogía
  learning_objectives TEXT[],
  competency_codes TEXT[],
  subject VARCHAR(100),
  bloom_level VARCHAR(20),
  difficulty_estimated INT CHECK (difficulty_estimated >= 1 AND difficulty_estimated <= 5),
  
  -- Psicometría
  difficulty_index DECIMAL(3, 2),
  discrimination_index DECIMAL(3, 2),
  point_biserial DECIMAL(3, 2),
  total_attempts INT DEFAULT 0,
  correct_count INT DEFAULT 0,
  
  -- Metadata
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  modified_by UUID REFERENCES users(id),
  modified_at TIMESTAMPTZ DEFAULT NOW(),
  last_reviewer_id UUID REFERENCES users(id),
  last_reviewed_at DATE,
  review_notes TEXT,
  
  -- QA
  bias_check_status VARCHAR(20),
  accessibility_wcag VARCHAR(5),
  validation_status VARCHAR(20),
  validation_messages TEXT[],
  
  -- Flags
  is_active BOOLEAN DEFAULT true,
  is_published BOOLEAN DEFAULT false
);

-- Tabla de opciones
CREATE TABLE item_options (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  item_id UUID NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  option_code VARCHAR(20) NOT NULL,
  label VARCHAR(5),
  text VARCHAR(500) NOT NULL,
  is_correct BOOLEAN NOT NULL,
  feedback VARCHAR(500),
  
  UNIQUE(item_id, option_code)
);

-- Tabla de respuestas (para recolectar datos de piloting)
CREATE TABLE item_responses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  item_id UUID NOT NULL REFERENCES items(id),
  respondent_id UUID NOT NULL,
  selected_option_id UUID REFERENCES item_options(id),
  is_correct BOOLEAN,
  time_spent_sec INT,
  responded_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabla de versiones
CREATE TABLE item_versions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  item_id UUID NOT NULL REFERENCES items(id),
  version VARCHAR(10) NOT NULL,
  item_snapshot JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  created_by UUID REFERENCES users(id),
  change_reason VARCHAR(500),
  
  UNIQUE(item_id, version)
);

-- Índices para performance
CREATE INDEX idx_items_status ON items(status);
CREATE INDEX idx_items_type ON items(type);
CREATE INDEX idx_items_bloom ON items(bloom_level);
CREATE INDEX idx_items_subject ON items(subject);
CREATE INDEX idx_items_created_by ON items(created_by);
CREATE INDEX idx_item_responses_item ON item_responses(item_id);
CREATE INDEX idx_item_responses_respondent ON item_responses(respondent_id);
```

---

## 5. API ENDPOINTS

### 5.1 CRUD Operaciones

```
POST /api/v1/items
  Crear nuevo item
  
  Request:
  {
    "id": "Q-001",
    "stem": { "text": "..." },
    "type": "multiple_choice",
    "options": [...],
    ...
  }
  
  Response (201):
  {
    "id": "Q-001",
    "version": "1.0.0",
    "status": "draft",
    "created_at": "2024-04-16T18:00:00Z"
  }

---

GET /api/v1/items/{id}
  Obtener item específico
  
  Response (200):
  {
    "id": "Q-001",
    "stem": {...},
    "options": [...],
    ...
  }

---

PUT /api/v1/items/{id}
  Actualizar item (incrementa version automáticamente)
  
  Request:
  {
    "stem": { "text": "Pregunta mejorada..." }
  }
  
  Response (200):
  {
    "id": "Q-001",
    "version": "1.0.1",  // ← Incrementado automáticamente
    "modified_at": "2024-04-16T19:00:00Z"
  }

---

DELETE /api/v1/items/{id}
  Eliminar item (soft delete, solo marca como archived)
  
  Response (204): No content

---

PATCH /api/v1/items/{id}/status
  Cambiar estado de item
  
  Request:
  {
    "status": "published",
    "review_notes": "Aprobado por Dr. García"
  }
  
  Response (200): Item actualizado

---

GET /api/v1/items
  Listar items con filtros y paginación
  
  Query params:
  - page=1, limit=20
  - type=multiple_choice
  - status=published
  - learning_objective=X
  - difficulty=2
  - bloom_level=apply
  - subject=Biología
  - created_by=user-id
  - search=fotosíntesis (búsqueda full-text)
  
  Response (200):
  {
    "items": [...],
    "total": 1250,
    "page": 1,
    "limit": 20
  }

---

POST /api/v1/items/bulk-import
  Importar items en lote (CSV o QTI)
  
  Request:
  - Form data con archivo (multipart/form-data)
  - Format: file (CSV/QTI), language (es/en), subject (opcional)
  
  Response (202 - Accepted):
  {
    "job_id": "import-2024-04-16-001",
    "status": "processing",
    "estimated_completion": "2024-04-16T19:30:00Z"
  }

---

GET /api/v1/items/import-status/{job_id}
  Obtener estado de importación
  
  Response (200):
  {
    "job_id": "import-2024-04-16-001",
    "status": "completed",
    "total_items": 50,
    "successful": 48,
    "errors": [
      {
        "row": 5,
        "item_code": "Q-005",
        "error": "Dificultad debe estar entre 1 y 5"
      }
    ]
  }
```

### 5.2 Operaciones Psicométricas

```
POST /api/v1/items/{id}/analyze
  Trigger análisis psicométrico post-piloting
  
  Request:
  {
    "responses": [
      {
        "respondent_id": "user-1",
        "selected_option": "opt_b",
        "time_spent_seconds": 120
      },
      { "respondent_id": "user-2", "selected_option": "opt_a", "time_spent_seconds": 45 },
      ...
    ]
  }
  
  Response (200):
  {
    "difficulty_index": 0.68,
    "discrimination_index": 0.42,
    "point_biserial": 0.38,
    "distractor_analysis": {...},
    "recommended_action": "keep",
    "recommendations": ["Distractor C no es plausible"]
  }

---

GET /api/v1/items/{id}/psychometrics
  Obtener datos psicométricos guardados
  
  Response (200):
  {
    "difficulty_index": 0.68,
    "discrimination_index": 0.42,
    ...
  }

---

GET /api/v1/items/psychometrics/report
  Reporte psicométrico agregado
  
  Query params:
  - type=multiple_choice (opcional)
  - subject=Biología (opcional)
  - status=published (opcional)
  
  Response (200):
  {
    "total_items": 150,
    "avg_difficulty": 0.55,
    "avg_discrimination": 0.28,
    "items_below_threshold": [
      { "id": "Q-001", "discrimination": 0.18, "action": "review" }
    ]
  }
```

### 5.3 Operaciones de Validación

```
POST /api/v1/items/validate
  Validar un item sin guardarlo
  
  Request:
  {
    "id": "Q-test",
    "stem": { "text": "..." },
    ...
  }
  
  Response (200):
  {
    "valid": false,
    "errors": [
      {
        "field": "stem.text",
        "severity": "error",
        "message": "Pregunta debe tener mínimo 10 caracteres"
      },
      {
        "field": "options",
        "severity": "error",
        "message": "Multiple choice requiere mínimo 4 opciones"
      }
    ],
    "warnings": [
      {
        "field": "options[1].text",
        "severity": "warning",
        "message": "Opción correcta es mucho más larga que distractores"
      }
    ]
  }

---

POST /api/v1/items/{id}/check-bias
  Detectar sesgo potencial en item (requiere AI/NLP)
  
  Response (200):
  {
    "bias_score": 0.15,
    "status": "passed",  // < 0.3 = passed, 0.3-0.6 = review, > 0.6 = flagged
    "dimensions": {
      "gender": { "score": 0.05, "status": "passed" },
      "cultural": { "score": 0.25, "status": "passed" },
      "ability": { "score": 0.08, "status": "passed" }
    }
  }

---

POST /api/v1/items/{id}/accessibility-check
  Verificar conformidad WCAG
  
  Response (200):
  {
    "wcag_level": "AA",
    "issues": [
      {
        "level": "A",
        "issue": "1.1.1 Text Alternatives",
        "status": "passed"
      }
    ]
  }
```

### 5.4 Operaciones de Exportación

```
GET /api/v1/items/{id}/export
  Exportar item individual
  
  Query params:
  - format=qti | json | csv
  
  Response (200):
  Archivo descargado

---

POST /api/v1/items/bulk-export
  Exportar múltiples items
  
  Request:
  {
    "item_ids": ["Q-001", "Q-002", "Q-003"],
    "format": "qti",  // qti | json | csv
    "include_psychometrics": true
  }
  
  Response (200):
  Archivo ZIP descargado

---

GET /api/v1/exams/{exam_id}/items/export
  Exportar todos los items de un examen
  
  Query params:
  - format=qti
  
  Response (200):
  Archivo QTI con todos los items del examen
```

---

## 6. ESTRUCTURA DE CARPETAS (Backend)

```
exam-creator-backend/
├── src/
│   ├── models/
│   │   ├── Item.ts
│   │   ├── ItemOption.ts
│   │   ├── ItemResponse.ts
│   │   └── ValidationError.ts
│   ├── services/
│   │   ├── ItemService.ts          # CRUD
│   │   ├── ValidationService.ts    # Validaciones
│   │   ├── PsychometricService.ts  # Análisis IRT
│   │   ├── ImportService.ts        # QTI/CSV import
│   │   ├── ExportService.ts        # QTI/JSON/CSV export
│   │   ├── BiasDetectionService.ts # AI-powered bias check
│   │   └── AccessibilityService.ts # WCAG compliance
│   ├── controllers/
│   │   ├── ItemController.ts
│   │   ├── ValidationController.ts
│   │   └── AnalyticsController.ts
│   ├── routes/
│   │   └── items.ts
│   ├── db/
│   │   ├── migrations/
│   │   │   └── 001_create_items_tables.sql
│   │   └── seeds/
│   │       └── sample_items.sql
│   ├── utils/
│   │   ├── validators.ts
│   │   ├── qti-parser.ts
│   │   ├── csv-parser.ts
│   │   └── logger.ts
│   └── app.ts
├── tests/
│   ├── unit/
│   │   ├── Item.test.ts
│   │   └── Validation.test.ts
│   └── integration/
│       └── API.test.ts
└── package.json
```

---

## 7. STACK TECNOLÓGICO RECOMENDADO

```json
{
  "backend": {
    "runtime": "Node.js 20 LTS",
    "framework": "Express.js o Fastify",
    "language": "TypeScript",
    "orm": "Prisma o TypeORM",
    "database": "PostgreSQL 15+",
    "validation": "Zod o Joi",
    "testing": "Jest + Supertest"
  },
  
  "frontend": {
    "framework": "React 18+",
    "ui": "TailwindCSS + Shadcn/ui",
    "forms": "React Hook Form + Zod",
    "editor": "Slate o Prosemirror (markdown)",
    "math": "MathJax o KaTeX",
    "testing": "Vitest + React Testing Library"
  },
  
  "ai_services": {
    "bias_detection": "Claude API / OpenAI",
    "feedback_generation": "Claude / OpenAI",
    "distractor_suggestion": "Claude / Fine-tuned LLM"
  },
  
  "infrastructure": {
    "hosting": "AWS / GCP / Azure",
    "container": "Docker",
    "orchestration": "Kubernetes (opcional)",
    "cdn": "CloudFront / Cloudflare",
    "monitoring": "Datadog / New Relic",
    "logging": "ELK Stack / Loki"
  }
}
```

---

## CONCLUSIONES

Esta especificación técnica proporciona una base sólida para construir Exam Creator con:

✅ **Cumplimiento de estándares internacionales** (QTI, SCORM, xAPI, WCAG)
✅ **Rigor psicométrico** (IRT, análisis de distractores)
✅ **Validaciones exhaustivas** (contenido, técnicas, pedagógicas)
✅ **Escalabilidad** (API REST, base de datos normalizada)
✅ **AI-ready** (integración con servicios de IA para feedback, bias detection)

**Next Steps:**
1. Seleccionar stack tecnológico final
2. Desarrollar MVP en FASE 1 (6 semanas)
3. Implementar validaciones core
4. Crear interfaz de usuario intuitiva
5. Realizar testing psicométrico con usuarios reales

---

**Documento:** 2024-04-16
**Versión:** 1.0.0
**Status:** Listo para desarrollo
