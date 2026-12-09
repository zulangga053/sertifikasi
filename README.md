# Sertifikasi YugabyteDB

Kumpulan sertifikasi dan digital credential dari [Yugabyte University](https://university.yugabyte.com/)
yang diselesaikan sebagai bagian dari mata kuliah **Sistem Terdistribusi dan Terdesentralisasi**.

Penerima: **Zul Ikhwanul Anggara**

[![Verifikasi](https://img.shields.io/badge/Verifikasi-Accredible%20Wallet-1f6feb)](https://credential.net/profile/zulikhwanulanggara621702/wallet)
![Credentials](https://img.shields.io/badge/Credentials-33-success)
![Exams](https://img.shields.io/badge/Exam%20Credentials-7-blueviolet)

## Verifikasi

Seluruh credential diterbitkan oleh **Yugabyte University** melalui **Accredible** dan dapat
diverifikasi publik tanpa login:

**https://credential.net/profile/zulikhwanulanggara621702/wallet**

Setiap credential juga tersedia sebagai **W3C Verifiable Credential** (JSON bertanda tangan
`eddsa-rdfc-2022`, DID issuer `api.accredible.com`), sehingga keasliannya dapat diperiksa
secara kriptografis, bukan hanya dari gambar.

## Ringkasan

| Kategori | Jumlah |
|---|---|
| Digital credential (badge kursus) | 26 |
| Exam credential (lulus ujian) | 7 |
| Total | 33 |

Credential ujian menandakan kelulusan exam dengan skor minimal 75% dan merupakan bagian dari
learning path sertifikasi Yugabyte University.

## Exam Credentials

| # | Credential | Track | Terbit | Berlaku s.d. | Bukti |
|---|---|---|---|---|---|
| 1 | Practitioner: Basics of Distributed SQL Exam | Practitioner | 2026-12-03 | 2028-12-02 | [PNG](images/practitioner-basics-of-distributed-sql-exam.png) |
| 2 | Administrator: Fundamentals Exam | Administrator | 2026-12-09 | 2028-12-08 | [PNG](images/administrator-fundamentals-exam.png) |
| 3 | Administrator: DBA Fundamentals Exam | Administrator | 2026-12-09 | 2028-12-08 | [PNG](images/administrator-dba-fundamentals-exam.png) |
| 4 | Anywhere Administrator: Day 1 Exam | Administrator | 2026-12-09 | 2028-12-08 | wallet |
| 5 | Anywhere Administrator: Day 2 Exam | Administrator | 2026-12-09 | 2028-12-08 | [PNG](images/anywhere-administrator-day-2-exam.png) |
| 6 | Anywhere Administrator: Day 3 Exam | Administrator | 2026-12-09 | 2028-12-08 | wallet |
| 7 | Developer: YCQL Development Exam | Developer | 2026-12-09 | 2028-12-08 | [PNG](images/developer-ycql-development-exam.png) |

## Administrator

| Credential | Tipe | Terbit |
|---|---|---|
| Administrator: Fundamentals | SKILLS | 2026-12-09 |
| Administrator: Fundamentals Exam | EXAM | 2026-12-09 |
| Administrator: DBA Fundamentals | SKILLS | 2026-12-09 |
| Administrator: DBA Fundamentals Exam | EXAM | 2026-12-09 |

## Anywhere Administrator

| Credential | Tipe | Terbit |
|---|---|---|
| Anywhere Administrator: Architecture Overview | SKILLS | 2026-12-09 |
| Anywhere Administrator: Installation | SKILLS | 2026-12-03 |
| Anywhere Administrator: Provider Configurations | SKILLS | 2026-12-09 |
| Anywhere Administrator: Universe Deployments | SKILLS | 2026-12-09 |
| Anywhere Administrator: Universe Management | SKILLS | 2026-12-09 |
| Anywhere Administrator: Metrics and Monitoring | SKILLS | 2026-12-09 |
| Anywhere Administrator: Alerts | SKILLS | 2026-12-09 |
| Anywhere Administrator: Security Practices | SKILLS | 2026-12-09 |
| Anywhere Administrator: Business Continuity and Disaster Recovery | SKILLS | 2026-12-09 |
| Anywhere Administrator: xCluster Replication | SKILLS | 2026-12-09 |
| Anywhere Administrator: Troubleshooting | SKILLS | 2026-12-09 |
| Anywhere Administrator: Day 1 Exam | EXAM | 2026-12-09 |
| Anywhere Administrator: Day 2 Exam | EXAM | 2026-12-09 |
| Anywhere Administrator: Day 3 Exam | EXAM | 2026-12-09 |

## Practitioner

| Credential | Tipe | Terbit |
|---|---|---|
| Practitioner: Introduction to Distributed SQL | SKILLS | 2026-12-03 |
| Practitioner: Introduction to YugabyteDB | SKILLS | 2026-12-03 |
| Practitioner: YugabyteDB Managed Basics | SKILLS | 2026-12-03 |
| Practitioner: Basics of Distributed SQL Exam | EXAM | 2026-12-03 |
| Practitioner: YSQL Exercises - Simple queries | SKILLS | 2026-12-03 |
| Practitioner: YSQL Exercises - Dates and timestamps | SKILLS | 2026-12-03 |
| Practitioner: YSQL Exercises - Real-world Queries | SKILLS | 2026-12-09 |
| Practitioner: YSQL Exercises - Recursive queries | SKILLS | 2026-12-09 |
| Practitioner: YSQL Exercises - String functions | SKILLS | 2026-12-09 |
| Practitioner: YSQL Exercises - Joins and subqueries | SKILLS | 2026-12-09 |

## Developer

| Credential | Tipe | Terbit |
|---|---|---|
| Developer: YCQL Development | SKILLS | 2026-12-09 |
| Developer: YCQL Development Exam | EXAM | 2026-12-09 |
| Migrate and Modernize with YugabyteDB Voyager | SKILLS | 2026-12-09 |
| Building Scalable GenAI Applications with YugabyteDB | SKILLS | 2026-12-03 |

## Struktur Repo

```
.
├── README.md              # index dan ringkasan
├── images/                # tangkapan halaman credential (hiasan visual)
└── credentials/           # badan badge + W3C Verifiable Credential (JSON)
```

## Catatan

- `images/` berisi tangkapan layar halaman credential. Fungsi utamanya visual, bukan bukti.
- Bukti utama adalah halaman wallet Accredible di atas dan file JSON W3C VC.
- Yugabyte University tidak menerbitkan sertifikat dalam format PDF melalui Accredible;
  keluarannya adalah digital badge (PNG) dan W3C Verifiable Credential (JSON). Keduanya
  yang disimpan di `credentials/`.
- Masa berlaku credential: 2 tahun sejak tanggal terbit.
