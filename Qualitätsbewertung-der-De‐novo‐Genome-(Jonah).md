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
- **Status:** Erfolgreich integriert
- **Conda-Umgebung vorhanden:** `workflow/env/quast.yaml`

---

### Nächste Schritte
- [ ] Quast und Busco zu multiqc hinzufügen.
Problem: multiqc erkennt nicht alle 5 Sample als Input.
![image](https://github.com/user-attachments/assets/34050475-a704-44dd-b1b3-5e114258d059)

Wo liegt der Fehler?