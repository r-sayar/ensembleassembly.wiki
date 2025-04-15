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

<img width="223" alt="image" src="https://github.com/user-attachments/assets/1e626fbc-d6fa-4b64-93c2-594174db27a1" />

---

#### **QUAST**
- **Status:** Noch nicht integriert  
- **Geplant:**  
  - QUAST-Regel erstellen (`quast_run`)  
- **Conda-Umgebung vorhanden:** `workflow/env/quast.yaml`

---

### Nächste Schritte
- [ ] QUAST-Regel hinzufügen  