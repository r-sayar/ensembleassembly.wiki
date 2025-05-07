## Meeting 11.04.
### DONE
* FastQC + Trimming

### DOING

### GOAL
* MultiQC (J)
* bowtie2 report in MultiQC (J)
* Trimming verifizieren (J)
* *De novo* anfangen (J)
* Kraken Report + MultiQC
* *bbnorm* [optional] 


---

## Notizen von Jonah – Meeting am 28.04.2025



### **Decontamination**
- **Kraken-basiert:** Unspezifisches Filtern (z. B. alles Ungewünschte raus).
- **Mapping-basiert:** Zielgerichtetes Filtern (z. B. Bakterium vs. Mensch).



### **MultiQC Reports**
- Ein Report **nur für Raw Reads**.
- Ein Report **mit allen Schritten**.
- Ein Report **nur mit getrimmten Reads**.



### **Quast Bewertung**
- Gute Samples haben:
  - **Lange Contigs**
  - **Hohen N50-Wert**
  - Oft auch **gute BUSCO-Werte**

**Idee:**  
Zuerst Fokus auf **BUSCO**, dann **Quast-Ergebnisse** ergänzend berücksichtigen.


### **BUSCO in MultiQC**
- Gut: **Viel Grün**, **wenig "duplicated"**



### **Referenzwahl**
- **MultiQC erzeugt .tsv**, daraus können relevante Spalten für die **Referenzwahl** genutzt werden.
- Für Referenzwahl: **Sample mit bestem BUSCO + Quast wählen**.

**Checkpoints in Snakemake:**
- **MultiQC-Rule** als **Checkpoint** definieren.
- Danach **dynamisch Ragtag** mit Inputfunktion ausführen.
- Ohne Checkpoint wäre **zeitabhängige Referenzwahl** nicht möglich.

→ Nur **Checkpoint statt Rule** bei MultiQC verwenden + passende **Inputfunktion schreiben**.



### **BUSCO Rule**
- **Lineage als Parameter** übergeben.
- Möglichst **spezifisch** (Spezies).
- **ODB ist noch nicht immer spezifisch genug.**
- Speziesbestimmung über **NCBI** (Screenshots beachten).
  - Lineage **selbst wählen oder automatisch suchen lassen.**


### **Zusätzliche Idee**
- **Extra schlechtes Assembly** erzeugen, um Verbesserungen sichtbar zu machen.



## Meeting-Notizen vom 02.05

### TODOs

* **F-String & Wildcard**

  * Beispiel anpassen, sodass `f-strings` korrekt mit Wildcards verwendet werden können.
  * Doppelte Klammer-Nutzung in Beispielen überprüfen (z. B. `{{sample}}` → korrekt darstellen).

* **Busco Download-Verhalten verbessern**

  * `--download`-Flag soll ausschließlich den Download auslösen, ohne weitere Ausführung.
  * Nutzung von `-l` zum Spezifizieren des Pfads zur gewünschten Lineage.
  * Ziel: Lineage-Dateien sollen **nur einmalig heruntergeladen** werden (Caching vermeiden).

## Meeting Notizen: 
- Punkt 9 und 10 weitestgehend vorbereiten. 
- Busco Rule kann erneut verwendet werden.
- Auch die neuen Busco und Quast dann in multiqc_all (eindeutige Benennung).
