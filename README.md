# ImmunoVerse — Android (Kotlin + Jetpack Compose)

Biomedical intelligence platform for immunology, 3D cellular and molecular exploration, signaling pathways, immune simulation, genomics, proteomics, pharmacology, virtual lab, scientific literature, and AI-assisted research.

## Core Modules

- **Dashboard**: 3D cellular overview, daily discovery, quick launch, and live Europe PMC feed.
- **Immune Atlas & Cells**: Interactive 3D organ/cell exploration with multi-level explanations.
- **Molecules & 3D BioStructures**: Molecular entries with live RCSB PDB structure lookups and 3D viewing.
- **Signaling Pathways & Pharmacology**: Interactive signaling networks, node inhibition analysis, and pharmacology models.
- **Immune & Pathogen Simulators**: ODE-based immune dynamics and pathogen response simulations with CSV/report export.
- **Genomics & Proteomics**: Sequence viewer, ORF translation, alignments, UPGMA tree, D3 genomic visualizations, and proteomics charts.
- **Virtual Lab & Academy**: Simulated immunology experiments, lessons, quizzes, flashcards, and progress tracking.
- **Immuno AI**: Multi-model Gemini inference via Firebase AI Logic with local KB/document RAG and live Europe PMC / OpenAlex / Crossref lookup.
- **Workspace & Profile**: Local Room SQLite persistence with optional Google Sign-In and Cloud Firestore synchronization.

## Build & Test

- Build debug APK: `gradle :app:assembleDebug`
- Run unit & Robolectric tests: `gradle :app:testDebugUnitTest`
