# Kurcala Fizik Lab

Öğrencilerin kaydırıcılarla kurcalayabildiği etkileşimli fizik simülasyonları:

- **Eğik Atış** (`#egik-atis`): ilk hız, açı, yükseklik, hava direnci, gezegen
- **Basit Sarkaç** (`#sarkac`): ip uzunluğu, kütle, açı, sürtünme, enerji çubukları, θ(t) grafiği
- **Dalga Girişimi** (`#girisim`): λ, kaynaklar arası uzaklık, faz farkı, katar/düğüm kontrolü
- **Ohm Yasası ve Devreler** (`#ohm`): tek/seri/paralel bağlama, ampul görünümü, I–V grafiği

## Yayınlama

Tek dosyalık, tamamen statik bir site. Derleme, PHP, Node ya da veritabanı gerekmiyor. `index.html` dosyasını web sunucusunun kök dizinine (veya bir alt klasöre) koymak yeterli.

Nginx örneği (`alanadi.com/simulasyon/`):

```nginx
location /simulasyon/ {
    alias /var/www/simulasyon/;
    index index.html;
}
```

Belirli bir sekmeyi doğrudan açmak için adresin sonuna `#sarkac`, `#girisim` veya `#ohm` ekleyin.
