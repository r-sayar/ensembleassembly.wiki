## Projektüberblick

**Fragestellungen:**
- Assemblierung mehrerer ähnlicher (Bakterien-) Genome aus NGS-Daten.
- Umgang mit Sequenzen anderer Organismen (z.B. Wirt).
- Nutzung der Ähnlichkeit zwischen Proben zur Qualitätsverbesserung.

**Ansätze:**
- **De-novo Assembly:** Ohne Abhängigkeit von Referenzen.
- **Reference-based Assembly:** Präzisere Ergebnisse bei vorhandener Datenbank.
- **Kombinierter Ansatz:** Verbindung beider Methoden für optimale Resultate.

---

## Methoden und Ziele

**Vorgehensweise:**
- Erste Assemblierung ohne Referenz.
- Nutzung der besten Assembly als Referenzpunkt.
- Lückenfüllung in Assemblies durch die Referenz.
- Erstellung eines Konsensus-Genoms.

**Ziele:**
- Entwicklung eines robusten Workflows.
- Verbesserung der Assemblierungsqualität.
- Entfernung unerwünschter Sequenzen.
- Experimenteller, ergebnisoffener Ansatz.

---

## Workflow Übersicht

### 1. Qualitätskontrolle & Preprocessing
- **Input:** Rohdaten (FASTQ)
- **Output:** Gefilterte und getrimmte Reads (FASTQ)
- **Tools:** `FastQC`, `Trimmomatic`

### 2. Klassifizierung nach Taxa (Dekontamination)
- **Input:** Getrimmte Reads (FASTQ)
- **Output:** Kraken2 Output (.kraken2, .k2report) und bereinigte Reads (FASTQ)
- **Tools:** `Kraken2`, `samtools`

### 3. (Optional) Normalisierung der Read-Tiefe
- **Input:** Bereinigte Reads (FASTQ)
- **Output:** Normalisierte Reads (FASTQ)
- **Tools:** `BBnorm`

### 4. De-novo Assembly
- **Input:** Normalisierte oder bereinigte Reads (FASTQ)
- **Output:** Assemblierte Genome (FASTA)
- **Tools:** `SPAdes`

### 5. Qualitätsbewertung der De-novo-Genome
- **Input:** Assemblierte Genome (FASTA)
- **Output:** Qualitätsberichte
- **Tools:** `QUAST`, `BUSCO`

### 6. Referenzauswahl
- **Input:** Assemblierte Genome (FASTA) + Qualitätsberichte
- **Output:** Potenzielle Referenzen (FASTA) + zu verbessernde Assemblies (FASTA)
- **Tools:** `blastn`

### 7. Lückenfüllung mit RagTag
- **Input:** Zu verbessernde Assemblies (FASTA) + ausgewählte Referenz (FASTA)
- **Output:** Verbesserte Assemblies (FASTA)
- **Tools:** `RagTag`

### 8. Mapping und Konsensusberechnung
- **Input:** Verbesserte Assemblies (FASTA) + ausgewählte Referenz (FASTA)
- **Output:** Finales Konsensus-Genom (FASTA)
- **Tools:** `bwa`, `samtools`

### 9. Qualitätsbewertung des Konsensus-Genoms
- **Input:** Finales Konsensus-Genom (FASTA)
- **Output:** Qualitätsberichte
- **Tools:** `QUAST`, `BUSCO`

### 10. Finaler Report & Zusammenfassung
- **Input:** Finales Konsensus-Genom (FASTA) + Qualitätsberichte
- **Output:** Zusammenfassender Report (HTML, PDF, Markdown)
- **Tools:** `MultiQC`