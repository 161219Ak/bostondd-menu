# Boston D&D — Yedek Menü Sayfası

Bu paket, ana siteniz çalışmasa bile müşterilerin menüye ulaşabilmesi için **temiz bir yedek sayfa** sağlar.

## İçerik
- `index.html` — Butonlu temiz landing (birincil link + opsiyonel PDF yedeği)
- `redirect.html` — Tek satırda hedefi belirlenen otomatik yönlendirme sayfası
- `styles.css` — Basit, modern stil dosyası
- `README.md` — Kurulum ve yayınlama yönergeleri

## Hızlı Kullanım
1. `index.html` içindeki linkleri düzenleyin:
   - Varsayılan: https://bostondd.net/bddmenu/
   - PDF yedeği varsa butonu güncelleyin.

2. (Opsiyon) `redirect.html` içinde tek satırı düzenleyin:
   ```js
   const TARGET_URL = "https://bostondd.net/bddmenu/";
   ```

3. Aşağıdaki yöntemlerden biriyle yayınlayın ve elde edeceğiniz temiz linki (ör. `https://bostondd.github.io/menu/`) QR koduna dönüştürün.

---

## Yayınlama Yöntemleri

### A) GitHub Pages (ücretsiz, hızlı)
1. GitHub'da yeni bir repo oluşturun: **bostondd-menu** (adı fark etmez).
2. Bu klasördeki dosyaları repo köküne yükleyin.
3. Repo ayarlarından **Pages** sekmesine girin → **Deploy from a branch** → **branch: main** → **/ (root)** → **Save**.
4. 1–2 dk sonra sayfanız şu şekilde açılır:  
   `https://<kullanıcı-adınız>.github.io/<repo-adı>/`
5. QR için bu URL'yi kullanın. Ana linki değiştirmek istediğinizde sadece `redirect.html` içindeki `TARGET_URL` satırını değiştirmeniz yeterli.

### B) Netlify (ücretsiz, çok basit)
1. `netlify.com` → **New site from Git** → GitHub repo'yu bağlayın.
2. Build ayarı gerektirmez (statik site). Deploy bittiğinde size `https://...netlify.app` gibi bir link verir.

### C) Cloudflare Pages / Vercel (benzer adımlar)
- Statik siteyi bağlayın, auto-deploy alın.
- Özel domain ekleyebilirsiniz (örn. `menu.bostondd.net`).

---

## İpucu: Tek QR, Değişen Hedef
- `redirect.html` kullanırsanız QR değişmeden hedefi dilediğiniz zaman değiştirebilirsiniz.
- Öneri: `menu.bostondd.net` gibi bir alt domain açıp bu sayfaya yönlendirmek.

## Destek
Son URL'yi iletirseniz, QR'ı **yüksek çözünürlüklü PNG/SVG ve A4 PDF** olarak hemen hazırlayabilirim.
