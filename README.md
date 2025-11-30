# 📐 Arsitektur Database - Sistem Inventaris Barang Habis Pakai

**Versi**: 1.0  
**Tanggal**: 30 November 2025  
**Scope**: Manajemen Inventori Kampus (Skala Kecil-Menengah)

---

## 🎯 Executive Summary

Sistem ini mengimplementasikan arsitektur database **normalized** dengan pola **direct transaction-to-batch** yang dioptimalkan untuk:
- Kesederhanaan operasional
- Traceability penuh
- FIFO (First In First Out) automatic
- Maintainability tinggi

**Design Decision**: Menggunakan direct pattern (bukan header-detail) karena sesuai dengan scope sistem inventori kampus yang tidak memerlukan kompleksitas transaksi multi-batch dalam satu dokumen.

---

## 📊 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    CATEGORIES ||--o{ CONSUMABLES : "has many"
    CONSUMABLES ||--o{ CONSUMABLE_DETAILS : "has many batches"
    ROOMS ||--o{ CONSUMABLE_DETAILS : "stores"
    FUNDING_SOURCES ||--o{ CONSUMABLE_DETAILS : "funds"
    CONSUMABLE_DETAILS ||--o{ TRANSACTIONS : "has history"
    USERS ||--o{ TRANSACTIONS : "creates"
    UNITS ||--o{ ROOMS : "contains"

    CATEGORIES {
        bigint id PK
        string name
        enum type "fixed_asset|consumable"
        text description
        timestamps created_at_updated_at
    }

    CONSUMABLES {
        bigint id PK
        string name "Nama Barang"
        string unit "Satuan (Rim, Box, Pcs)"
        bigint category_id FK
        text notes
        timestamps created_at_updated_at
    }

    CONSUMABLE_DETAILS {
        bigint id PK
        bigint consumable_id FK
        string batch_code UK "BHP/HIBAH/1/001"
        string model_name "Merek/Tipe"
        integer initial_stock "Jumlah Masuk"
        integer current_stock "Stok Tersedia"
        bigint room_id FK
        bigint funding_source_id FK
        enum condition "baik|rusak|kadaluarsa"
        date purchase_date
        date expiry_date
        date check_date "DEPRECATED"
        text notes
        timestamps created_at_updated_at
    }

    TRANSACTIONS {
        bigint id PK
        bigint user_id FK
        bigint consumable_detail_id FK "Direct to Batch"
        enum type "masuk|keluar"
        enum transaction_category "usage|disposal"
        integer amount "Quantity"
        date date "Transaction Date"
        text notes
        timestamps created_at_updated_at
    }

    FUNDING_SOURCES {
        bigint id PK
        string name "APBN, Hibah, DIPA"
        string code "Kode Sumber Dana"
        text description
        timestamps created_at_updated_at
    }

    ROOMS {
        bigint id PK
        string name "Nama Ruangan"
        bigint unit_id FK
        text description
        timestamps created_at_updated_at
    }

    UNITS {
        bigint id PK
        string name "Nama Unit/Gedung"
        text description
        timestamps created_at_updated_at
    }

    USERS {
        bigint id PK
        string name
        string email UK
        string password
        enum role "admin|staff"
        timestamps created_at_updated_at
    }
```

---

## 🏗️ Struktur Tabel Detail

### 1. **Tabel Inti (Core Tables)**

#### 1.1. `consumables` (Master Barang)
**Fungsi**: Menyimpan data induk barang habis pakai.

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `name` | VARCHAR(255) | Nama barang (contoh: "Kertas HVS A4 80gr") |
| `unit` | VARCHAR(50) | Satuan (Rim, Box, Pcs, Strip) |
| `category_id` | BIGINT | FK ke `categories` |
| `notes` | TEXT | Keterangan tambahan |
| `created_at`, `updated_at` | TIMESTAMP | Audit trail |

**Relasi**:
- 1 Consumable → Many Batches (`consumable_details`)
- 1 Category → Many Consumables

---

#### 1.2. `consumable_details` (Batch Kedatangan)
**Fungsi**: Menyimpan detail batch per kedatangan barang.

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `consumable_id` | BIGINT | FK ke `consumables` |
| `batch_code` | VARCHAR(100) UNIQUE | Kode unik batch (BHP/HIBAH/1/001) |
| `model_name` | VARCHAR(255) | Merek/Tipe/Vendor |
| `initial_stock` | INTEGER | Jumlah masuk awal |
| `current_stock` | INTEGER | Stok tersedia saat ini |
| `room_id` | BIGINT | FK ke `rooms` (lokasi penyimpanan) |
| `funding_source_id` | BIGINT | FK ke `funding_sources` |
| `condition` | ENUM | baik, rusak, kadaluarsa |
| `purchase_date` | DATE | Tanggal pembelian/penerimaan |
| `expiry_date` | DATE | Tanggal kedaluwarsa (nullable) |
| `check_date` | DATE | **DEPRECATED** (diganti dengan `transactions.date`) |
| `notes` | TEXT | Keterangan |
| `created_at`, `updated_at` | TIMESTAMP | Audit trail |

**Relasi**:
- 1 Batch → Many Transactions
- 1 Room → Many Batches
- 1 Funding Source → Many Batches

**Business Rules**:
- `current_stock` ≤ `initial_stock` (tidak boleh lebih dari stok awal)
- `batch_code` auto-generated dengan format: `BHP/{funding_code}/{category_id}/{sequence}`
- Collision resolution: increment sequence jika kode sudah ada

---

#### 1.3. `transactions` (Riwayat Transaksi)
**Fungsi**: Mencatat semua pergerakan stok (masuk/keluar).

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `user_id` | BIGINT | FK ke `users` (admin yang input) |
| `consumable_detail_id` | BIGINT | FK ke `consumable_details` (batch spesifik) |
| `type` | ENUM | masuk, keluar |
| `transaction_category` | ENUM | usage (pemakaian), disposal (pemusnahan) |
| `amount` | INTEGER | Jumlah barang |
| `date` | DATE | Tanggal transaksi |
| `notes` | TEXT | Keperluan/keterangan |
| `created_at`, `updated_at` | TIMESTAMP | Audit trail |

**Relasi**:
- 1 Transaction → 1 Batch (direct pattern)
- 1 User → Many Transactions

**Business Rules**:
- Transaksi **masuk**: `amount` ditambahkan ke `consumable_details.current_stock`
- Transaksi **keluar**: `amount` dikurangi dari `consumable_details.current_stock`
- FIFO logic: stok keluar dari batch terlama terlebih dahulu

---

### 2. **Tabel Pendukung (Supporting Tables)**

#### 2.1. `funding_sources` (Sumber Pendanaan)
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `name` | VARCHAR(255) | Nama sumber dana (APBN, Hibah, DIPA) |
| `code` | VARCHAR(50) | Kode untuk batch_code generation |
| `description` | TEXT | Keterangan |

#### 2.2. `rooms` (Ruangan)
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `name` | VARCHAR(255) | Nama ruangan |
| `unit_id` | BIGINT | FK ke `units` (gedung/unit) |
| `description` | TEXT | Keterangan |

#### 2.3. `categories` (Kategori)
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `name` | VARCHAR(255) | Nama kategori (ATK, Obat, dll) |
| `type` | ENUM | fixed_asset, consumable |
| `description` | TEXT | Keterangan |

---

## 🔄 Alur Data & Logika Bisnis

### **Skenario 1: Barang Masuk (Batch Baru)**

```
1. User membuat consumable baru (jika belum ada)
   ↓
2. User input batch baru di consumable_details
   - batch_code: auto-generated (BHP/HIBAH/1/001)
   - initial_stock: 400
   - current_stock: 400
   ↓
3. Sistem otomatis create transaction
   - type: 'masuk'
   - amount: 400
   - date: now()
   - notes: 'Stok Awal / Pembelian Baru'
```

**SQL Sequence**:
```sql
-- 1. Insert batch
INSERT INTO consumable_details (
    consumable_id, batch_code, model_name, 
    initial_stock, current_stock, ...
) VALUES (1, 'BHP/HIBAH/1/001', 'Sanbe', 400, 400, ...);

-- 2. Insert transaction (automatic)
INSERT INTO transactions (
    user_id, consumable_detail_id, type, amount, date, notes
) VALUES (1, 1, 'masuk', 400, NOW(), 'Stok Awal / Pembelian Baru');
```

---

### **Skenario 2: Barang Keluar (FIFO Logic)**

**Kondisi Awal**:
- Batch A (created: 2025-01-01): current_stock = 100
- Batch B (created: 2025-02-01): current_stock = 200
- **Total**: 300

**Permintaan**: Ambil 150 unit

**FIFO Logic**:
```
1. Ambil dari Batch A (terlama) terlebih dahulu
   - Ambil: min(100, 150) = 100
   - Batch A current_stock: 100 - 100 = 0
   - Sisa permintaan: 150 - 100 = 50
   ↓
2. Batch A habis, lanjut ke Batch B
   - Ambil: min(200, 50) = 50
   - Batch B current_stock: 200 - 50 = 150
   - Sisa permintaan: 50 - 50 = 0
   ↓
3. Catat 2 transaksi terpisah
   - Transaction 1: Batch A, amount: 100
   - Transaction 2: Batch B, amount: 50
```

**SQL Sequence**:
```sql
-- 1. Update Batch A
UPDATE consumable_details SET current_stock = 0 WHERE id = 1;
INSERT INTO transactions (...) VALUES (..., 1, 'keluar', 100, ...);

-- 2. Update Batch B
UPDATE consumable_details SET current_stock = 150 WHERE id = 2;
INSERT INTO transactions (...) VALUES (..., 2, 'keluar', 50, ...);
```

---

## 🎯 Justifikasi Arsitektural

### **Mengapa Direct Pattern (bukan Header-Detail)?**

#### ✅ **Keuntungan Direct Pattern untuk Scope Ini:**

1. **Simplicity & Maintainability**
   - Lebih mudah dipahami dan dimaintain
   - Tidak ada kompleksitas join header-detail
   - Cocok untuk tim kecil

2. **Traceability Penuh**
   - Setiap perubahan stok tercatat di `transactions`
   - Relasi langsung ke batch spesifik
   - Audit trail lengkap

3. **FIFO Automatic**
   - Logic FIFO dapat diimplementasikan dengan query sederhana
   - Tidak perlu orchestration kompleks

4. **Scope-Appropriate**
   - Sistem inventori kampus jarang butuh transaksi multi-batch dalam 1 dokumen
   - Mayoritas transaksi: 1 permintaan = 1 atau beberapa batch (handled by FIFO)

#### ⚠️ **Trade-offs yang Diterima:**

1. **Tidak Ada Nomor Transaksi Terpusat**
   - Mitigasi: `transactions.id` sebagai identifier unik
   - Bisa ditambahkan kolom `transaction_number` jika diperlukan di masa depan

2. **Transaksi Multi-Batch = Multiple Records**
   - Mitigasi: Grouping by `date` + `user_id` + `notes` untuk rekonstruksi
   - Acceptable karena jarang terjadi

3. **Metadata Transaksi Tercampur**
   - Mitigasi: Kolom `notes` cukup fleksibel untuk metadata tambahan
   - Kolom `transaction_category` untuk kategorisasi

---

### **Kapan Header-Detail Pattern Lebih Cocok?**

Header-detail pattern (seperti yang diusulkan) lebih cocok untuk:
- ❌ Sistem enterprise dengan volume tinggi
- ❌ E-commerce dengan shopping cart (multi-item per order)
- ❌ Sistem yang butuh nomor dokumen formal (PO, DO, Invoice)
- ❌ Transaksi kompleks dengan approval workflow

**Kesimpulan**: Untuk scope sistem inventori kampus, direct pattern adalah **keputusan teknis yang rasional**.

---

## 🔐 Normalisasi Database

### **Bentuk Normal yang Dicapai:**

#### ✅ **1NF (First Normal Form)**
- Setiap kolom berisi atomic values
- Tidak ada repeating groups
- Setiap row unik (PK defined)

#### ✅ **2NF (Second Normal Form)**
- Memenuhi 1NF
- Tidak ada partial dependency
- Semua non-key attributes fully dependent on PK

#### ✅ **3NF (Third Normal Form)**
- Memenuhi 2NF
- Tidak ada transitive dependency
- Contoh: `room_id` → `rooms.unit_id` (tidak langsung di `consumable_details`)

**Status**: Database sudah **fully normalized** sampai 3NF.

---

## 📈 Query Performance Considerations

### **Indexes yang Diimplementasikan:**

```sql
-- Primary Keys (automatic index)
consumables.id
consumable_details.id
transactions.id

-- Foreign Keys (automatic index in Laravel)
consumable_details.consumable_id
consumable_details.room_id
consumable_details.funding_source_id
transactions.consumable_detail_id
transactions.user_id

-- Unique Constraints
consumable_details.batch_code

-- Recommended Additional Indexes
CREATE INDEX idx_transactions_date ON transactions(date);
CREATE INDEX idx_transactions_type ON transactions(type);
CREATE INDEX idx_consumable_details_expiry ON consumable_details(expiry_date);
```

### **Query Optimization:**

1. **Eager Loading** untuk menghindari N+1 problem:
   ```php
   Consumable::with(['details.transactions', 'details.room', 'details.fundingSource'])->get();
   ```

2. **Selective Loading** untuk performa:
   ```php
   ->with(['details' => function($q) {
       $q->where('current_stock', '>', 0);
   }])
   ```

---

## 🧪 Data Integrity Rules

### **Database Constraints:**

```sql
-- Foreign Key Constraints
ALTER TABLE consumable_details 
    ADD CONSTRAINT fk_consumable 
    FOREIGN KEY (consumable_id) 
    REFERENCES consumables(id) 
    ON DELETE CASCADE;

ALTER TABLE transactions 
    ADD CONSTRAINT fk_consumable_detail 
    FOREIGN KEY (consumable_detail_id) 
    REFERENCES consumable_details(id) 
    ON DELETE CASCADE;

-- Check Constraints (Laravel validation)
-- current_stock >= 0
-- current_stock <= initial_stock
-- amount > 0 (in transactions)
```

### **Application-Level Validation:**

```php
// Di Controller/Service Layer
if ($batch->current_stock < $requestedAmount) {
    throw new InsufficientStockException();
}

// FIFO Logic
$batches = ConsumableDetail::where('consumable_id', $id)
    ->where('current_stock', '>', 0)
    ->orderBy('created_at', 'asc')
    ->get();
```

---

## 📊 Reporting Capabilities

### **Laporan yang Dapat Dihasilkan:**

1. **Stok Real-time per Barang**
   ```sql
   SELECT c.name, SUM(cd.current_stock) as total_stock
   FROM consumables c
   JOIN consumable_details cd ON c.id = cd.consumable_id
   GROUP BY c.id;
   ```

2. **Riwayat Transaksi**
   ```sql
   SELECT t.date, c.name, cd.batch_code, t.type, t.amount, u.name as user
   FROM transactions t
   JOIN consumable_details cd ON t.consumable_detail_id = cd.id
   JOIN consumables c ON cd.consumable_id = c.id
   JOIN users u ON t.user_id = u.id
   ORDER BY t.date DESC;
   ```

3. **Barang Mendekati Kadaluarsa**
   ```sql
   SELECT c.name, cd.batch_code, cd.expiry_date, cd.current_stock
   FROM consumable_details cd
   JOIN consumables c ON cd.consumable_id = c.id
   WHERE cd.expiry_date BETWEEN NOW() AND DATE_ADD(NOW(), INTERVAL 30 DAY)
   AND cd.current_stock > 0;
   ```

4. **Mutasi Stok per Periode**
   ```sql
   SELECT 
       c.name,
       SUM(CASE WHEN t.type = 'masuk' THEN t.amount ELSE 0 END) as total_in,
       SUM(CASE WHEN t.type = 'keluar' THEN t.amount ELSE 0 END) as total_out
   FROM transactions t
   JOIN consumable_details cd ON t.consumable_detail_id = cd.id
   JOIN consumables c ON cd.consumable_id = c.id
   WHERE t.date BETWEEN '2025-01-01' AND '2025-12-31'
   GROUP BY c.id;
   ```

---

## 🚀 Scalability & Future Enhancements

### **Jika Sistem Perlu Scale Up:**

1. **Tambahkan Transaction Header** (tanpa breaking changes):
   ```sql
   CREATE TABLE transaction_headers (
       id BIGINT PRIMARY KEY,
       transaction_number VARCHAR(50) UNIQUE,
       date DATE,
       user_id BIGINT,
       notes TEXT
   );
   
   ALTER TABLE transactions 
       ADD COLUMN transaction_header_id BIGINT NULLABLE;
   ```

2. **Implementasi Soft Deletes**:
   ```php
   use Illuminate\Database\Eloquent\SoftDeletes;
   
   class ConsumableDetail extends Model {
       use SoftDeletes;
   }
   ```

3. **Audit Trail Enhancement**:
   ```sql
   CREATE TABLE audit_logs (
       id BIGINT PRIMARY KEY,
       user_id BIGINT,
       action VARCHAR(50),
       model VARCHAR(100),
       model_id BIGINT,
       old_values JSON,
       new_values JSON,
       created_at TIMESTAMP
   );
   ```

---

## ✅ Kesimpulan

### **Kekuatan Arsitektur Ini:**

1. ✅ **Normalized** - Memenuhi 3NF
2. ✅ **Traceable** - Semua transaksi tercatat
3. ✅ **Simple** - Mudah dipahami dan dimaintain
4. ✅ **FIFO-Ready** - Logic stok keluar otomatis
5. ✅ **Scalable** - Dapat ditingkatkan tanpa breaking changes
6. ✅ **Scope-Appropriate** - Sesuai kebutuhan sistem inventori kampus

### **Jawaban untuk Dosen:**

> "Sistem ini menggunakan **direct transaction-to-batch pattern** yang dioptimalkan untuk scope inventori kampus. Arsitektur ini memberikan **traceability penuh**, **FIFO automatic**, dan **maintainability tinggi** tanpa kompleksitas yang tidak diperlukan. Database sudah **fully normalized** (3NF) dan dapat di-scale up dengan menambahkan transaction header jika diperlukan di masa depan."

---

**Dokumentasi ini menunjukkan bahwa sistem Anda adalah hasil keputusan teknis yang matang, bukan implementasi asal-asalan.** ✅
