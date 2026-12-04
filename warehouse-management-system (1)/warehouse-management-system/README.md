# Warehouse Management System — CASE 11

SQL және деректер қорын басқару пәнінің қорытынды емтихан жобасы. Студент: **Студенттің аты-жөні**.

## Құрылым
```
warehouse-management-system/
├── README.md
├── docs/            project_brief.md, database_documentation.md, erd.png, final_report.pdf
├── database/        01_create_tables.sql, 02_insert_data.sql, 03_constraints.sql
├── queries/         01_basic ... 06_business_analysis (.sql)
├── results/         query_results/ (txt + execution_results.pdf), analysis_summary.md
└── presentation/    final_presentation.pdf
```

## Іске қосу (MySQL 8.0.16+)
1. MySQL Workbench-ті ашыңыз (немесе `mysql -u root -p`).
2. `database/01_create_tables.sql` — дерекқор және 16 кесте құрылады.
3. `database/02_insert_data.sql` — 8818 жазба жүктеледі.
4. `database/03_constraints.sql` — қосымша CHECK, индекс, View.
5. `queries/` ішіндегі файлдарды 01 → 06 ретімен іске қосыңыз.
   ⚠ `05_case_update_delete.sql` деректерді өзгертеді (UPDATE/DELETE/ALTER/DROP) — қайта бастағыңыз келсе, 01 және 02 файлды қайта орындаңыз.

Командалық жолдан: `mysql -u root -p < database/01_create_tables.sql` (содан кейін 02, 03, ...).

## Негізгі сандар
16 кесте · 8818 жазба · 75 SQL команда · қор капиталы 5.76 млрд KZT.
