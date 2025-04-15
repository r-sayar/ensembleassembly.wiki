## Qualitätsbewertung der de novo Assemblies

### ✅ Aktueller Stand

#### **BUSCO**
- **Status:** Erfolgreich integriert
- **Ort im Workflow:** `workflow/rules/qc.smk`  
- **Regeln:**  
  - `busco_run`  
  - `busco_convert`  
  - `busco_collect`  
- **Conda-Umgebung:** `workflow/env/busco.yaml`  

---

#### **QUAST**
- **Status:** Noch nicht integriert  
- **Geplant:**  
  - QUAST-Regel erstellen (`quast_run`)  
- **Conda-Umgebung vorhanden:** `workflow/env/quast.yaml`

---

### Nächste Schritte
- [ ] QUAST-Regel hinzufügen  