# Stack Research Template — Sub-A2

Metodología para investigar cómo productos reales resolvieron los mismos requerimientos técnicos críticos del proyecto.

---

## Qué es un RTC

Un **Requerimiento Técnico Crítico (RTC)** es aquel que, si se elige mal:
- Requiere reescribir módulos completos para corregirlo
- Impacta el costo operativo a escala (ej. costo por render de IA)
- No cumple la latencia requerida con el stack equivocado
- Genera dependencia en una API con restricciones no triviales

**Cómo identificarlos:** Tomar TECH_REQUIREMENTS.md y marcar los TR donde la elección tecnológica tiene mayor riesgo. Normalmente son 5–10 RTCs por producto.

---

## Formato de pregunta de investigación por RTC

```
RTC-[NN] — [Nombre del requerimiento]

Pregunta: ¿Qué productos resolvieron [descripción del problema] con [resultado medible]?
¿Qué stack y qué técnica exacta usaron? ¿Qué latencia / costo / tasa de conversión lograron?
```

---

## Fuentes de investigación (en orden de confiabilidad)

1. Documentación oficial de APIs (Replicate, fal.ai, Meta Cloud API, Supabase, Vercel)
2. Post-mortems y case studies publicados por el equipo del producto
3. Blogs técnicos de ingeniería (DEV.to, Medium Engineering, Alibaba Cloud Blog)
4. Repositorios de GitHub con README detallado y stars verificables
5. Documentación de soluciones SaaS análogas (ConvertCalculator, Heyflow, etc.)
6. Benchmarks y comparaciones publicadas por proveedores de infraestructura

---

## Rúbrica de Scoring (1–5 por criterio, máximo 25 puntos)

| Criterio | 1 | 3 | 5 |
|---|---|---|---|
| **Relevancia** | Problema muy diferente al del proyecto | Similar en algunos aspectos | Problema idéntico al del proyecto |
| **Equipo** | Equipo enterprise (50+ personas) | Equipo mediano (5–15 personas) | Solo developer o equipo de 2 |
| **Velocidad** | Implementación tomó meses | Implementación tomó semanas | Implementación tomó horas/días |
| **Resultado medible** | Solo descripción cualitativa | Métrica aproximada | Número exacto verificable (latencia ms, %, $) |
| **Replicabilidad** | Solución propietaria, sin docs públicas | Parcialmente documentada | Open source con docs completas |

**Criterio de desempate:** si dos casos tienen el mismo score, gana el de mayor Relevancia.

---

## Formato de cada caso en STACK_RESEARCH.md

```markdown
### Caso [N] — [Nombre descriptivo del caso]

**Fuente:** [URL verificable]
**Stack:** [Tecnología 1] · [Tecnología 2] · [etc.]
**Arquitectura:** [Descripción de cómo resolvieron el problema — 3–5 líneas]
**Resultado medible:** [Número o métrica concreta]
**Scores:** Relevancia [N]/5 · Equipo [N]/5 · Velocidad [N]/5 · Resultado [N]/5 · Replicabilidad [N]/5 → **Total: [N]/25**
```

---

## Formato de ranking por RTC

```markdown
### Ranking RTC-[NN]

| Pos | Caso | Score |
|---|---|---|
| 1 | [Nombre del caso] | [N]/25 |
| 2 | [Nombre del caso] | [N]/25 |
...

**Caso mejor puntuado:** [Nombre] — [por qué es relevante para el proyecto]

**Conclusión para Sub-B:** [Tecnología/arquitectura recomendada] porque [justificación basada en score].
[Cómo aplicar exactamente al proyecto: qué patrón usar, qué limitaciones tener en cuenta]
```

---

## Formato de conclusiones globales (cierre de STACK_RESEARCH.md)

```markdown
## Conclusiones globales para la propuesta de stack (Sub-B)

### Tecnologías que aparecen consistentemente en los casos mejor puntuados

| Capa | Tecnología recomendada | RTCs que la sustentan | Score promedio casos ganadores |
|---|---|---|---|
| Framework | [Tecnología] | RTC-01, RTC-05, RTC-06 | [N]/25 |
| Hosting | [Tecnología] | RTC-05 | [N]/25 |
| [Capa N] | [Tecnología] | RTC-[NN] | [N]/25 |

### Métricas de negocio validadas por los casos (benchmark para el proyecto)

| Métrica | Benchmark verificado | Fuente |
|---|---|---|
| [Métrica 1] | [Número] | [Caso de referencia] |
| [Métrica 2] | [Número] | [Caso de referencia] |
```

---

## Cuántos RTCs investigar

- **Mínimo:** 5 RTCs (proyectos simples)
- **Recomendado:** 8 RTCs (cubre la mayoría de riesgos de un producto digital)
- **Máximo:** 12 RTCs (productos con IA, integraciones complejas, compliance estricto)

Para Habitto se investigaron 8 RTCs: layer compositing CSS, render IA img2img, WhatsApp API con imagen, ControlNet para planos, feature flags client-side, LCP < 2.5s en 4G, cotizador gateado por datos, y consentimiento de cookies LATAM.

---

## Uso de agentes paralelos para investigación

Cuando hay 6+ RTCs, lanzar múltiples agentes en paralelo:

```
Agente 1: Investigar RTC-01, RTC-02 (layer compositing + IA render)
Agente 2: Investigar RTC-03, RTC-04 (WhatsApp + ControlNet)
Agente 3: Investigar RTC-05, RTC-06 (feature flags + LCP)
Agente 4: Investigar RTC-07, RTC-08 (cotizador gateado + cookies)
```

Cada agente recibe la pregunta de investigación específica, la rúbrica de scoring, y el formato de salida esperado. El agente principal consolida los resultados en STACK_RESEARCH.md.
