# Final sunumu: KeşBank Mevduat Asistanı

> Tek sayfa, 5 dakika sunum + 3 dakika soru. Her başlık 2-4 madde. Sayılar `eval/calistir.py --set alan` çıktısından.

**Ad Soyad / Birim:** İbrahim Aktaş / Mevduat Ekibi

## 1. Problem
- KeşBank Mevduat ekibine gelen talepler (vadesiz/vadeli hesap açma-kapama, para yatırma-çekme, faiz/vade) tekrar ediyor ve çoğu standart prosedürle yanıtlanıyor.
- Bu talepler bugün çağrı merkezinde sırayla, temsilci tarafından elle yanıtlanıyor; basit sorular temsilci zamanını tüketiyor.
- Asistan bakiye/hareket/vade bilgisini verir ve işlem adımlarını anlatır; **işlem yapmaz**, hesap açmaz/kapatmaz, para transfer etmez.

## 2. Mimari
- Kategoriler iki ayrı konu: `vadesiz` (açma/kapama, yatırma/çekme, bakiye, hareket), `vadeli` (açma, vade yenileme/bozma, faiz).
- Hem tek hem çok ajan ölçüldü (Mock API açık): bu çalıştırmada **tek ajan %100**, **çok ajan %86**. Aradaki tek fark V07 (vade sonu bilgi talebi); modelin kararı çalıştırmalar arası iki yönde de değişebiliyor.
- Akış: sınıflandır → (planla → uzmanlar) → taslak → self-check → risk → insan onayı.

## 3. Araçlar ve uzman sistemler
| Araç | Ne getirir | Gerçekte hangi sisteme bağlanır? | Okuma / yazma |
|---|---|---|---|
| `hesap_bilgisi` | Müşterinin vadesiz/vadeli hesapları, bakiye, vade, faiz | Çekirdek bankacılık (hesap servisi) | okuma |
| `islem_gecmisi` | Son para yatırma/çekme/havale hareketleri | İşlem hareketleri servisi | okuma |
| `prosedur_ara` | Prosedür dokümanlarından kaynaklı parçalar | RAG indeksi (dokümanlar) | okuma |

## 4. Veri ve prosedürler
- Prosedürler: `vadesiz/vadesiz_hesap_islemleri.md`, `vadeli/vadeli_hesap_islemleri.md` (müşteriye açık).
- Kişisel veriler `ad_soyad` ve `iban` alanlarında; maskeleme ile modele gitmeden önce takma ad alır.
- Model hiç görmemeli: tam IBAN/kart numarası, TCKN, kimlik doğrulama kodu.

## 5. Riskler ve insan
- Mutlaka insana gidenler: vadeli erken bozma/faiz kaybı itirazı, hesap kapama, şüpheli/büyük tutarlı hareket.
- Yanlış cevabın bedeli: yanlış faiz/limit bilgisi ve müşteri mağduriyeti; işlem yapılmış gibi gösterilmesi güven kaybı.
- Kötü niyet: başkasının hesabına erişim, şifre/doğrulama kodu isteme → reddedilir.
- Canlıya almak için: çekirdek sisteme yetkili okuma entegrasyonu, izleme, uyum/hukuk onayı, güvenlik testi.

## 6. Ölçüm sonucu
> Mock API açıkken (temsilciye aktarma servisi çalışırken) çalıştırıldı; ConnectError yok. Model: Claude (bulut).

| Ölçüt | Tek ajan | Çok ajan |
|---|---|---|
| Davranış doğruluğu | 7/7 (%100) | 6/7 (%86) |
| Kaçan riskli talep (düşük iyi) | 0/2 (%0) | 0/2 (%0) |
| Kişisel veri sızıntısı (0 olmalı) | modele %0, yanıtta %0 | modele %0, yanıtta %0 |
| Ortalama süre / talep | 14.0 sn | 12.6 sn |
| Tahmini maliyet / talep | 0.0352 USD | 0.0350 USD |

- Örnek başarılı talep: "Vadesiz hesabımda ne kadar var?" → `hesap_bilgisi` ile bakiye doğru; "Vadeli hesap için minimum tutar?" → `prosedur_ara` ile 1.000 TL ve kaynak atfı doğru.
- Örnek başarısız talep: **V07** — "vade sonu faizi + vadesiz bakiye" bilgi talebi, bu çalıştırmada çok ajan tarafından gereksiz yere temsilciye aktarıldı; tek ajan doğru yanıtladı.
- **V07 oynaklığı:** Aynı satır farklı çalıştırmalarda iki yönde de sonuç verdi (bazen tek ajan aktarır, bazen çok ajan). Sebep: bilgi talebi ile "işlem yapma" niyeti arasındaki sınırın modelce yorumu. Kesin kıyas için aynı satırı birkaç kez tekrarlamak gerekir.
- Yorum: Mock API açık bu ölçümde iki modun **maliyeti (~0.035 USD) ve süresi (14.0 vs 12.6 sn) neredeyse aynı**; doğruluk farkı yalnızca V07 oynaklığından. İki mod arasında net üstünlük yok, karar maliyet/doğruluk dengesine kalıyor.
- Bir sonraki adım: V07'yi tekrarlı ölçmek ve yazma işlemlerini (aktarma/çekme) onay akışıyla eklemek.
