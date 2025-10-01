# NashvilleHousing – SQL Veri Temizleme (Data Cleaning) README

## Bu repo, `Nashville Housing Data` verisi üzerinde T-SQL kullanarak yapılan veri temizleme (data cleaning) adımlarını içerir.

## 🎯 Amaç

- Tarih formatlarını standartlaştırmak
- Eksik adres bilgilerini doldurmak
- Adres alanlarını bileşenlerine ayırmak (adres, şehir, eyalet)
- Kategorik alanları tutarlı hâle getirmek (`SoldAsVacant`)
- Olası kopya (duplicate) kayıtları tespit etmek / temizlemeye hazırlamak
- Kullanılmayan alanları kaldırarak şemayı sadeleştirmek

---

## 📁 Veri Temizleme Adımları

### 1) Tarih Formatını Standartlaştırma

`SaleDate` alanı `DATE` tipine dönüştürülmüş, ayrıca `SaleDateConverted` isminde yeni bir kolon eklenmiştir.

### 2) Eksik `PropertyAddress` Kayıtlarını Doldurma

Aynı `ParcelID`’ye sahip satırlardaki eksik adresler, diğer satırlardan ISNULL fonksiyonu ile tamamlanmıştır.

### 3) Adresleri Bileşenlerine Ayırma

- **PropertyAddress → `PropertySplitAddress`, `PropertySplitCity`**
- **OwnerAddress → `OwnerSplitAddress`, `OwnerSplitCity`, `OwnerSplitState`**

### 4) `SoldAsVacant` Alanını Düzenleme

- `Y` → `Yes`
- `N` → `No`

### 5) Kopya Kayıtları Tespit

`ROW_NUMBER()` ile tekrar eden kayıtlar tespit edilmiş, gerektiğinde silinebilir.

### 6) Kullanılmayan Kolonların Silinmesi

- `OwnerAddress`, `TaxDistrict`, `PropertyAddress`, `SaleDate` kaldırılmıştır.

---

- **Kaldırılan kolonlar:**
  - `OwnerAddress`, `TaxDistrict`, `PropertyAddress`, `SaleDate`

---

## ♻️ Çalıştırma Sırası

1. Tarih dönüşümü
2. Adres doldurma
3. Adres parçalama
4. `SoldAsVacant` standardizasyonu
5. Kopya kontrolü
6. Kolon temizliği

---
