# İSG Mevzuatı Soru-Cevap Asistanı

**DL501 — Uygulamalı Derin Öğrenme | Dönem Projesi 7**

6331 sayılı İş Sağlığı ve Güvenliği Kanunu ile İSG Risk Değerlendirmesi Yönetmeliği üzerinde kaynak ve madde numarası göstererek Türkçe cevap üreten akademik RAG prototipi.

## Yöntem

PDF → madde ve konu başlıklarının ayrıştırılması → 400 token / 60 token örtüşme → multilingual-e5-base (768 boyut) → normalize vektörler, FAISS IndexFlatIP → en yakın 3 parça → Gemini 3.1 Flash Lite → kaynaklı yanıt.

Baseline aynı Gemini modelini kaynak metin vermeden kullanır. Önceki Colab çalıştırmasında 52 kanun ve 20 yönetmelik maddesinden 91 parça oluşturulmuştur (69 + 22). Model, kaynak yetersizse bunu belirtmek üzere yönlendirilmiştir; iki kaynak dışı soru testi başarılıdır.

## Sonuçlar

50 kaynak belirtilmiş Türkçe soru (30 kanun, 20 yönetmelik). Her iki yöntem için 50 cevap kaydı.

| Ölçüt | Baseline | RAG |
|---|---:|---:|
| İçerik doğruluğu | 30/50 (%60) | 45/50 (%90) |
| Beklenen kaynak ve madde gösterimi | 32/50 (%64) | 45/50 (%90) |
| Hit@1 | — | 42/50 (%84) |
| Hit@3 | — | 46/50 (%92) |

Hedef Hit@3 ≥ %80. Değerler önceki Colab deneyine aittir. İçerik ve kaynak puanları belgeye dayalı, yapay zekâ destekli tek değerlendiricili inceleme ile verilmiştir; bağımsız uzman doğrulaması yoktur. Boş baseline yanıtı 0 puanlanmıştır. Madde numarası ve kaynak adı değerlendirilmiştir; fıkra/bent ayrı puanlanmamıştır. Soruların kaynak adı içermesi arama başarısını yükseltebilir. Sonuçlar genel mevzuat doğruluğunu garanti etmez.

![Model karşılaştırması](model_karsilastirma.png)

![Arama performansı](arama_performansi.png)

Hit@3 başarısız sorular: 7, 17, 24, 39. RAG cevap değerlendirmesinde 3. soru da başarısızdır (çalışan temsilcisi tanımına ulaşamamıştır). Bu örnekler yanlış kaynak seçiminin cevap kalitesini etkilediğini gösterir.

## Çalıştırma

### Google Colab
1. Bu depo/paketin tamamını ZIP halinde indirin ve Colab'a yükleyin.
2. Notebook açın; gerekiyorsa ilk hücreye aşağıdakileri ekleyin (dosya adı farklıysa uyarlayın):
   ~~~python
   from google.colab import files
   uploaded = files.upload()
   ~~~
   ~~~python
   !unzip -q ISG-RAG-Projesi-main.zip
   %cd /content/ISG-RAG-Projesi-main
   ~~~
3. Düzenlenmiş notebook dosyası `ISG_RAG_Projesi.ipynb` içinde ilk bölüm kayıtlı sonuçları API kullanmadan yeniden oluşturur. İkinci bölümden itibaren bağımlılıklar yüklenir.
4. Colab Secrets bölümünde `GEMINI_API_KEY` oluşturun ve notebook erişimini etkinleştirin. Anahtarınızı GitHub'a koymayın.
5. Embedding + FAISS bölümünü çalıştırarak güncel index'i oluşturun. Dosyalar `index/` altında kaydedilir. Daha sonra arama ve Gemini bölümlerini çalıştırın.
6. Gradio demosunu isteğe bağlı başlatın. Colab bağlantısı geçici ve şifre korumalıdır; kullanım API kotasını tüketebilir.

### Yerel Jupyter
Python ortamında `pip install -r requirements.txt jupyter` çalıştırın, proje kökünde Jupyter başlatın ve notebook'u açın. API anahtarını `GEMINI_API_KEY` ortam değişkeni olarak tanımlayın.

## Dosyalar

- `ISG_RAG_Projesi.ipynb`: düzenlenmiş yürütülebilir çalışma defteri, retrieval ve isteğe bağlı deney.
- `6331_ISG_Kanunu.pdf`, `Risk_Degerlendirmesi.pdf`: kaynak belgeler.
- `test_seti.csv`: 50 soruluk test.
- `kanun_chunks.json`: özgün Colab çalışmasından arşivlenen 69 kanun parçası (varsayılan olarak kullanılır; notebook PDF'den yeniden bölme seçeneği de sunar).
- `model_karsilastirma.csv`: kaydedilmiş 100 cevap kaydı.
- `degerlendirme_sonuclari.csv`: içerik ve kaynak 0/1 puanları.
- `deney_ozeti.json`: önceki Colab arama ölçümleri ve karşılaştırma özeti.
- `*.png`: rapor grafikleri.

## Sınırlamalar ve tekrar üretilebilirlik

Güncel 91 vektörlük index bu pakete hazır binary olarak konulmamıştır; notebook oluşturur. Orijinal Colab kütüphane sürümleri sabitlenmemiştir. PDF metin çıkarımı ve model sürümlerindeki değişiklikler yeni deney sonuçlarını etkileyebilir. Yeni Gemini deneyi kota ve maliyet nedeniyle varsayılan kapalıdır; aktive edilirse yeni dosyaya yazılır, eski puanlar değişmez. Yeni cevaplar yeni değerlendirme gerektirir. PDF'lerdeki dipnotlar ve mevzuat güncelliği göz önünde bulundurulmalıdır. Demo hukuki danışmanlık veya gerçek İSG kararlarına dayanak değildir.

## Kaynaklar

- 6331 sayılı Kanun: https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6331&MevzuatTur=1&MevzuatTertip=5
- İSG Risk Değerlendirmesi Yönetmeliği: https://www.mevzuat.gov.tr/anasayfa/MevzuatFihristDetayIframe?MevzuatNo=16925&MevzuatTertip=5&MevzuatTur=7
- E5: https://huggingface.co/intfloat/multilingual-e5-base
- FAISS: https://github.com/facebookresearch/faiss
- Gemini API: https://ai.google.dev/gemini-api/docs
