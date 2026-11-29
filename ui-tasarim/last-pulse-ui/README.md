# Last Pulse — Arayüz paketi

Menü, yükleme, oyun içi HUD, duraklatma, "Nabız Durdu" (ölüm) ekranları ve menüye geçişteki ısırık efekti.
**Arka plan ve oyun sahnesi yoktur**; her şey oyunun 3D sahnesinin üstüne biner.

Hazırlayan: DEPT 03 (yaya hareket) ekibi — menü/giriş ekranı görevi.

## İçerik

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Tanıtım sayfası. Üstteki sekmelerle her ekranı ayrı ayrı gösterir. Oyuna taşınacak kısım `<div class="lp-root">` bloğudur (sayfada `ARAYÜZ KÖKÜ` yorumlarıyla işaretli). |
| `lp-ui.css` | Bütün stiller. Sınıfların hepsi `lp-` ile başlar, oyunun `styles.css`'iyle çakışmaz. |
| `lp-ui.js` | Davranışlar: menü panelleri, yükleme barı, bekleme halkaları, nabız paneli, ısırık geçişi. `window.LastPulseUI` olarak açılır. |
| `fonts/FoulFiend.ttf` | "LAST PULSE" başlık fontu (ücretsiz, ticari kullanım serbest — `fonts/FoulFiend-lisans.txt`). |
| `last-pulse-ui-tek-dosya.html` | Aynı tanıtım sayfası, CSS + JS + font içine gömülü tek dosya. Çift tıklayınca açılır. |

Buton yazıları **Lilita One**, metinler **Rubik** (Google Fonts, OFL lisans). Başlık fontunda Türkçe harf olmadığı için yalnızca "LAST PULSE", "DURAKLATILDI", "NABIZ DURDU" gibi düz harfli başlıklarda kullanılır.

## Ekranlar

1. **Ana menü** (`#start-overlay`): LAST PULSE başlığı + nabız çizgisi, 6 kaya buton (Oyna, Oynanış, Kontroller, Ayarlar, Garaj, Atölye/Lab), sağda telsiz/bilgi kartı. Butonun üstüne gelince sağdaki kart değişir.
2. **Yükleme** (`#lp-loading`): araba çizgide ilerler, arkasından zombiler koşar, bar zombi kafalarıyla dolar, ipucu değişir. Buton yok.
3. **Oyun içi HUD** (`#hud`): kare taş butonlar (eşyalar, taunt, şişe, ateş, sonik, in/bin), sol altta nabız paneli, sağ altta harita/araç paneli, üstte pusula.
4. **Duraklatma** (`#pause-overlay`): ses ayarları, araçtaki ekip, Devam Et / Garaj & Modifiye / Yeniden Başlat (önce "emin misin?") / Giriş Sinematiği / Ana Menü.
5. **Nabız Durdu** (`#end-overlay`): iki zombi elinin tuttuğu taş tablet; Kurtarılan, İtibar, Unvan, Süre, Karar Kaydı; Yeniden Oyna / Garaj / Ana Menü.
6. **Isırık geçişi** (`#lp-bite`): çene kapanır, çiğner, ağız açılınca menü görünür. İntronun sonunda menüye geçerken kullanılır.

## Oyuna ekleme (öneri)

1. `lp-ui.css`, `lp-ui.js` ve `fonts/` klasörünü projeye kopyalayın (ör. `public/ui/`).
2. `index.html` içine:
   ```html
   <link rel="stylesheet" href="/ui/lp-ui.css">
   <script src="/ui/lp-ui.js" defer></script>
   ```
3. Tanıtım sayfasındaki `<div class="lp-root" id="lp-root">…</div>` bloğunu `index.html`'e yapıştırın ve eski `#start-overlay`, `#hud`, `#pause-overlay`, `#end-overlay` bloklarını kaldırın.
4. Kökü oyun moduna alın ve başlangıçta gizli olacak ekranlara `hidden` ekleyin:
   ```html
   <div class="lp-root" id="lp-root" data-mode="game">
     <section class="lp-screen" id="start-overlay">…</section>
     <section class="lp-screen hidden" id="lp-loading">…</section>
     <section class="lp-screen hidden" id="hud">…</section>
     …
   ```
   Böylece `main.js`'teki `classList.add('hidden')` / `remove('hidden')` mantığı aynen çalışır.
5. Butonlar **oyunun mevcut id'lerini** kullanır; `main.js`'teki `addEventListener` bağlantıları değişmeden çalışır.

### Buton id eşleşmesi

| Ekran | id | Durum |
|---|---|---|
| Menü | `btn-start` | mevcut (oyunu başlatır) |
| Menü | `btn-start-garage` | mevcut |
| Menü | `lp-btn-howto`, `lp-btn-controls`, `lp-btn-settings` | yeni — sadece sağdaki kartı değiştirir, `lp-ui.js` halleder |
| Menü | `lp-btn-lab` | `./lab.html` bağlantısı |
| HUD | `btn-pause`, `btn-cam`, `btn-garage` | mevcut |
| HUD | `btn-item-battery`, `btn-item-scrap`, `btn-item-medkit` + `cnt-battery`, `cnt-scrap`, `cnt-medkit` | mevcut |
| HUD | `btn-pulse` (+`pulse-cd`), `btn-toggle-car` (+`car-toggle-label`) | mevcut |
| HUD | `btn-taunt` (+`taunt-cd`), `btn-bottle` (+`cnt-bottle`), `btn-firering` (+`firering-cd`) | mevcut |
| Duraklatma | `btn-resume`, `btn-pause-garage`, `btn-pause-restart`, `btn-pause-replay-intro` | mevcut |
| Duraklatma | `pause-vol-master`, `pause-vol-bgm`, `btn-eng-sample`, `btn-eng-synth`, `pause-zone`, `pause-crew-list` | mevcut |
| Duraklatma | `lp-btn-main-menu` | **yeni** — ana menüye dönüş için bağlanmalı |
| Ölüm | `btn-restart`, `btn-end-garage`, `end-title`, `end-subtitle`, `es-rescued`, `es-rep`, `es-rank`, `es-time`, `end-log-list` | mevcut |
| Ölüm | `lp-btn-end-menu` | **yeni** — ana menüye dönüş için bağlanmalı |

Not: `btn-pause-restart` önce "Emin misin?" kutusunu açar. "EVET, BAŞLAT"a basılınca butonun kendi `click` olayı tetiklenir; yani `main.js`'teki yeniden başlatma kodu ancak onaydan sonra çalışır.

## JavaScript API — `window.LastPulseUI`

```js
LastPulseUI.setLoading(65);                         // yükleme barı 0–100
LastPulseUI.setCooldown('btn-taunt', 3.2, 6);       // kalan, toplam saniye; 0 olunca buton bir kez parlar
LastPulseUI.setCount('cnt-bottle', 4);              // 0 olunca buton gri ("tükendi")
LastPulseUI.setFootMode(true);                      // yaya: taunt/şişe/ateş — araç: sonik
LastPulseUI.showCarHint(true);                      // "PICKUP YAKINDA · E · BİN"
LastPulseUI.setPulse({ bpm: 148, hp: 23, stamina: 60, danger: true });
LastPulseUI.setVehicle({ hp: 62, energy: 45, dist: 1144, eta: 58 });
LastPulseUI.setZone('Çamlı Vadi');
LastPulseUI.setEnd({ subtitle: '…', rescued: '2 / 4', rep: 140, rank: 'İyi Kalpli', time: '06:31', log: ['…'] });
LastPulseUI.playBite(() => { /* ağız kapalıyken: menüyü aç */ }).then(() => { /* ağız açıldı */ });
LastPulseUI.setMenuPanel('set');                    // play | how | ctrl | set | gar | lab
```

Mini harita alanı (`#lp-minimap`) boş bir çerçevedir; oyunun mevcut mini haritası (canvas) bunun içine konabilir.

## Akış önerisi

Açılış → oyunun kendi giriş sineması (zombi kameraya koşar) → `playBite()` → ana menü → Oyna → yükleme ekranı (`setLoading`) → HUD → Duraklat / Nabız Durdu.
