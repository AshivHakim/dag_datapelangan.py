# dag_datapelangan.py

# ETL Pipeline Pelanggan

## Deskripsi

Project ini merupakan ETL Pipeline menggunakan Apache Airflow untuk memproses data pelanggan.

Pipeline terdiri dari:

Extract
↓
Transform
↓
Load

Output berupa tiga file CSV:

- customer_by_card_type.csv
- customer_by_route.csv
- customer_by_tarif.csv

---

## Struktur Folder

project/

├── dags/
│ └── etl_pipeline.py
├── data/
│ └── dummy_realisasi_bus, dummy_shelter_corridor, dummy_transaksi bus, dummy_transaksi_halte
│ 
├── output/
│ ├── customer_by_card_type.csv
│ ├── customer_by_route.csv
│ └── customer_by_tarif.csv
├── requirements.txt
├── docker-compose.yml
└── README.md

---

## Dependency

- Python 3.11
- Apache Airflow
- Pandas

---

## Cara Menjalankan

1. Clone repository

```bash
git clone <repository>
2. Masuk ke folder
cd project
3. Jalankan Docker
docker compose up --build
4. Buka Airflow
http://localhost:8080

Username:

admin

Password:

admin123
5. Jalankan DAG

Pilih DAG dag_datapelangan lalu klik Trigger DAG.

