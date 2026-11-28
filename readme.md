**Database Point of Sales (PoS)  
Food and Beverages (FnB)**

Berikut adalah dokumentasi kamus data (_Data Dictionary_) lengkap yang menjelaskan fungsi setiap kolom (_field_) pada seluruh **15 tabel** di dalam skema database **pos_fnb**.

![ERD](images/0dddd9fc3894aa565cbf9787cf2a04145dded4c2c00aba4f59bb21eee6b467b5.png)  

**Modul 1: Katalog & Buku Menu**

**1\. Tabel categories**

Menyimpan pengelompokan tingkat pertama untuk kebutuhan sistem kasir (POS) sekaligus judul bab pada buku menu pelanggan.

| **Nama Field**  | **Tipe Data** | **Keterangan & Fungsi**                                                                                       |
| --------------- | ------------- | ------------------------------------------------------------------------------------------------------------- |
| category_id     | INT (PK)      | Nomor identitas unik kategori utama (_auto-increment_).                                                       |
| pos_code        | VARCHAR(10)   | Kode singkatan kategori di kasir dan Stock Keeping Unit (SKU). Misalnya: FD-MN, FD-SN, BV-SG.                 |
| pos_name        | VARCHAR(50)   | Nama kategori teknis untuk laporan analisis bisnis (contoh: Food – Main, Food – Snack, Beverage – Signature). |
| menu_book_title | VARCHAR(100)  | Judul deskriptif yang ditampilkan kepada pelanggan di buku menu fisik/digital.                                |
| printer_station | VARCHAR(20)   | Tujuan cetak tiket pesanan otomatis saat transaksi dibayar (KITCHEN, BAR, atau CASHIER).                      |
| display_order   | INT           | Urutan tampilan kategori di layar kasir dan halaman buku menu.                                                |

![categories](images/bde28435323818e5067c0ac16db56f33c2fcfce5e006cb66c84e25f91aae49b9.png)  

**2\. Tabel sub_categories**

Menyimpan pengelompokan lebih spesifik di bawah kategori utama untuk mempermudah navigasi menu dan analisis performa sub-kelompok.

| **Nama Field**  | **Tipe Data** | **Keterangan & Fungsi**                                                                |
| --------------- | ------------- | -------------------------------------------------------------------------------------- |
| sub_category_id | INT (PK)      | Nomor identitas unik sub-kategori.                                                     |
| category_id     | INT (FK)      | Merujuk ke categories.category_id sebagai kategori induknya.                           |
| sub_code        | VARCHAR(10)   | Kode singkatan sub-kategori (contoh: PKT untuk Paket Nasi, TRD untuk Teh Tradisional). |
| name            | VARCHAR(100)  | Nama sub-kategori yang tampil di buku menu dan filter POS.                             |
| display_order   | INT           | Urutan tampilan sub-kategori di dalam kategori induknya.                               |

![sub categories](images/24c0c830a29169c0bbcf9e7ab7d46b80679ed7a01c990322ef0933b00ee1b34a.png)  

**3\. Tabel products**

Menyimpan informasi induk suatu hidangan atau minuman tanpa membedakan ukuran porsinya.

| **Nama Field**  | **Tipe Data** | **Keterangan & Fungsi**                                                         |
| --------------- | ------------- | ------------------------------------------------------------------------------- |
| product_id      | INT (PK)      | Nomor identitas unik produk induk.                                              |
| sub_category_id | INT (FK)      | Merujuk ke sub_categories.sub_category_id.                                      |
| name            | VARCHAR(150)  | Nama utama menu (contoh: Jasmine Tea, Nasi Goreng Presiden).                    |
| description     | TEXT          | Penjelasan komposisi dan cita rasa menu untuk ditampilkan di buku menu/QR Menu. |
| is_signature    | BOOLEAN       | Penanda (TRUE/1) jika menu termasuk rekomendasi utama (_Chef's Favorite_).      |
| is_bundle       | BOOLEAN       | Penanda (TRUE/1) jika item ini merupakan menu paket gabungan (_Value Combo_).   |
| is_active       | BOOLEAN       | Status ketersediaan menu (TRUE = tampil di kasir, FALSE = disembunyikan/arsip). |
| created_at      | TIMESTAMP     | Waktu kapan data menu pertama kali ditambahkan ke sistem.                       |

![products](images/9e69c8617674f37d227b74c881c6cc981fa9dd903ab07f57bd1acba5c289ccd5.png)  

**4\. Tabel product_variants**

Memecah produk induk menjadi SKU terpisah berdasarkan ukuran porsi atau gelas (_Reguler_ vs _Jumbo_, _Personal_ vs _Sharing_).

| **Nama Field** | **Tipe Data** | **Keterangan & Fungsi**                                                                             |
| -------------- | ------------- | --------------------------------------------------------------------------------------------------- |
| variant_id     | INT (PK)      | Nomor identitas unik varian ukuran.                                                                 |
| product_id     | INT (FK)      | Merujuk ke products.product_id sebagai produk induknya.                                             |
| sku_code       | VARCHAR(30)   | Kode _Stock Keeping Unit_ unik per ukuran (contoh: BV-SG-002 untuk Reguler, BV-SG-003 untuk Jumbo). |
| variant_name   | VARCHAR(50)   | Label ukuran atau porsi (contoh: Reguler (14oz), Jumbo (22oz), Sharing 2-3 Pax).                    |
| base_price     | DECIMAL(12,2) | Harga jual standar sebelum pajak untuk transaksi _Dine-In_ dan _Take-Away_.                         |
| estimated_cogs | DECIMAL(12,2) | Estimasi Harga Pokok Penjualan (HPP) per porsi sesuai ukuran resepnya.                              |
| is_active      | BOOLEAN       | Status aktif varian ukuran tersebut di kasir.                                                       |

![variants](images/0d0ccbede7ff6f67e4bfb4bb06bfb0e60aea412575ab7f54861b35ea93d91056.png)  

**5\. Tabel bundle_items**

Mendefinisikan rincian item penyusun apabila suatu SKU merupakan menu paket (_Value Combo_).

| **Nama Field**    | **Tipe Data** | **Keterangan & Fungsi**                                                                                      |
| ----------------- | ------------- | ------------------------------------------------------------------------------------------------------------ |
| bundle_id         | INT (PK)      | Nomor identitas unik baris komposisi paket.                                                                  |
| parent_variant_id | INT (FK)      | Merujuk ke product_variants.variant_id milik SKU paket induk (contoh: CB-001).                               |
| child_variant_id  | INT (FK)      | Merujuk ke product_variants.variant_id milik menu satuan di dalam paket (contoh: Ayam Kremes + Jasmine Tea). |
| quantity          | INT           | Jumlah porsi item anak yang didapat dalam 1 paket tersebut.                                                  |

![bundle items](images/730197b6ebe4f81abcfc08e8d828fb67d17202b23c74093f85902b80e135aef8.png) 

**Modul 2: Kustomisasi (_Modifiers_)**

**6\. Tabel modifier_groups**

Menyimpan kelompok opsi tambahan atau preferensi penyajian beserta aturan pemilihannya di layar kasir.

| **Nama Field** | **Tipe Data** | **Keterangan & Fungsi**                                                                   |
| -------------- | ------------- | ----------------------------------------------------------------------------------------- |
| group_id       | INT (PK)      | Nomor identitas unik grup _modifier_.                                                     |
| name           | VARCHAR(100)  | Nama kelompok opsi (contoh: Opsi Panas/Dingin, Takaran Gula, Extra Topping).              |
| selection_type | VARCHAR(20)   | Jenis pilihan: SINGLE (hanya boleh pilih 1) atau MULTIPLE (bisa pilih lebih dari 1).      |
| is_required    | BOOLEAN       | Jika TRUE, kasir wajib memilih opsi ini sebelum menyimpan pesanan (misal: tingkat pedas). |
| min_select     | INT           | Jumlah minimal opsi yang harus dipilih pelanggan.                                         |
| max_select     | INT           | Jumlah maksimal opsi yang boleh dipilih pelanggan.                                        |

![modifier groups](images/4ff0190b16280b271ce853c9849ffa4b18dee0aa933dea8a3e35073df39c2564.png)  

**7\. Tabel modifiers**

Menyimpan daftar item pilihan di dalam setiap grup _modifier_, baik yang gratis maupun berbayar.

| **Nama Field** | **Tipe Data** | **Keterangan & Fungsi**                                                               |
| -------------- | ------------- | ------------------------------------------------------------------------------------- |
| modifier_id    | INT (PK)      | Nomor identitas unik opsi _modifier_.                                                 |
| group_id       | INT (FK)      | Merujuk ke modifier_groups.group_id.                                                  |
| name           | VARCHAR(100)  | Nama pilihan opsi (contoh: Less Sugar, Iced, Extra Cincau, Extra Telur Ceplok).       |
| extra_price    | DECIMAL(12,2) | Tambahan harga jual ke pelanggan (0 untuk _Free Modifier_, >0 untuk _Paid Modifier_). |
| extra_cogs     | DECIMAL(12,2) | Tambahan biaya modal/HPP jika opsi tersebut memakai bahan baku ekstra.                |
| is_active      | BOOLEAN       | Status ketersediaan opsi _modifier_ di kasir.                                         |

![modifiers](images/aea590e1cf2b486a67a1fa0e62d4228cccfb42f91b22cc7e05bb12555ca65553.png)  

**8\. Tabel product_modifier_groups**

Tabel penghubung (_junction table_) relasi _Many-to-Many_ antara produk dan grup _modifier_.

| **Nama Field** | **Tipe Data** | **Keterangan & Fungsi**                                                 |
| -------------- | ------------- | ----------------------------------------------------------------------- |
| product_id     | INT (PK, FK)  | Merujuk ke products.product_id.                                         |
| group_id       | INT (PK, FK)  | Merujuk ke modifier_groups.group_id yang berlaku untuk produk tersebut. |

![product modifier groups](images/520757276e1ba5ab283cbb1de93e09cbec8207ad9ae3e159cd68ba9c1659d838.png)  

**Modul 3: Harga Kanal & Inventaris (_Resep / HPP_)**

**9\. Tabel sales_channels**

Menyimpan kanal penjualan serta aturan pajak, _service charge_, dan _mark-up_ harga bawaan masing-masing kanal.

| **Nama Field**     | **Tipe Data** | **Keterangan & Fungsi**                                                                   |
| ------------------ | ------------- | ----------------------------------------------------------------------------------------- |
| channel_id         | INT (PK)      | Nomor identitas unik kanal penjualan.                                                     |
| channel_code       | VARCHAR(20)   | Kode unik kanal (DINE_IN, TAKE_AWAY, GOFOOD, GRABFOOD).                                   |
| channel_name       | VARCHAR(50)   | Nama kanal penjualan yang tampil di kasir dan laporan omzet.                              |
| service_charge_pct | DECIMAL(5,2)  | Persentase biaya layanan otomatis (contoh: 5.00 untuk _Dine-In_, 0.00 untuk _Take-Away_). |
| tax_pb1_pct        | DECIMAL(5,2)  | Persentase pajak restoran PB1 (standar 10.00).                                            |
| default_markup_pct | DECIMAL(5,2)  | Persentase kenaikan harga bawaan (contoh: 20.00 untuk aplikasi pesan-antar daring).       |

![sales channels](images/137f72148f8b45b02046a1cc1347ac2312280f8457b33559e0af9bea47ba2d66.png)  

**10\. Tabel product_channel_prices**

Menyimpan daftar harga jual khusus yang telah dibulatkan untuk setiap varian produk pada tiap kanal penjualan.

| **Nama Field** | **Tipe Data** | **Keterangan & Fungsi**                                                     |
| -------------- | ------------- | --------------------------------------------------------------------------- |
| variant_id     | INT (PK, FK)  | Merujuk ke product_variants.variant_id.                                     |
| channel_id     | INT (PK, FK)  | Merujuk ke sales_channels.channel_id.                                       |
| channel_price  | DECIMAL(12,2) | Harga jual spesifik pada kanal tersebut (misal: harga _mark-up_ di GoFood). |

![product channel prices](images/8eb676e606cb3ab3d0f3b5c5eefa8fc754d4f4f6d22b30cfedfe289a499cddb0.png)  

**11\. Tabel ingredients**

Menyimpan data master seluruh bahan baku masakan, minuman, serta kemasan _take-away_.

| **Nama Field**  | **Tipe Data** | **Keterangan & Fungsi**                                                      |
| --------------- | ------------- | ---------------------------------------------------------------------------- |
| ingredient_id   | INT (PK)      | Nomor identitas unik bahan baku atau kemasan.                                |
| ingredient_code | VARCHAR(30)   | Kode inventaris gudang (contoh: ING-001 untuk bahan, PKG-001 untuk kemasan). |
| name            | VARCHAR(100)  | Nama bahan baku atau kemasan (contoh: Daun Teh Melati, Gelas Cup 22oz).      |
| unit            | VARCHAR(20)   | Satuan ukur terkecil dalam resep (gram, ml, pcs).                            |
| unit_cost       | DECIMAL(12,4) | Harga modal per 1 satuan terkecil untuk kalkulasi HPP yang presisi.          |
| current_stock   | DECIMAL(12,2) | Saldo jumlah stok terkini yang tersedia di gudang/gerai.                     |

![ingredients](images/69ee4f7b7a073d38483a5a3895d2b44ed63491b6675630447b90607576575fd3.png)  

**12\. Tabel recipes**

Menyimpan takaran resep (_Bill of Materials_) untuk memotong stok otomatis dan menentukan kemasan khusus _take-away_.

| **Nama Field**   | **Tipe Data** | **Keterangan & Fungsi**                                                                           |
| ---------------- | ------------- | ------------------------------------------------------------------------------------------------- |
| recipe_id        | INT (PK)      | Nomor identitas unik baris resep.                                                                 |
| variant_id       | INT (FK)      | Merujuk ke product_variants.variant_id (diisi jika resep milik menu utama/varian).                |
| modifier_id      | INT (FK)      | Merujuk ke modifiers.modifier_id (diisi jika resep milik _Paid Modifier_ seperti _Extra Telur_).  |
| ingredient_id    | INT (FK)      | Merujuk ke ingredients.ingredient_id bahan baku/kemasan yang dipakai.                             |
| quantity_needed  | DECIMAL(10,3) | Jumlah takaran bahan yang berkurang setiap 1 porsi terjual.                                       |
| apply_on_channel | VARCHAR(20)   | Penentu kondisi pemotongan stok: ALL (semua pesanan) atau TAKE_AWAY (khusus kemasan bawa pulang). |

![recipes](images/05f6d47ea29741b3197a9dd009846de9788ecdd7c4644de6f1c12f35e8840405.png)  

**Modul 4: Transaksi Kasir (_POS_) & Analisis Bisnis**

**13\. Tabel orders**

Menyimpan data header struk transaksi penjualan untuk analisis omzet, jam sibuk, dan rata-rata belanja tamu.

| **Nama Field**        | **Tipe Data** | **Keterangan & Fungsi**                                                       |
| --------------------- | ------------- | ----------------------------------------------------------------------------- |
| order_id              | INT (PK)      | Nomor identitas unik transaksi.                                               |
| receipt_number        | VARCHAR(50)   | Nomor faktur/struk tercetak (contoh: INV-20261128-001).                       |
| channel_id            | INT (FK)      | Merujuk ke sales_channels.channel_id untuk mengetahui sumber transaksi.       |
| order_time            | TIMESTAMP     | Tanggal dan jam transaksi terjadi (digunakan untuk analisis _peak hours_).    |
| guest_count           | INT           | Jumlah tamu dalam satu transaksi (untuk menghitung _Average Spend per Head_). |
| subtotal              | DECIMAL(12,2) | Total harga seluruh item dan _modifier_ sebelum diskon, layanan, dan pajak.   |
| discount_amount       | DECIMAL(12,2) | Total nominal potongan harga/promo pada transaksi tersebut.                   |
| service_charge_amount | DECIMAL(12,2) | Nominal biaya layanan yang dikenakan (Rp0 jika _Take-Away_).                  |
| tax_amount            | DECIMAL(12,2) | Nominal pajak restoran PB1 yang dipungut.                                     |
| grand_total           | DECIMAL(12,2) | Total akhir tagihan yang dibayarkan oleh pelanggan.                           |
| payment_method        | VARCHAR(30)   | Metode pembayaran (CASH, QRIS, DEBIT, ONLINE_WALLET).                         |

![orders](images/dc9e9c4268ca420f8ef6d97761df387ee30f99163cd2d69ff7bc4073c993f1b9.png)  

**14\. Tabel order_items**

Menyimpan rincian baris menu yang dibeli dalam satu struk transaksi sekaligus mengunci histori harga dan HPP saat transaksi terjadi.

| **Nama Field**     | **Tipe Data** | **Keterangan & Fungsi**                                                                                    |
| ------------------ | ------------- | ---------------------------------------------------------------------------------------------------------- |
| order_item_id      | INT (PK)      | Nomor identitas unik baris item pesanan.                                                                   |
| order_id           | INT (FK)      | Merujuk ke orders.order_id.                                                                                |
| variant_id         | INT (FK)      | Merujuk ke product_variants.variant_id (SKU varian yang dibeli).                                           |
| quantity           | INT           | Jumlah porsi yang dipesan.                                                                                 |
| unit_price_sold    | DECIMAL(12,2) | Harga satuan saat transaksi terjadi (mengunci data agar tidak berubah jika harga menu naik di masa depan). |
| unit_cogs_recorded | DECIMAL(12,2) | HPP satuan saat transaksi terjadi untuk akurasi laporan laba kotor historis.                               |
| total_line_price   | DECIMAL(12,2) | Total harga baris ((unit_price_sold + total_modifier_price) \* quantity).                                  |

![order items](images/921d8c16d5426ed0e0a1fde057f6286aed0afd1b3762bc925b93f09f3b0a0c5b.png)  

**15\. Tabel order_item_modifiers**

Menyimpan rincian opsi _modifier_ (gratis maupun berbayar) yang dipilih pelanggan pada setiap baris item pesanan.

| **Nama Field**         | **Tipe Data** | **Keterangan & Fungsi**                                                              |
| ---------------------- | ------------- | ------------------------------------------------------------------------------------ |
| order_item_mod_id      | INT (PK)      | Nomor identitas unik baris _modifier_ pesanan.                                       |
| order_item_id          | INT (FK)      | Merujuk ke order_items.order_item_id sebagai menu induk yang dikustomisasi.          |
| modifier_id            | INT (FK)      | Merujuk ke modifiers.modifier_id yang dipilih.                                       |
| modifier_price_sold    | DECIMAL(12,2) | Harga _modifier_ yang dibebankan saat transaksi (0 jika _Free Modifier_).            |
| modifier_cogs_recorded | DECIMAL(12,2) | Tambahan HPP _modifier_ saat transaksi untuk menghitung margin bersih secara akurat. |

![order item modifiers](images/5a5b48ac579eef2435694fcb4c28fb85696d57de4201311d2fed4fddefdab5c4.png) 

**Data Definition Language (DDL)**

```
-- =========================================================================
-- SKEMA DATABASE POS & MENU ENGINEERING (MYSQL / MARIADB)
-- DDL (15 Tabel), DML, dan 6 View
-- =========================================================================
-- 1. PEMBUATAN & PEMILIHAN DATABASE
CREATE DATABASE IF NOT EXISTS `pos_fnb`
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
USE `pos_fnb`;
-- =========================================================================
-- 2. DDL: PEMBUATAN 15 TABEL RELASIONAL (ENGINE=InnoDB)
-- =========================================================================
CREATE TABLE `categories` (
    `category_id` INT AUTO_INCREMENT PRIMARY KEY,
    `pos_code` VARCHAR(10) NOT NULL UNIQUE,
    `pos_name` VARCHAR(50) NOT NULL,
    `menu_book_title` VARCHAR(100) NOT NULL,
    `printer_station` VARCHAR(20) NOT NULL,
    `display_order` INT DEFAULT 0
) ENGINE=InnoDB;
CREATE TABLE `sub_categories` (
    `sub_category_id` INT AUTO_INCREMENT PRIMARY KEY,
    `category_id` INT NOT NULL,
    `sub_code` VARCHAR(10) NOT NULL,
    `name` VARCHAR(100) NOT NULL,
    `display_order` INT DEFAULT 0,
    CONSTRAINT `fk_subcat_category` FOREIGN KEY (`category_id`)
        REFERENCES `categories`(`category_id`) ON DELETE CASCADE
) ENGINE=InnoDB;
CREATE TABLE `products` (
    `product_id` INT AUTO_INCREMENT PRIMARY KEY,
    `sub_category_id` INT NOT NULL,
    `name` VARCHAR(150) NOT NULL,
    `description` TEXT,
    `is_signature` BOOLEAN DEFAULT FALSE,
    `is_bundle` BOOLEAN DEFAULT FALSE,
    `is_active` BOOLEAN DEFAULT TRUE,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT `fk_product_subcat` FOREIGN KEY (`sub_category_id`)
        REFERENCES `sub_categories`(`sub_category_id`) ON DELETE RESTRICT
) ENGINE=InnoDB;
CREATE TABLE `product_variants` (
    `variant_id` INT AUTO_INCREMENT PRIMARY KEY,
    `product_id` INT NOT NULL,
    `sku_code` VARCHAR(30) NOT NULL UNIQUE,
    `variant_name` VARCHAR(50) NOT NULL,
    `base_price` DECIMAL(12, 2) NOT NULL,
    `estimated_cogs` DECIMAL(12, 2) DEFAULT 0.00,
    `is_active` BOOLEAN DEFAULT TRUE,
    CONSTRAINT `fk_variant_product` FOREIGN KEY (`product_id`)
        REFERENCES `products`(`product_id`) ON DELETE CASCADE
) ENGINE=InnoDB;
CREATE TABLE `bundle_items` (
    `bundle_id` INT AUTO_INCREMENT PRIMARY KEY,
    `parent_variant_id` INT NOT NULL,
    `child_variant_id` INT NOT NULL,
    `quantity` INT NOT NULL DEFAULT 1,
    CONSTRAINT `fk_bundle_parent` FOREIGN KEY (`parent_variant_id`)
        REFERENCES `product_variants`(`variant_id`) ON DELETE CASCADE,
    CONSTRAINT `fk_bundle_child` FOREIGN KEY (`child_variant_id`)
        REFERENCES `product_variants`(`variant_id`) ON DELETE RESTRICT
) ENGINE=InnoDB;
CREATE TABLE `modifier_groups` (
    `group_id` INT AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(100) NOT NULL,
    `selection_type` VARCHAR(20) NOT NULL,
    `is_required` BOOLEAN DEFAULT FALSE,
    `min_select` INT DEFAULT 0,
    `max_select` INT DEFAULT 1
) ENGINE=InnoDB;
CREATE TABLE `modifiers` (
    `modifier_id` INT AUTO_INCREMENT PRIMARY KEY,
    `group_id` INT NOT NULL,
    `name` VARCHAR(100) NOT NULL,
    `extra_price` DECIMAL(12, 2) DEFAULT 0.00,
    `extra_cogs` DECIMAL(12, 2) DEFAULT 0.00,
    `is_active` BOOLEAN DEFAULT TRUE,
    CONSTRAINT `fk_modifier_group` FOREIGN KEY (`group_id`)
        REFERENCES `modifier_groups`(`group_id`) ON DELETE CASCADE
) ENGINE=InnoDB;
CREATE TABLE `product_modifier_groups` (
    `product_id` INT NOT NULL,
    `group_id` INT NOT NULL,
    PRIMARY KEY (`product_id`, `group_id`),
    CONSTRAINT `fk_pmg_product` FOREIGN KEY (`product_id`)
        REFERENCES `products`(`product_id`) ON DELETE CASCADE,
    CONSTRAINT `fk_pmg_group` FOREIGN KEY (`group_id`)
        REFERENCES `modifier_groups`(`group_id`) ON DELETE CASCADE
) ENGINE=InnoDB;
CREATE TABLE `sales_channels` (
    `channel_id` INT AUTO_INCREMENT PRIMARY KEY,
    `channel_code` VARCHAR(20) NOT NULL UNIQUE,
    `channel_name` VARCHAR(50) NOT NULL,
    `service_charge_pct` DECIMAL(5, 2) DEFAULT 0.00,
    `tax_pb1_pct` DECIMAL(5, 2) DEFAULT 10.00,
    `default_markup_pct` DECIMAL(5, 2) DEFAULT 0.00
) ENGINE=InnoDB;
CREATE TABLE `product_channel_prices` (
    `variant_id` INT NOT NULL,
    `channel_id` INT NOT NULL,
    `channel_price` DECIMAL(12, 2) NOT NULL,
    PRIMARY KEY (`variant_id`, `channel_id`),
    CONSTRAINT `fk_pcp_variant` FOREIGN KEY (`variant_id`)
        REFERENCES `product_variants`(`variant_id`) ON DELETE CASCADE,
    CONSTRAINT `fk_pcp_channel` FOREIGN KEY (`channel_id`)
        REFERENCES `sales_channels`(`channel_id`) ON DELETE CASCADE
) ENGINE=InnoDB;
CREATE TABLE `ingredients` (
    `ingredient_id` INT AUTO_INCREMENT PRIMARY KEY,
    `ingredient_code` VARCHAR(30) NOT NULL UNIQUE,
    `name` VARCHAR(100) NOT NULL,
    `unit` VARCHAR(20) NOT NULL,
    `unit_cost` DECIMAL(12, 4) NOT NULL,
    `current_stock` DECIMAL(12, 2) DEFAULT 0.00
) ENGINE=InnoDB;
CREATE TABLE `recipes` (
    `recipe_id` INT AUTO_INCREMENT PRIMARY KEY,
    `variant_id` INT NULL,
    `modifier_id` INT NULL,
    `ingredient_id` INT NOT NULL,
    `quantity_needed` DECIMAL(10, 3) NOT NULL,
    `apply_on_channel` VARCHAR(20) DEFAULT 'ALL',
    CONSTRAINT `fk_recipe_variant` FOREIGN KEY (`variant_id`)
        REFERENCES `product_variants`(`variant_id`) ON DELETE CASCADE,
    CONSTRAINT `fk_recipe_modifier` FOREIGN KEY (`modifier_id`)
        REFERENCES `modifiers`(`modifier_id`) ON DELETE CASCADE,
    CONSTRAINT `fk_recipe_ingredient` FOREIGN KEY (`ingredient_id`)
        REFERENCES `ingredients`(`ingredient_id`) ON DELETE RESTRICT
) ENGINE=InnoDB;
CREATE TABLE `orders` (
    `order_id` INT AUTO_INCREMENT PRIMARY KEY,
    `receipt_number` VARCHAR(50) NOT NULL UNIQUE,
    `channel_id` INT NOT NULL,
    `order_time` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `guest_count` INT DEFAULT 1,
    `subtotal` DECIMAL(12, 2) NOT NULL,
    `discount_amount` DECIMAL(12, 2) DEFAULT 0.00,
    `service_charge_amount` DECIMAL(12, 2) DEFAULT 0.00,
    `tax_amount` DECIMAL(12, 2) DEFAULT 0.00,
    `grand_total` DECIMAL(12, 2) NOT NULL,
    `payment_method` VARCHAR(30) NOT NULL,
    CONSTRAINT `fk_order_channel` FOREIGN KEY (`channel_id`)
        REFERENCES `sales_channels`(`channel_id`) ON DELETE RESTRICT
) ENGINE=InnoDB;
CREATE TABLE `order_items` (
    `order_item_id` INT AUTO_INCREMENT PRIMARY KEY,
    `order_id` INT NOT NULL,
    `variant_id` INT NOT NULL,
    `quantity` INT NOT NULL,
    `unit_price_sold` DECIMAL(12, 2) NOT NULL,
    `unit_cogs_recorded` DECIMAL(12, 2) NOT NULL,
    `total_line_price` DECIMAL(12, 2) NOT NULL,
    CONSTRAINT `fk_oi_order` FOREIGN KEY (`order_id`)
        REFERENCES `orders`(`order_id`) ON DELETE CASCADE,
    CONSTRAINT `fk_oi_variant` FOREIGN KEY (`variant_id`)
        REFERENCES `product_variants`(`variant_id`) ON DELETE RESTRICT
) ENGINE=InnoDB;
CREATE TABLE `order_item_modifiers` (
    `order_item_mod_id` INT AUTO_INCREMENT PRIMARY KEY,
    `order_item_id` INT NOT NULL,
    `modifier_id` INT NOT NULL,
    `modifier_price_sold` DECIMAL(12, 2) DEFAULT 0.00,
    `modifier_cogs_recorded` DECIMAL(12, 2) DEFAULT 0.00,
    CONSTRAINT `fk_oim_order_item` FOREIGN KEY (`order_item_id`)
        REFERENCES `order_items`(`order_item_id`) ON DELETE CASCADE,
    CONSTRAINT `fk_oim_modifier` FOREIGN KEY (`modifier_id`)
        REFERENCES `modifiers`(`modifier_id`) ON DELETE RESTRICT
) ENGINE=InnoDB;
```

**Data Manipulation Language (DML)**

```
-- =========================================================================
-- 3. DML: PENGISIAN DATA MASTER & TRANSAKSI
-- =========================================================================
INSERT INTO `categories` (`category_id`, `pos_code`, `pos_name`, `menu_book_title`, `printer_station`, `display_order`) VALUES
(1, 'FD-MN', 'Food - Main', 'Hidangan Utama Nusantara & Favorit', 'KITCHEN', 1),
(2, 'FD-SH', 'Food - Sharing', 'Lauk Tengah & Sajian Berbagi', 'KITCHEN', 2),
(3, 'FD-SN', 'Food - Snack', 'Kudapan & Teman Minum Teh', 'KITCHEN', 3),
(4, 'BV-SG', 'Beverage - Signature', 'Signature Tea & Teh Kreasi', 'BAR', 4),
(5, 'BV-BS', 'Beverage - Basic', 'Minuman Segar & Klasik', 'BAR', 5),
(6, 'DS-PR', 'Dessert & Promo', 'Pencuci Mulut & Paket Hemat', 'BAR', 6);
INSERT INTO `sub_categories` (`sub_category_id`, `category_id`, `sub_code`, `name`, `display_order`) VALUES
(1, 1, 'PKT', 'Paket Nasi & Lauk Komplit', 1),
(2, 1, 'NSG', 'Nasi Goreng & Olahan Mi', 2),
(3, 1, 'KUH', 'Hidangan Berkuah (Soup)', 3),
(4, 2, 'LKT', 'Lauk Tengah Keluarga', 1),
(5, 3, 'GRH', 'Kudapan Gurih (Savory)', 1),
(6, 3, 'MNS', 'Kudapan Manis (Sweet)', 2),
(7, 4, 'TRD', 'Teh Tradisional & Poci', 1),
(8, 4, 'KRS', 'Teh Kreasi Buah & Latte', 2),
(9, 5, 'BLD', 'Ice Blended & Jus Segar', 1),
(10, 6, 'CMB', 'Menu Paket (Value Combo)', 1);
INSERT INTO `products` (`product_id`, `sub_category_id`, `name`, `description`, `is_signature`, `is_bundle`) VALUES
(1, 1, 'Paket Ayam Goreng Kremes', 'Ayam kampung ungkep bumbu rempah dengan taburan kremes gurih, nasi putih, sayur asam, dan sambal terasi.', TRUE, FALSE),
(2, 2, 'Nasi Goreng Presiden', 'Nasi goreng spesial khas Tong Tji disajikan dengan telur mata sapi, sate ayam, dan acar segar.', TRUE, FALSE),
(3, 3, 'Soto Betawi', 'Potongan daging sapi empuk dalam kuah santan gurih berempah lengkap dengan emping dan nasi putih.', FALSE, FALSE),
(4, 4, 'Ayam Gulai ala Minang', 'Olahan ayam bumbu gulai kental khas Minang untuk porsi berbagi 2-3 orang.', FALSE, FALSE),
(5, 5, 'Tempe Mendoan ala Tong Tji', 'Tempe iris tipis digoreng setengah matang dengan balutan tepung daun bawang dan sambal kecap.', TRUE, FALSE),
(6, 6, 'Singkong Santan Gurih', 'Singkong pulen kukus disiram saus santan manis gurih dan taburan wijen.', FALSE, FALSE),
(7, 7, 'Jasmine Tea', 'Seduhan teh melati asli khas Tong Tji yang harum dan menyegarkan.', TRUE, FALSE),
(8, 7, 'Traditional Javanese Tea (Teh Poci)', 'Teh seduh klasik dalam poci tanah liat disajikan bersama gula batu asli.', TRUE, FALSE),
(9, 8, 'Green Tea Lychee', 'Perpaduan teh hijau melati dengan sirup leci dan buah leci utuh.', FALSE, FALSE),
(10, 8, 'Tong Tji Milk Tea', 'Racikan teh hitam pekat dengan susu segar creamy.', FALSE, FALSE),
(11, 10, 'Paket Hemat Nusantara 1', '1 Paket Ayam Goreng Kremes + 1 Jasmine Tea Reguler.', FALSE, TRUE);
INSERT INTO `product_variants` (`variant_id`, `product_id`, `sku_code`, `variant_name`, `base_price`, `estimated_cogs`) VALUES
(1, 1, 'FD-MN-001', 'Personal', 48000.00, 16500.00),
(2, 2, 'FD-MN-009', 'Personal', 45000.00, 14000.00),
(3, 3, 'FD-MN-014', 'Personal', 52000.00, 18500.00),
(4, 4, 'FD-SH-001', 'Sharing (2-3 Pax)', 120000.00, 42000.00),
(5, 5, 'FD-SN-001', 'Reguler (4 Pcs)', 28000.00, 7500.00),
(6, 6, 'FD-SN-008', 'Reguler', 28000.00, 7000.00),
(7, 7, 'BV-SG-002', 'Reguler (14oz)', 12000.00, 2200.00),
(8, 7, 'BV-SG-003', 'Jumbo (22oz)', 16000.00, 3100.00),
(9, 8, 'BV-SG-001', '1 Set Poci', 20000.00, 4000.00),
(10, 9, 'BV-SG-007', 'Reguler (16oz)', 23000.00, 5800.00),
(11, 10, 'BV-SG-010', 'Reguler (16oz)', 22000.00, 5200.00),
(12, 11, 'CB-001', 'Paket 1 Orang', 54000.00, 18700.00);
INSERT INTO `bundle_items` (`parent_variant_id`, `child_variant_id`, `quantity`) VALUES
(12, 1, 1),
(12, 7, 1);
INSERT INTO `modifier_groups` (`group_id`, `name`, `selection_type`, `is_required`, `min_select`, `max_select`) VALUES
(1, 'Pilihan Suhu', 'SINGLE', TRUE, 1, 1),
(2, 'Takaran Gula', 'SINGLE', TRUE, 1, 1),
(3, 'Takaran Es', 'SINGLE', FALSE, 0, 1),
(4, 'Extra Topping Minuman', 'MULTIPLE', FALSE, 0, 3),
(5, 'Tingkat Kepedasan', 'SINGLE', TRUE, 1, 1),
(6, 'Extra Lauk / Pelengkap', 'MULTIPLE', FALSE, 0, 3);
INSERT INTO `modifiers` (`modifier_id`, `group_id`, `name`, `extra_price`, `extra_cogs`) VALUES
(1, 1, 'Iced (Dingin)', 0.00, 0.00),
(2, 1, 'Hot (Panas)', 0.00, 0.00),
(3, 2, 'Normal Sugar (100%)', 0.00, 0.00),
(4, 2, 'Less Sugar (50%)', 0.00, 0.00),
(5, 2, 'No Sugar (0%)', 0.00, 0.00),
(6, 3, 'Normal Ice', 0.00, 0.00),
(7, 3, 'Less Ice', 0.00, 0.00),
(8, 3, 'No Ice', 0.00, 0.00),
(9, 5, 'Tidak Pedas', 0.00, 0.00),
(10, 5, 'Pedas Sedang', 0.00, 0.00),
(11, 5, 'Ekstra Pedas', 0.00, 0.00),
(12, 4, 'Extra Cincau Hitam', 5000.00, 1200.00),
(13, 4, 'Extra Nata de Coco', 5000.00, 1300.00),
(14, 4, 'Ganti Gula Batu / Madu', 4000.00, 1000.00),
(15, 6, 'Extra Telur Ceplok', 6000.00, 2000.00),
(16, 6, 'Extra Kremesan', 5000.00, 1100.00),
(17, 6, 'Extra Sambal Terasi', 3000.00, 700.00);
INSERT INTO `product_modifier_groups` (`product_id`, `group_id`) VALUES
(1, 5), (1, 6),
(2, 5), (2, 6),
(7, 1), (7, 2), (7, 3), (7, 4),
(9, 2), (9, 3), (9, 4),
(10, 1), (10, 2), (10, 4);
INSERT INTO `sales_channels` (`channel_id`, `channel_code`, `channel_name`, `service_charge_pct`, `tax_pb1_pct`, `default_markup_pct`) VALUES
(1, 'DINE_IN', 'Dine-In (Makan di Tempat)', 5.00, 10.00, 0.00),
(2, 'TAKE_AWAY', 'Take-Away (Bawa Pulang)', 0.00, 10.00, 0.00),
(3, 'GOFOOD', 'GoFood Online Delivery', 0.00, 10.00, 20.00);
INSERT INTO `product_channel_prices` (`variant_id`, `channel_id`, `channel_price`) VALUES
(1, 1, 48000.00), (1, 2, 48000.00), (1, 3, 58000.00),
(2, 1, 45000.00), (2, 2, 45000.00), (2, 3, 54000.00),
(5, 1, 28000.00), (5, 2, 28000.00), (5, 3, 34000.00),
(7, 1, 12000.00), (7, 2, 12000.00), (7, 3, 15000.00),
(8, 1, 16000.00), (8, 2, 16000.00), (8, 3, 19500.00);
INSERT INTO `ingredients` (`ingredient_id`, `ingredient_code`, `name`, `unit`, `unit_cost`, `current_stock`) VALUES
(1, 'ING-001', 'Daun Teh Melati Kering', 'gram', 120.0000, 5000.00),
(2, 'ING-002', 'Gula Pasir Cair (Simple Syrup)', 'ml', 18.0000, 10000.00),
(3, 'ING-003', 'Ayam Kampung Potong Ungkep', 'pcs', 11500.0000, 100.00),
(4, 'ING-004', 'Beras Putih', 'gram', 15.0000, 25000.00),
(5, 'ING-005', 'Cincau Hitam Potong', 'gram', 24.0000, 3000.00),
(6, 'ING-006', 'Kremesan Ayam Siap Saji', 'gram', 36.6667, 2000.00),
(7, 'PKG-001', 'Gelas Plastik Cup 14oz + Lid', 'pcs', 650.0000, 500.00),
(8, 'PKG-002', 'Gelas Plastik Cup 22oz + Lid', 'pcs', 950.0000, 500.00),
(9, 'PKG-003', 'Lunch Box Paper Kraft + Sendok', 'pcs', 1400.0000, 400.00);
-- Resep Menu Utama, Kemasan Take-Away, & Paid Modifiers
INSERT INTO `recipes` (`variant_id`, `modifier_id`, `ingredient_id`, `quantity_needed`, `apply_on_channel`) VALUES
(7, NULL, 1, 5.000, 'ALL'),
(7, NULL, 2, 30.000, 'ALL'),
(7, NULL, 7, 1.000, 'TAKE_AWAY'),
(8, NULL, 1, 8.000, 'ALL'),
(8, NULL, 2, 50.000, 'ALL'),
(8, NULL, 8, 1.000, 'TAKE_AWAY'),
(1, NULL, 3, 1.000, 'ALL'),
(1, NULL, 4, 150.000, 'ALL'),
(1, NULL, 9, 1.000, 'TAKE_AWAY'),
-- Resep khusus Paid Modifier (Extra Cincau & Extra Kremesan)
(NULL, 12, 5, 50.000, 'ALL'),
(NULL, 16, 6, 30.000, 'ALL');
-- Simulasi Transaksi 1 (Dine-In)
INSERT INTO `orders` (`order_id`, `receipt_number`, `channel_id`, `order_time`, `guest_count`, `subtotal`, `discount_amount`, `service_charge_amount`, `tax_amount`, `grand_total`, `payment_method`) VALUES
(1, 'INV-20261128-001', 1, '2026-11-28 12:30:00', 2, 114000.00, 0.00, 5700.00, 11970.00, 131670.00, 'QRIS');
INSERT INTO `order_items` (`order_item_id`, `order_id`, `variant_id`, `quantity`, `unit_price_sold`, `unit_cogs_recorded`, `total_line_price`) VALUES
(1, 1, 1, 1, 48000.00, 16500.00, 53000.00),
(2, 1, 2, 1, 45000.00, 14000.00, 45000.00),
(3, 1, 8, 1, 16000.00, 3100.00, 16000.00);
INSERT INTO `order_item_modifiers` (`order_item_id`, `modifier_id`, `modifier_price_sold`, `modifier_cogs_recorded`) VALUES
(1, 10, 0.00, 0.00),
(1, 16, 5000.00, 1100.00),
(2, 11, 0.00, 0.00),
(3, 1, 0.00, 0.00),
(3, 4, 0.00, 0.00);
-- Simulasi Transaksi 2 (Take-Away)
INSERT INTO `orders` (`order_id`, `receipt_number`, `channel_id`, `order_time`, `guest_count`, `subtotal`, `discount_amount`, `service_charge_amount`, `tax_amount`, `grand_total`, `payment_method`) VALUES
(2, 'INV-20261128-002', 2, '2026-11-28 15:45:00', 1, 56000.00, 0.00, 0.00, 5600.00, 61600.00, 'CASH');
INSERT INTO `order_items` (`order_item_id`, `order_id`, `variant_id`, `quantity`, `unit_price_sold`, `unit_cogs_recorded`, `total_line_price`) VALUES
(4, 2, 5, 1, 28000.00, 7500.00, 28000.00),
(5, 2, 10, 1, 23000.00, 5800.00, 28000.00);
INSERT INTO `order_item_modifiers` (`order_item_id`, `modifier_id`, `modifier_price_sold`, `modifier_cogs_recorded`) VALUES
(5, 4, 0.00, 0.00),
(5, 12, 5000.00, 1200.00);
```

**DML View – Untuk Report**

```
-- =========================================================================
-- 4. VIEWS ANALISIS BISNIS (6 VIEW)
-- =========================================================================
-- View 1: Profitabilitas & Margin per Kategori
CREATE VIEW `vw_laporan_profit_kategori` AS
SELECT
    c.pos_code AS kode_kategori,
    c.pos_name AS kategori_pos,
    SUM(oi.quantity) AS total_porsi_terjual,
    SUM(oi.total_line_price) AS total_omzet,
    SUM((oi.unit_cogs_recorded * oi.quantity) + COALESCE(mod_data.total_mod_cogs, 0)) AS total_hpp,
    SUM(oi.total_line_price) - SUM((oi.unit_cogs_recorded * oi.quantity) + COALESCE(mod_data.total_mod_cogs, 0)) AS laba_kotor,
    ROUND(
        ((SUM(oi.total_line_price) - SUM((oi.unit_cogs_recorded * oi.quantity) + COALESCE(mod_data.total_mod_cogs, 0)))
        / NULLIF(SUM(oi.total_line_price), 0)) * 100, 2
    ) AS gross_margin_pct
FROM order_items oi
JOIN product_variants pv ON oi.variant_id = pv.variant_id
JOIN products p ON pv.product_id = p.product_id
JOIN sub_categories sc ON p.sub_category_id = sc.sub_category_id
JOIN categories c ON sc.category_id = c.category_id
LEFT JOIN (
    SELECT
        order_item_id,
        SUM(modifier_cogs_recorded) AS total_mod_cogs
    FROM order_item_modifiers
    GROUP BY order_item_id
) mod_data ON oi.order_item_id = mod_data.order_item_id
GROUP BY c.category_id, c.pos_code, c.pos_name;
-- View 2: Matriks Menu Engineering per SKU
CREATE VIEW `vw_laporan_menu_engineering` AS
WITH item_stats AS (
    SELECT
        pv.sku_code,
        CONCAT(p.name, ' - ', pv.variant_name) AS nama_sku,
        c.pos_name AS kategori,
        SUM(oi.quantity) AS qty_terjual,
        AVG(oi.unit_price_sold - oi.unit_cogs_recorded) AS margin_per_porsi,
        SUM((oi.unit_price_sold - oi.unit_cogs_recorded) * oi.quantity) AS total_kontribusi_profit
    FROM order_items oi
    JOIN product_variants pv ON oi.variant_id = pv.variant_id
    JOIN products p ON pv.product_id = p.product_id
    JOIN sub_categories sc ON p.sub_category_id = sc.sub_category_id
    JOIN categories c ON sc.category_id = c.category_id
    GROUP BY pv.variant_id, pv.sku_code, p.name, pv.variant_name, c.pos_name
),
averages AS (
    SELECT
        AVG(qty_terjual) AS avg_qty,
        AVG(margin_per_porsi) AS avg_margin
    FROM item_stats
)
SELECT
    s.sku_code,
    s.nama_sku,
    s.kategori,
    s.qty_terjual,
    ROUND(s.margin_per_porsi, 0) AS margin_per_porsi,
    ROUND(s.total_kontribusi_profit, 0) AS total_kontribusi_profit,
    CASE
        WHEN s.qty_terjual >= a.avg_qty AND s.margin_per_porsi >= a.avg_margin THEN 'STAR (Pertahankan & Tonjolkan)'
        WHEN s.qty_terjual >= a.avg_qty AND s.margin_per_porsi < a.avg_margin THEN 'PLOWHORSE (Naikkan Harga / Bundling)'
        WHEN s.qty_terjual < a.avg_qty AND s.margin_per_porsi >= a.avg_margin THEN 'PUZZLE (Promosikan / Upsell)'
        ELSE 'DOG (Evaluasi / Ganti Menu)'
    END AS klasifikasi_menu
FROM item_stats s
CROSS JOIN averages a;
-- View 3: Analisis Jam Sibuk (Peak Hours)
CREATE VIEW `vw_laporan_jam_sibuk` AS
SELECT
    HOUR(o.order_time) AS jam_operasional,
    COUNT(DISTINCT o.order_id) AS jumlah_struk,
    SUM(o.guest_count) AS total_tamu,
    SUM(o.subtotal) AS omzet_sebelum_pajak,
    ROUND(AVG(o.subtotal), 0) AS avg_order_value_aov,
    ROUND(SUM(o.subtotal) / NULLIF(SUM(o.guest_count), 0), 0) AS avg_spend_per_tamu
FROM orders o
GROUP BY HOUR(o.order_time);
-- View 4: Pemakaian Bahan Baku, Kemasan Take-Away, & Bahan Paid Modifier (Dengan UNION ALL)
CREATE VIEW `vw_laporan_pemakaian_stok` AS
SELECT
    i.ingredient_code AS kode_bahan,
    i.name AS nama_bahan_kemasan,
    i.unit AS satuan,
    COALESCE(SUM(combined_usage.qty_used), 0) AS total_terpakai,
    i.current_stock AS stok_gudang_saat_ini,
    ROUND(COALESCE(SUM(combined_usage.qty_used), 0) * i.unit_cost, 0) AS nilai_modal_terpakai
FROM ingredients i
LEFT JOIN (
    -- Bagian A: Pemakaian dari Menu Utama & Kemasan Take-Away
    SELECT
        r.ingredient_id,
        SUM(r.quantity_needed * oi.quantity) AS qty_used
    FROM orders o
    JOIN sales_channels sc ON o.channel_id = sc.channel_id
    JOIN order_items oi ON o.order_id = oi.order_id
    JOIN recipes r ON oi.variant_id = r.variant_id
    WHERE r.variant_id IS NOT NULL
      AND (r.apply_on_channel = 'ALL' OR r.apply_on_channel = sc.channel_code)
    GROUP BY r.ingredient_id
    UNION ALL
    -- Bagian B: Pemakaian dari Paid Modifier (Extra Topping / Extra Lauk)
    SELECT
        r.ingredient_id,
        SUM(r.quantity_needed * oi.quantity) AS qty_used
    FROM orders o
    JOIN sales_channels sc ON o.channel_id = sc.channel_id
    JOIN order_items oi ON o.order_id = oi.order_id
    JOIN order_item_modifiers oim ON oi.order_item_id = oim.order_item_id
    JOIN recipes r ON oim.modifier_id = r.modifier_id
    WHERE r.modifier_id IS NOT NULL
      AND (r.apply_on_channel = 'ALL' OR r.apply_on_channel = sc.channel_code)
    GROUP BY r.ingredient_id
) combined_usage ON i.ingredient_id = combined_usage.ingredient_id
GROUP BY i.ingredient_id, i.ingredient_code, i.name, i.unit, i.current_stock, i.unit_cost;
-- View 5: Perbandingan Performa Kanal Penjualan
CREATE VIEW `vw_laporan_performa_kanal` AS
SELECT
    sc.channel_name AS kanal_penjualan,
    COUNT(o.order_id) AS total_transaksi,
    COALESCE(SUM(o.subtotal), 0) AS total_subtotal,
    COALESCE(SUM(o.service_charge_amount), 0) AS total_service_charge,
    COALESCE(SUM(o.tax_amount), 0) AS total_pajak_pb1,
    COALESCE(SUM(o.grand_total), 0) AS total_penerimaan_kotor,
    ROUND(COALESCE(AVG(o.grand_total), 0), 0) AS rata_rata_nilai_struk
FROM sales_channels sc
LEFT JOIN orders o ON sc.channel_id = o.channel_id
GROUP BY sc.channel_id, sc.channel_name;
-- View 6: Analisis Popularitas Modifier
CREATE VIEW `vw_laporan_popularitas_modifier` AS
SELECT
    mg.name AS grup_modifier,
    m.name AS opsi_modifier,
    CASE WHEN m.extra_price > 0 THEN 'Berbayar (Paid)' ELSE 'Gratis (Free)' END AS tipe_modifier,
    COUNT(oim.order_item_mod_id) AS frekuensi_dipilih,
    COALESCE(SUM(oim.modifier_price_sold), 0) AS tambahan_omzet,
    COALESCE(SUM(oim.modifier_price_sold - oim.modifier_cogs_recorded), 0) AS tambahan_laba_kotor
FROM modifiers m
JOIN modifier_groups mg ON m.group_id = mg.group_id
LEFT JOIN order_item_modifiers oim ON m.modifier_id = oim.modifier_id
GROUP BY mg.name, m.modifier_id, m.name, m.extra_price;
-- =========================================================================
-- 5. CARA PEMANGGILAN 6 VIEW ANALISIS BISNIS
-- =========================================================================
SELECT * FROM vw_laporan_profit_kategori ORDER BY laba_kotor DESC;
SELECT * FROM vw_laporan_menu_engineering ORDER BY total_kontribusi_profit DESC;
SELECT * FROM vw_laporan_jam_sibuk ORDER BY jam_operasional ASC;
SELECT * FROM vw_laporan_pemakaian_stok ORDER BY nilai_modal_terpakai DESC;
SELECT * FROM vw_laporan_performa_kanal ORDER BY total_penerimaan_kotor DESC;
SELECT * FROM vw_laporan_popularitas_modifier ORDER BY frekuensi_dipilih DESC;
```