# Kurcala Fizik Lab

Öğrencilerin kaydırıcılarla kurcalayabildiği etkileşimli simülasyonlar. Her simülasyonun altında "Kurcala ve keşfet" görevleri ve cevabı anında kontrol edilen bir **Kendini sına** soru bölümü bulunur.

## Simülasyonlar

| Ders | Sekme | Adres | Konu |
|---|---|---|---|
| AP Physics 1 · Ünite 1 | Eğik Atış | `#egik-atis` | İki boyutlu hareket, hava direnci |
| AP Physics 1 · Ünite 3 | Enerji Çubukları | `#enerji` | Önce çiz, sonra doğrula: K, U<sub>g</sub>, U<sub>s</sub>, ΔE<sub>iç</sub> çubuk grafikleri (AP "Translation Between Representations") |
| AP Physics 1 · Ünite 4 | Çarpışma Rayı | `#carpisma` | Momentumun korunumu, esnek ve esnek olmayan çarpışma, itme |
| AP Physics 1 · Ünite 7 | Basit Sarkaç | `#sarkac` | Periyot, enerji dönüşümü |
| AP Physics 1 · Ünite 7 | Yay-Kütle Sistemi | `#yay` | Basit harmonik hareket, x–v–a grafikleri |
| AP Physics 1 · Ünite 8 | Arşimet ve Basınç | `#kaldirma` | Kaldırma kuvveti, derinlik-basınç ilişkisi |
| AP Precalculus · Ünite 1 | Rasyonel Fonksiyon | `#rasyonel` | Sıfırlar, asimptotlar, delikler |
| AP Precalculus · Ünite 3 | Birim Çember ve Dönme Dolap | `#cember` | sin, cos, tan; sinüzoidal modelleme |
| AP Physics 2 | Dalga Girişimi | `#girisim` | Katar ve düğüm çizgileri |
| AP Physics 2 | Ohm Yasası | `#ohm` | Seri ve paralel devreler, I–V grafiği |

Dalga girişimi ve elektrik devreleri 2024'ten beri AP Physics 1 programında yer almıyor; AP Physics 2 konusudur.

## Soru bölümü

- Çoktan seçmeli sorular ve cevabı sayı olarak yazılan sorular var. Sayısal soruların bir kısmında sayılar her açılışta değişir.
- Yanlış cevapta öğrenciye tekrar deneme hakkı verilir. İpucu düğmesi ve açıklama vardır.
- Öğrencinin çözdüğü sorular yalnızca kendi tarayıcısında saklanır (localStorage). Sunucuya hiçbir veri gönderilmez.

## Yayınlama

Tek dosyalık, tamamen statik bir site. Derleme, PHP, Node ya da veritabanı gerekmiyor. `index.html` dosyasını web sunucusunun kök dizinine (veya bir alt klasöre) koymak yeterli.

Nginx örneği (`alanadi.com/simulasyon/`):

```nginx
location /simulasyon/ {
    alias /var/www/simulasyon/;
    index index.html;
}
```

Belirli bir sekmeyi doğrudan açmak için adresin sonuna tablodaki adresi ekleyin, örneğin `alanadi.com/simulasyon/#carpisma`.
