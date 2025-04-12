# 📊 IMDb ETL: Incremental Daily Import

This service performs **incremental ETL (Extract, Transform, Load)** from the official [IMDb Datasets](https://datasets.imdbws.com/) into a local PostgreSQL (or H2) database. It checks for updates daily and ingests only new or modified data.

---

## ⚙️ Process Overview

1. **Extract**  
   - Download `.tsv.gz` files from the official IMDb mirror.  
   - Compare the remote "Last-Modified" timestamp with the one stored locally.

2. **Transform**  
   - Unzip and parse `.tsv` files line by line.  
   - Map raw values into structured DTOs/entities.

3. **Load**  
   - Insert new entries into the database.  
   - Update existing records (based on ID).  
   - Store the new import timestamp to avoid duplicate imports.

---

## 📂 Supported IMDb Files

- `title.basics.tsv.gz`
- `title.akas.tsv.gz`
- `title.ratings.tsv.gz`
- `name.basics.tsv.gz`
- etc.

---

## 🧩 Architecture
    [IMDb HTTP Server]
            |
         [Downloader] ----> Check last-modified header
            |
         [GZIP Stream]
            |
         [TSV Parser]
            |
         [DTO Mapper]
            |
         [Upserter] --> PostgreSQL / H2
            |
     [Metadata Tracker] <-- Stores last import time

---

## 🧪 Technologies

- **Java 21**
- **Spring Boot**
- **Gradle (Kotlin DSL)**
- **PostgreSQL / H2**
- **Scheduled Jobs** (`@Scheduled`)
- **OpenCSV / BufferedReader**
- **JPA / Hibernate**

---

## 🕒 Scheduler

Runs daily at 3 AM using Spring's `@Scheduled`:

```java
@Scheduled(cron = "0 0 3 * * *")
public void dailyUpdate() {
    imdbUpdaterService.updateIfNeeded();
}
