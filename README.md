# AdaBoost ve Zayıf Öğrenici Teorisi — Kontrollü Deneylerle Mekanizma İncelemesi

**ISE 521 · Yapay Zekâda Öğrenme Yöntemleri — Konu 03** (Sakarya Üniversitesi)
Joudi Tafran (y265052030) · Şehed Dakkak (y265012059)

Bu depo, final raporundaki (IEEE iki sütunlu konferans bildirisi,
`rapor/AdaBoost_Rapor_Overleaf.pdf`) **tüm şekilleri ve sayısal değerleri** üreten kodu içerir.

## Özet

Ayrık AdaBoost, karar kütükleriyle sıfırdan uygulanmış ve kontrollü sentetik verilerle adım adım
incelenmiştir. Defter; örnek ağırlıklarının üstel güncellenmesini (ilk 10 iterasyonda nokta
boyutlarıyla), $\alpha_m$'in hata payına göre analitik türevini (SymPy + sayısal en iyileme),
eğitim hatası üst sınırını ($\text{eğitim hatası} \le \prod Z_m \le e^{-2\sum\gamma_m^2}$) ve
üstel kaybın fonksiyon uzayında gradyan inişi olarak yorumlanmasını kod üzerinde doğrular.
Eğitim hatası sıfıra indikten sonraki marjin davranışı iki veri ailesinde 30 bağımsız tekrarla
sınanır; scikit-learn ile fark Gini ölçütlü kütükle birebir yeniden üretilir; XOR ve etiket
gürültüsü ile yöntemin sınırları gösterilir.

Başlıca bulgular: kapalı formlar ile sayısal sonuçlar arasındaki en büyük sapma $2.2\cdot10^{-8}$;
disk–halka verisinde eğitim hatası 32. adımdan itibaren sıfır; eğitim hatası sıfırken test
hatası 20 boyutlu gerçek marjinli veride ortalama %27 azalır, 2B disk–halkada ortalamada azalmaz (en küçük
marjin ikisinde de büyür); %10 etiket gürültüsünde toplam ağırlığın %39'u hatalı etiketlerde birikir.

## Depo yapısı

```
noteBook/AdaBoost_Mekanizma.ipynb   tüm deneyler (çalıştırılmış hâliyle, çıktılar dahil)
noteBook/figures/                   defterin ürettiği 13 şekil: PDF (vektörel) + PNG (300 DPI)
rapor/AdaBoost_Rapor_Overleaf.pdf   final raporu (IEEE konferans şablonu, 6 sayfa)
rapor/AdaBoost_Rapor_LaTeX/         raporun LaTeX kaynağı (main.tex) ve kullandığı 6 şekil
sunum/                              ara sınav sunumu (26.11.2026)
requirements.txt                    sabit sürümlü bağımlılıklar
setup.cfg                           kod stili ayarı (PEP-8, satır uzunluğu 99)
LICENSE                             MIT lisansı
```

## Kurulum

Python 3.13 ile test edilmiştir.

```bash
git clone https://github.com/JoudiTafran/ISE521-AdaBoost_Mekanizma.git
cd ISE521-AdaBoost_Mekanizma
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Tek komutla tüm deneyler ve şekiller

```bash
jupyter nbconvert --to notebook --execute --inplace noteBook/AdaBoost_Mekanizma.ipynb
```

Komut defteri baştan sona çalıştırır (tipik bir dizüstü bilgisayarda yaklaşık 1 dakika), tüm
sayısal sonuçları defterin hücre çıktılarına yazar ve `noteBook/figures/` klasöründeki 13 şekli
(PDF + PNG) yeniden üretir.

## Raporu derleme

`rapor/AdaBoost_Rapor_LaTeX/main.tex` IEEE konferans şablonunu (`IEEEtran.cls`, TeX Live ve
Overleaf'te hazır gelir) kullanır; şekilleri aynı klasördeki `figures/` alt klasöründen alır.

- **Yerel:** `cd rapor/AdaBoost_Rapor_LaTeX && pdflatex main.tex && pdflatex main.tex`
- **Overleaf:** `AdaBoost_Rapor_LaTeX` klasörünü zip olarak yükleyin (New Project → Upload Project),
  derleyici: pdfLaTeX.

`rapor/AdaBoost_Rapor_LaTeX/figures/` içindeki 6 PDF, `noteBook/figures/` klasöründeki aynı adlı
dosyaların kopyasıdır; defter yeniden çalıştırılıp şekiller değişirse bu 6 dosya da güncellenmelidir.

## Yeniden üretilebilirlik

- **Tohumlar:** `SEED = 42`; her veri kümesi bundan türetilen ayrı bir tohumla üretilir
  (`np.random.default_rng(SEED + k)`), scikit-learn için `random_state=SEED`. Defterde başka
  rastgelelik kaynağı yoktur.
- **Sürümler:** `requirements.txt` içinde sabitlenmiştir.
- **Şekiller:** matplotlib ile birlikte gelen STIX yazı tipi kullanılır, dosyalar zaman damgası
  olmadan kaydedilir. Defter iki kez baştan çalıştırıldığında 26 şekil dosyasının tamamı ve tüm
  metin çıktıları birebir aynı çıkmıştır.

## Kod ↔ rapor eşlemesi

Her kod hücresinin ilk satırı, hücrenin rapordaki karşılığını belirtir (ör.
`# Ayrık AdaBoost (rapor: Denklem 2–5, Bölüm III-A)`).

| Defter bölümü | İçerik | Rapor |
|---|---|---|
| 1–2 | Kurulum, hiperparametreler, sentetik veri | Bölüm IV-A |
| 3 | Karar kütüğü (ağırlıklı 0-1 hatası) | Denklem 1–2 |
| 4 | AdaBoost (sıfırdan) | Denklem 2–5 |
| 5 | İlk 10 iterasyon: ağırlıklar ve kütükler | Şekil 1, Bölüm IV-B |
| 6 | Ağırlık çarpanları $1/(2e_m)$, $1/(2(1-e_m))$ | Denklem 10, Tablo I |
| 7 | Topluluk karar sınırı | Şekil 4 |
| 8 | $\alpha_m$'in analitik türevi (SymPy + sayısal) | Denklem 7–9, Şekil 2, Tablo I |
| 9 | Eğitim hatası üst sınırı | Denklem 11–13, Şekil 3 |
| 10 | Üstel kayıp = fonksiyon uzayında gradyan inişi | Denklem 14–16, Tablo I |
| 11 | Marjin: eğitim hatası sıfırdan sonra (tek koşu + 30 tekrar) | Denklem 17–19, Şekil 5, Tablo II |
| 12 | scikit-learn (SAMME) ve Gini kütüğü | Denklem 20–21, Bölüm V-A |
| 13 | XOR: zayıf öğrenici koşulu zayıflarsa | Bölüm IV-E |
| 14 | Etiket gürültüsü | Şekil 6, Bölüm IV-E |

## Kod standardı

Kod PEP-8 uyumludur (`pycodestyle`, satır uzunluğu 99; bkz. `setup.cfg`). Fonksiyonlar
belgelendirme dizeleriyle açıklanmıştır.

## Lisans

MIT — bkz. `LICENSE`.
