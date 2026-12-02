# Game Design Document (GDD): Chrono-Snake

> **Tür:** 2D Grid Tabanlı Arcade / Strateji  
> **Platform:** PC (Klavye & Fare)  
> **Motor:** Unity 6 LTS (URP, C#)  
> **Geliştirme Kapsamı:** Tek Kişilik — 4 Haftalık Dikey Kesit (Vertical Slice)

---

## 1. High Concept

**Chrono-Snake**, klasik 2D yılan oyununu zamanı geri sarma, gövdeyi ters çevirme/bölme, anlık en kısa yol rotası ve kendi haritanı çizme mekanikleriyle birleştiren **2D ızgara (grid) tabanlı arcade-strateji oyunudur**. Oyuncu, daralan alanda reflekslerini ve stratejisini kullanarak en yüksek skora ulaşmaya çalışırken arka planda tüm oyun sistemleri sıfırdan yazılmış saf C# veri yapılarıyla çalışır.

---

## 2. Core Loops (Temel Oyun Döngüsü)

### Anlık Döngü (Micro Loop)
1. **Gözlemle:** Sıradaki yem kuyruğunu, süresi dolmak üzere olan özel yemleri ve haritadaki engelleri (duvar/çamur) takip et.
2. **Yönlen & Rota Çiz:** Yılanı ızgara üzerinde hareket ettir; gerekirse en kısa yol ipucunu açarak duvar ve çamurlardan kaç.
3. **Topla & Tepki Ver:** Yem yiyerek uzama, "Ters Yem" ile yön değiştirme veya kritik bir hata anında zamanı 5 saniye geri sarma (`Rewind`) hamlesini kullan.
4. **Skor Kazan:** Süreli altın yemleri kaçırmadan toplayıp puan çarpanını yükselt.

### Genel Döngü (Macro Loop)
1. *(İsteğe bağlı)* Bölüm Editöründe haritaya kendi duvar/engel düzenini çiz (`Ctrl+Z` / `Ctrl+Y` ile düzenle).
2. Oyuna başla ve hayatta kalarak hedef skora / maksimum uzunluğa ulaş.
3. Oyun sonunda puan, süre ve uzunluğa göre sıralanan **Skor Tablosunda** performansını incele ve yeni bir deneme başlat.

---

## 3. MVP (Kontroller ve Temel Mekanikler)

### Kontroller
| Tuş / Girdi | İşlev |
| :--- | :--- |
| `W / A / S / D` veya Yön Tuşları | Yılanı 4 yönde hareket ettirme |
| `R` *(Basılı Tutma)* | Zamanı son 5 saniyeye kadar kare kare geri sarma (`Rewind`) |
| `H` veya `Space` | Yeme giden en kısa yolu (çamur maliyetli) ekranda gösterme / Oto-pilot |
| `Sol / Sağ Fare Tıkı` *(Editör)* | Haritaya duvar ekleme / silme |
| `Ctrl + Z` / `Ctrl + Y` *(Editör)* | Harita düzenlemelerini geri alma (Undo) ve ileri alma (Redo) |
| `ESC` | Oyunu duraklatma ve menülerde bir önceki ekrana dönme |

### Temel Mekanikler ve Veri Yapısı Eşleştirmesi
Oyunda C# yerleşik koleksiyonları (`Stack`, `Queue`, `LinkedList`, `PriorityQueue`, `List.Sort`, `OrderBy`) kullanılmayacak; tüm yapılar `Game.Collections` katmanında saf C# ile sıfırdan yazılacaktır.

| Mekanik | Veri Yapısı / Algoritma | Oyun İçi Davranış |
| :--- | :--- | :--- |
| **Dinamik Yılan Gövdesi** | `DoublyLinkedList<T>` | Hareket ($O(1)$), uzama, "Ters Yem" ile yön çevirme (`Reverse`), ortadan tuzağa çarpınca gövdenin ikiye bölünmesi (`SplitAfter`). |
| **Sıradaki Yem & Bildirimler** | `RingQueue<T>` (Circular Buffer) | Haritada sırayla belirecek yemlerin önizleme kuyruğu ve ekranda sırayla akan oyun içi bildirimler. |
| **Editör, Menü & Havuz** | `ArrayStack<T>` + `Command` | Bölüm editöründe `Ctrl+Z` / `Ctrl+Y`, menülerde Geri tuşu (`UIScreenStack`) ve Zero-GC için `ObjectPool`. |
| **Zamanı Geri Sarma** | `RingBuffer<T>` (Deque) | `FixedUpdate` içinde struct tabanlı anlık durum kaydı alır; `R` tuşuna basılınca son 5 saniyeyi geri sarar. |
| **Süreli Özel Yemler** | `MinHeap<TItem, TPriority>` | Altın Yem / Hız Yemi gibi süreli yemlerde kalan süresi en az olanı $O(\log n)$ ile takip eder. |
| **En Kısa Yol / Oto-Pilot** | `BFS` + `Dijkstra` | Duvarlardan ve yavaşlatan çamur karelerinden kaçarak yeme giden en düşük maliyetli rotayı çizer. |
| **Skor Tablosu** | Insertion / Merge / Quick Sort | Tur sonu skorlarını puana, süreye ve uzunluğa göre sıralar; anlık yem geçmişini Insertion Sort ile düzenler. |

---

## 4. Win / Lose Conditions (Kazanma ve Kaybetme Koşulları)

* **Kazanma Koşulu (Win):**
  * **Hedef Modu:** Belirlenen hedef skora (örn. 500 puan) veya hedef yılan uzunluğuna ulaşmak.
  * **Klasik / Sonsuz Mod:** Haritadaki tüm boş kareleri doldurarak oyunu kusursuz bitirmek ya da Skor Tablosundaki en yüksek rekoru kırmak.
* **Kaybetme Koşulu (Lose):**
  * Yılanın başının harita sınırlarına, yerleştirilen duvarlara, kopan gövde engellerine veya kendi gövdesine çarpması ve oyuncunun **Zamanı Geri Sarma (`R`)** hakkının/enerjisinin tükenmiş olması.

---

## 5. Visual and Auditory Style (Görsel ve İşitsel Stil)

### Görsel Stil
* Minimalist, yüksek kontrastlı **2D Retro-Modern (Neon Grid)** tasarım.
* Koyu antrasit/lacivert ızgara arka planı üzerinde her mekanik net renk kodlarıyla ayrılır:
  * **Yılan:** Başı parlak yeşil, gövdesi kademeli tonlarda.
  * **Yemler:** Normal yem kırmızı, süreli Altın Yem parlayan sarı, Ters Yem mor.
  * **Harita & Rota:** Çamur kareleri koyu kahverengi, duvarlar gri, Dijkstra en kısa yol çizgisi yarı saydam camgöbeği noktalı hat.
  * **Geri Sarma Efekti:** `R` tuşuna basılırken hafif VHS filtresi ve köşede `<< REWIND` göstergesi.

### İşitsel Stil
* Temiz, yormayan **8-bit / Synth** tabanlı ses efektleri (SFX):
  * Yem yeme (kısa tiz bip), Altın Yem süre uyarısı (hafif tik-tak), Ters Yem (ters frekans geçişi), zamanı geri sarma (kaset geri sarma sesi), editörde duvar koyma/geri alma (tık sesi) ve çarpma (düşük bas efekti).
* Arka planda düşük sesli, odaklanmayı bozmayan minimalist bir chiptune/synth döngüsü.

---

## 6. Out of Box (Kapsam Dışı Olanlar)

1 aylık tek kişilik geliştirme sürecinde odağı veri yapıları ve kod mimarisinde tutmak için aşağıdaki özellikler kapsam dışında bırakılmıştır:

* 3D grafikler, izometrik/serbest kamera açıları ve Unity fizik motoruna (`Rigidbody` / 3D çarpışma) dayalı mekanikler.
* Çok oyunculu (Multiplayer / Co-op / PvP) oyun modları ve çevrimiçi global liderlik tablosu.
* Hikaye modu, karakter diyalogları ve ara sahneler (cutscene).
* Mobil (Android/iOS) dokunmatik kontroller ve Gamepad desteği.
* Karmaşık iskelet animasyonları, ağır shader efektleri ve oyun içi mağaza/ekonomi sistemleri.