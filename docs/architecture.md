# Architecture

## Request flow

1. The frontend sends a request with a Sanctum bearer token.
2. Middleware checks the role, then whether the document can still be changed, whether the previous stage is finalized, and whether the deadline has passed.
3. Controllers validate input and call services.
4. Services apply the scoring rules and write to the database. Uploaded files go to separate storage disks for regional offices, the data center, and templates.

## Scoring stages

```mermaid
flowchart TD
  A[Submission] --> R[Document review]
  R --> B[SLHD report score]
  B -->|score 60 or more| C[Environmental award score]
  C --> D[Validation 1: award score and quality index]
  D -->|average 60 or more| E[Validation 2: audit opinion and legal cases]
  E --> F[Interview: top offices per region category]
  F --> G[Final ranking]
```

| Stage | Calculation |
|---|---|
| SLHD | Chapter 1 10%, chapter 2 50% (eight environmental themes), chapter 3 20%, chapter 4 15%, chapter 5 5% |
| Award | Adipura 35%, Proper 21%, Proklim 19%, Adiwiyata 15%, Kalpataru 10% |
| Validation 1 | Average of award score and environmental quality index |
| Interview | Top 5 by default in each of seven region categories |
| Final | 90% SLHD score, 10% interview score |

## Data model

```mermaid
erDiagram
  regions ||--o{ regions : parent
  regions ||--o{ dinas : has
  dinas ||--o{ users : has
  dinas ||--o{ submissions : "one per year"
  submissions ||--o| ringkasan_eksekutif : has
  submissions ||--o| laporan_utama : has
  submissions ||--o| lampiran : has
  submissions ||--o| iklh : has
  submissions ||--o{ tabel_utama : has
  penilaian_slhd ||--o{ penilaian_slhd_parsed : rows
  penilaian_slhd ||--o{ penilaian_penghargaan : feeds
  penilaian_penghargaan ||--o{ penilaian_penghargaan_parsed : rows
  penilaian_penghargaan ||--o{ validasi_1 : feeds
  validasi_1 ||--o{ validasi_1_parseds : rows
  validasi_1 ||--o| validasi_2 : feeds
  validasi_2 ||--o{ validasi_2_parsed : rows
  dinas ||--o{ wawancara : has
  dinas ||--o{ rekap_penilaian : "one per year"
```

`deadlines` and `tahapan_penilaian_status` hold the schedule and the active stage per year. `pusdatin_logs` records review and scoring actions.

## Design notes

- Each scoring stage has its own tables, so the raw rows of every stage are kept. `rekap_penilaian` holds one summary row per office per year.
- Stage order and deadlines are checked in middleware, before the controller runs.
- Scores are exchanged as Excel files. The award template is generated with formulas and input limits.
- Office status is locked during registration and activation to avoid two accounts claiming the same office.
