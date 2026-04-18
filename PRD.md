# Ürün Gereksinimleri Dokümanı (PRD)
## Proje: sayac-78193 — Sayac Uygulaması

---

## 1. Genel Bakış

**sayac-78193**, kullanıcıların basit bir sayı sayacı üzerinden değer artırma, azaltma ve sıfırlama işlemleri yapabilecekleri modern bir web uygulamasıdır. Uygulama React 18, Vite, Tailwind CSS ve TypeScript ile geliştirilmiş olup tarayıcıda localStorage üzerinden veri kalıcılığı sağlar. Son beş adımda yapılan sayı değişiklikleri tarihçe listesinde tutulur. Türkçe kullanıcı arayüzüne sahip olan uygulama, açık ve koyu tema seçenekleri sunar ve WCAG 2.1 AA erişilebilirlik standartlarına tam uyumlu şekilde tasarlanmıştır. Mobil cihazlarda 320px'den desktop 1920px'e kadar tüm ekran boyutlarında sorunsuz çalışır.

Hedef kitle: Günlük kullanımda sayım, ölçüm veya basit sayı takibi yapmak isteyen genel kullanıcılar. Her yaştan kullanıcıya hitap eder; özellikle erişilebilirlik gereksinimleri nedeniyle görme engelli kullanıcılar ve klavye kullanıcıları için optimize edilmiştir.

---

## 2. Hedefler

1. **Kullanım Kolaylığı**: Kullanıcılar birinci ziyarette bile nasıl çalıştığını anlayabilmeli. Butonlar açık, etiketler Türkçe ve anlaşılır olmalı.
2. **Veri Kalıcılığı**: Sayılan değer ve geçmiş tarayıcı kapatılsa bile localStorage sayesinde korunmalı. Uygulama açıldığında son değer otomatik yüklenmeli.
3. **Geçmiş Takibi**: Son beş adımda yapılan tüm değişiklikler (artır, azalt, sıfırla) zaman damgasıyla birlikte liste halinde görüntülenebilmeli.
4. **Tema Desteği**: Kullanıcı açık (light) ve koyu (dark) tema arasında geçiş yapabilmeli. Tercih tarayıcıda saklanmalı.
5. **Erişilebilirlik (WCAG 2.1 AA)**: Klavye navigasyonu tam destekli, ARIA etiketleri ile ekran okuyucu uyumlu, kontrast oranları standartlara uygun.
6. **Mobil Uyum**: Dokunmatik cihazlarda parmakla rahat kullanılabilir, butonlar minimum 44x44px touch hedefi büyüklüğünde.

---

## 3. Tech Stack Detayı

### Framework
- **React 18.3.x**: Fonksiyonel bileşenler + Hooks yapısı. Class component kullanılmaz.
- **TypeScript 5.x**: Tip güvenliği. Tüm bileşenler ve yardımcı fonksiyonlar için tip tanımları zorunlu.

### Build
- **Vite 5.x**: Hızlı geliştirme sunucusu ve optimize üretim build'i. ESM bazlı.

### Styling
- **Tailwind CSS 3.x**: Utility-first yaklaşım. custom.css ile tema değişkenleri ve ek stiller. karanlık tema için class-based `dark:` modifier.

### State Management
- **React useState + useReducer**: Basit counter state'i useState ile yönetilir. History listesi useReducer ile immutable güncellenir.

### Storage
- **localStorage API**: Counter değeri (`sayac_deger`) ve tema tercihi (`sayac_tema`) tarayıcı localStorage'inde saklanır. JSON serialization ile.
- **History**: Son beş adım `sayac_gecmis` anahtarında JSON array olarak saklanır. Beş adım aşılınca en eski silinir.

### Routing
- **React Router DOM 6.x**: Tek sayfa uygulaması olduğundan sadece kök route (`/`) tanımlı. Gelecekte genişletme için altyapı kurulur.

---

## 4. Fonksiyonel Gereksinimler

### 4.1 Sayı Sayacı
- **Başlangıç değeri**: Uygulama ilk açıldığında counter 0'dan başlar.
- **Mevcut değer yükleme**: localStorage'da `sayac_deger` varsa oradaki değer yüklenir; yoksa 0 kullanılır.
- **Arttırma**: "+1" butonu her basıldığında counter 1 artar. Üst limit yoktur (JavaScript Number.MAX_SAFE_INTEGER'a kadar).
- **Azaltma**: "-1" butonu her basıldığında counter 1 azalır. Alt limit -2147483648 (JavaScript safe integer).
- **Sıfırlama**: "Sıfırla" butonu counter'ı 0'a getirir ve bu işlem history'ye "sıfırla" olarak kaydedilir.
- **Hata durumu davranışı**: localStorage okuma/yazma hatasında konsola error log atılır, uygulama 0 değeriyle çalışmaya devam eder (fault tolerance).
- **Başarı durumu davranışı**: Her işlemden sonra history güncellenir, localStorage yazılır, UI anında güncellenir.

### 4.2 Geçmiş Listesi (History)
- **Gorüntüleme**: Ana ekranda son beş adım liste halinde gösterilir. En yeni en üstte.
- **Her giriş formatı**: "Artır: 5 → 6", "Azalt: 10 → 9", "Sıfırla: 7 → 0" gibi Türkçe okunabilir metin.
- **Zaman damgası**: Her giriş yanında "14:26:03" formatında saat bilgisi.
- **Limit**: En fazla beş giriş. Beşinci eklendiğinde en eski (en altdaki) silinir.
- **Bos durum**: Henuz hiç işlem yapılmadıysa "Henüz işlem yapılmadı" mesajı gösterilir.

### 4.3 Tema Degistirici (Acik/Koyu)
- **Tema anahtari**: localStorage'da `sayac_tema` ("light" veya "dark").
- **Toggle butonu**: Header'da tema ikonu (Gunes/Ay) bulunur. Tiklandiginda tema degisir.
- **Kalıcılık**: Seçilen tema localStorage'da saklanır. Sayfa yenilense bile korunur.
- **Varsayılan**: Tarayıcı dark mode tercihi varsa ilk açılışta koyu tema, yoksa açık tema.
- **Kapsam**: `<html class="dark">` veya `<html>` tag'i üzerinden Tailwind dark mode uygulanır.

### 4.4 Erişilebilirlik (WCAG 2.1 AA)
- **Klavye navigasyonu**: Tüm butonlar Tab ile erişilebilir. Enter ve Space ile tetiklenebilir.
- **ARIA etiketleri**: Sayac değeri `aria-live="polite"` ile duyurulur. Butonlar `aria-label` ile net ifade edilir.
- **Kontrast oranı**: Metin #1a1a1a (koyu) açık temada 4.5:1 üzerinde, açık metin #f5f5f5 koyu temada 4.5:1 üzerinde.
- **Focus state**: Tüm etkileşimli elemanlarda 2px offset outline focus ring tanımlı (görünür odak göstergesi).
- **Touch hedefleri**: Butonlar minimum 44x44px alan kaplar.
- **Ekran okuyucu**: Sayac değeri değiştiğinde otomatik duyuru yapılır.

### 4.5 Mobil Uyum
- **Viewport**: Meta viewport "width=device-width, initial-scale=1" ile mobil uyumlu başlangıç.
- **Responsive breakpoint**: Mobilde tek kolon, 768px+ tablet/masaustunde yan yana butonlar.
- **Font ölçekleme**: Kok font 16px, mobilde 14px minimum.
- **Buton boyutları**: Mobilde buton yüksekliği minimum 48px.

---

## 5. Veri Modeli

### CounterState
```typescript
interface CounterState {
  value: number;           // Mevcut sayac degeri
  history: HistoryEntry[]; // Son bes adimlik gecmis
}
```

### HistoryEntry
```typescript
interface HistoryEntry {
  action: 'artir' | 'azalt' | 'sifirla';
  previousValue: number;
  newValue: number;
  timestamp: string;       // "HH:mm:ss" formatinda saat
}
```

### TemaTercihi
```typescript
type TemaTercihi = 'light' | 'dark';
```

### localStorage Anahtarları
| Anahtar | Tip | Aciklama |
|---------|-----|----------|
| `sayac_deger` | number | Son sayac degeri |
| `sayac_gecmis` | HistoryEntry[] (JSON) | Son bes adim gecmisi |
| `sayac_tema` | TemaTercihi | Secili tema |
| `sayac_ilk_ziyaret` | boolean | Uygulamayi ilk kez mi acti |

---

## 6. UI/UX Gereksinimler

### 6.1 Design System

#### Aesthetic: Playful + Minimal
Rahat ve samimi ama minimal fazlalık olmadan. Yumuşak köşeler, bol padding, temiz tipografi.

#### Renk Paleti

**Açık Tema:**
| Rol | Hex | Kullanim |
|-----|-----|---------|
| Primary | #6366f1 | Butonlar, aktif durumlar |
| Primary Hover | #4f46e5 | Buton hover |
| Secondary | #64748b | İkincil metin, ikonlar |
| Background | #f8fafc | Sayfa arka planı |
| Surface | #ffffff | Kart, container arka plan |
| Text | #1e293b | Ana metin |
| Border | #e2e8f0 | Cizgiler, ayiraclar |
| Success | #22c55e | Basari mesajlari |
| Error | #ef4444 | Hata mesajlari |
| Warning | #f59e0b | Uyari mesajlari |

**Koyu Tema:**
| Rol | Hex | Kullanim |
|-----|-----|---------|
| Primary | #818cf8 | Butonlar, aktif durumlar |
| Primary Hover | #a5b4fc | Buton hover |
| Secondary | #94a3b8 | İkincil metin, ikonlar |
| Background | #0f172a | Sayfa arka planı |
| Surface | #1e293b | Kart, container arka plan |
| Text | #f1f5f9 | Ana metin |
| Border | #334155 | Cizgiler, ayiraclar |
| Success | #4ade80 | Basari mesajlari |
| Error | #f87171 | Hata mesajlari |
| Warning | #fbbf24 | Uyari mesajlari |

#### Tipografi
- **Baslik font**: "Inter", sans-serif (Google Fonts) — bold/agır weight
- **Govde font**: "Inter", sans-serif — regular/normal weight
- **Font parcalari**: Inter-700 (baslik), Inter-400 (govde), Inter-500 (butonlar)
- **Font boyutlari**: Kok 16px, h1 2rem, h2 1.5rem, h3 1.25rem, small 0.875rem

#### Icon Library
**Lucide React** — saydam ikonlar, tutarlı stroke genisligi. Asla emoji kullanilmaz.
- Counter artirma: `Plus` ikonu
- Counter azaltma: `Minus` ikonu
- Sifirla: `RotateCcw` ikonu
- Tema degistir (acik): `Sun` ikonu
- Tema degistir (koyu): `Moon` ikonu
- Gecmis: `History` ikonu

### 6.2 Spacing & Components

#### Spacing Scale
| Isim | Deger | Kullanim |
|------|-------|---------|
| xs | 4px | Icon padding |
| sm | 8px | Inline spacing |
| md | 16px | Component padding |
| lg | 24px | Card padding |
| xl | 32px | Section spacing |
| 2xl | 48px | Page margin |

#### Border Radius
- Buttons: `rounded-lg` (8px)
- Card: `rounded-xl` (12px)
- Input fields: `rounded-md` (6px)
- Full round: `rounded-full`

#### Shadow
```css
/* Light theme card shadow */
.shadow-card {
  box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
}

/* Dark theme card shadow */
.dark .shadow-card {
  box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.3), 0 1px 2px -1px rgb(0 0 0 / 0.2);
}
```

#### Button Pattern
```tsx
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'ghost';
  size: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
  onClick: () => void;
  disabled?: boolean;
  ariaLabel: string;
}
```
- **Primary**: Filled arka plan, beyaz metin
- **Secondary**: Border ve metin, arka plan transparent
- **Ghost**: Sadece metin veya ikon, hover'da hafif arka plan

#### Card Pattern
Container with rounded-xl, shadow-card, surface background. Icerige göre padding lg (24px).

---

## 7. Non-Functional Requirements

### 7.1 Performans
- **İlk yukleme**: < 1.5 saniye (Vite production build, gzip)
- **Bundle hedefi**: < 100KB gzipped JS
- **SAYFA GECISI**: Uygulama tek sayfa oldugundan sayfa geçişi yok. Tüm etkileşimler anında (< 50ms).

### 7.2 Erişilebilirlik (WCAG 2.1 AA)
- Klavye navigasyonu tam destek — Tab/Shift+Tab ile tüm elemanlar arasında geçiş
- Ekran okuyucu uyumu — ARIA live region ile sayac değeri duyurusu
- Kontrast oranı — metin için >= 4.5:1, buyuk metin icin >= 3:1
- Focus state — 2px solid outline, offset ile net gorunurluk
- Touch hedefleri — minimum 44x44px (mobilde 48x48px tercih edilir)

### 7.3 Tarayıcı Destegi
- **Desktop**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Mobil**: iOS Safari 14+, Android Chrome 90+
- **Responsive**: Mobile 320px → Tablet 768px → Desktop 1920px+

---

## 8. Proje Yapısı

```
sayac-78193/
├── public/
│   └── vite.svg
├── src/
│   ├── components/
│   │   ├── Counter.tsx          # Ana sayac bileşeni
│   │   ├── CounterButton.tsx     # +1, -1, Sifirla butonlari
│   │   ├── HistoryList.tsx       # Son bes adim gecmisi
│   │   ├── ThemeToggle.tsx       # Tema degistirici
│   │   └── Header.tsx           # Baslik ve tema toggle iceren header
│   ├── hooks/
│   │   ├── useCounter.ts         # Sayac state ve localStorage yönetimi
│   │   ├── useHistory.ts         # Gecmis state ve yönetimi
│   │   └── useTheme.ts           # Tema yönetimi
│   ├── types/
│   │   └── index.ts              # TypeScript tipleri
│   ├── utils/
│   │   └── storage.ts            # localStorage yardımcı fonksiyonları
│   ├── App.tsx                   # Ana uygulama bileşeni
│   ├── App.css                  # Tailwind + custom CSS
│   └── main.tsx                 # Vite entry point
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── postcss.config.js
```

---

## 9. Window State (Testing / Dogfood)

```typescript
window.app = {
  state: 'idle',           // idle | loading | error
  counter: {
    value: 0,
    history: [],           // HistoryEntry[]
    theme: 'light'         // 'light' | 'dark'
  },
  version: '1.0.0'
}
```

---

## 10. Ekranlar

| # | Ekran Adı | Tür | Açıklama |
|---|-----------|-----|----------|
| 1 | Ana Sayfa | main | Sayac degeri gosterimi, artir/azalt/sifirla butonlari, gecmis listesi, tema toggle |
| 2 | Bos Gecmis Durumu | empty-state | Henuz islem yapilmadiginda gecmis listesinin altinda gorunur, "Henuz islem yapilmadi" mesaji icerir |
| 3 | Mobil Gorunum | responsive | Ana sayfanin mobil breakpoint'te (320-767px) tek kolon responsive hali |

---

## 11. Kullanıcı Akışı

1. Kullanıcı sayfayı açar → localStorage'dan tema tercihi yüklenir, tema uygulanır → counter degeri yüklenir (veya 0)
2. Kullanıcı +1 butonuna tiklar → counter 1 artar, history guncellenir, localStorage yazilir, UI güncellenir
3. Kullanıcı -1 butonuna tiklar → counter 1 azalır, history guncellenir, localStorage yazilir, UI güncellenir
4. Kullanıcı Sifirla butonuna tiklar → counter 0 olur, history guncellenir (sifirla olarak), localStorage yazilir, UI güncellenir
5. Kullanıcı tema butonuna tiklar → tema toggle edilir, localStorage yazilir, UI guncellenir
6. Kullanıcı sayfayı kapatir → localStorage'daki tum veriler korunur
7. Kullanıcı sayfayı yeniden açar → adim 1 tekrarlanir, onceki durum geri yüklenir
