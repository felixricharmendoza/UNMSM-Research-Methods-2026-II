# Doctoral Program in Deep Tech, Artificial Intelligence & Emerging Technologies

## Research Methods and Scientific Integrity in AI and Advanced Technologies

**DELIVERABLE No. 12: Bias Audit Report**

**Course Instructor:** Dr. Loveleen Gaur

**Student:** Félix Richar Mendoza Pumacahua

---

## Descripción

### English

Bias audit of an income prediction model on Adult Census, a 1994 US census extract (protected attribute: sex; favorable label 1 = income above 50K). The decision harm is hypothetical.

- **Mitigation:** Reweighing, targeting statistical parity / disparate impact.
- **Results (mean of 10 splits):** disparate impact 0.297 to 0.602 (four-fifths rule met in 0/10 splits); accuracy 0.849 to 0.842 (lower in 10/10); the equal opportunity difference goes from -0.100 to +0.155 and grows in absolute value in 10/10.
- **Beyond the minimum:** proxy ablation, sex × race subgroups, and a candidate conformance rule linked to the thesis (not implemented).
- **Recommendation:** do not use either the baseline or the Reweighing model in decisions about people.

**Files:** `Deliverable_12_Bias_Audit_Report.docx` (English), `Deliverable_12_Bias_Audit_Report_ESP.docx` (Spanish; cover page in English in both), `Session12_Workshop_Bias_Audit_Adult_Sex.ipynb` (adapted workshop notebook with outputs) and `adult_audit_results.zip` (exported results). The notebook was run in Google Colab with pandas 2.2.3, scikit-learn 1.6.1, aif360 0.6.1 and fairlearn 0.15.0.

### Español

Auditoría de sesgo de un modelo de predicción de ingresos sobre Adult Census, un extracto del censo de EE. UU. de 1994 (atributo protegido: sexo; etiqueta favorable 1 = ingreso mayor de 50K). El daño de la decisión es hipotético.

- **Mitigación:** Reweighing, dirigido a la paridad estadística / impacto dispar.
- **Resultados (media de 10 particiones):** impacto dispar de 0.297 a 0.602 (cumple los cuatro quintos en 0/10 particiones); exactitud de 0.849 a 0.842 (menor en 10/10); la diferencia de igualdad de oportunidad pasa de -0.100 a +0.155 y aumenta en valor absoluto en 10/10.
- **Más allá de lo mínimo:** prueba de variables sustitutas, subgrupos sexo × raza y una regla de conformidad candidata vinculada a la tesis (no implementada).
- **Recomendación:** no usar la línea base ni el modelo con Reweighing en decisiones sobre personas.

**Archivos:** `Deliverable_12_Bias_Audit_Report.docx` (inglés), `Deliverable_12_Bias_Audit_Report_ESP.docx` (español; portada en inglés en ambos), `Session12_Workshop_Bias_Audit_Adult_Sex.ipynb` (notebook del taller adaptado, con salidas) y `adult_audit_results.zip` (resultados exportados). El notebook se ejecutó en Google Colab con pandas 2.2.3, scikit-learn 1.6.1, aif360 0.6.1 y fairlearn 0.15.0.
