# Öznitelik Tabanlı ve Erişim Destekli İstem Mühendisliğini Birleştiren Sentetik Veri Üretimi

<!-- Colab bağlantısını kendi notebook yolunla değiştir:
     https://colab.research.google.com/github/KULLANICI_ADI/DEPO_ADI/blob/main/NOTEBOOK_ADI.ipynb -->
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/melekozdemir/DEPO_ADI/blob/main/NOTEBOOK_ADI.ipynb)

Büyük dil modelleri (LLM) ile sentetik veri üretirken iki temel sorunla karşılaşılır: üretilen örnekler birbirine çok benzer (**düşük çeşitlilik**) ve gerçek verinin dilinden, içeriğinden uzaklaşır (**düşük gerçekçilik**). Bu proje, iki istem mühendisliği yaklaşımını birleştirerek bu sorunları birlikte çözmeyi amaçlar:

- **Öznitelik tabanlı istem (attribute-based prompting):** Her istem; konu, uzunluk, üslup, duygu gibi özniteliklerin farklı bir birleşimiyle oluşturulur. Böylece model hep aynı tür örneği üretmek yerine kontrollü ve çeşitli veri üretir.
- **Erişim destekli üretim (Retrieval-Augmented Generation, RAG):** İsteme, gerçek veri kümesinden anlamsal olarak en benzer örnekler eklenir. Model bu örneklerden yola çıkarak gerçek veriye daha yakın içerik üretir.

## Yöntem

```mermaid
flowchart LR
    A[Öznitelik havuzu<br/>konu, uzunluk, üslup, ...] --> C[İstem oluşturucu]
    B[(Gerçek veri kümesi)] --> R[Vektör arama<br/>en benzer k örnek]
    R --> C
    C --> L[LLM]
    L --> S[(Sentetik veri)]
    S --> E[Değerlendirme]
```

1. **Öznitelik seçimi:** Öznitelik havuzundan rastgele ya da dengeli bir birleşim seçilir.
2. **Erişim:** Seçilen özniteliklere uygun gerçek örnekler, gömme (embedding) benzerliğiyle veri kümesinden getirilir.
3. **İstem oluşturma:** Öznitelikler ve getirilen örnekler tek bir istemde birleştirilir.
4. **Üretim:** LLM, istemdeki koşullara uygun yeni örnekler üretir.
5. **Değerlendirme:** Üretilen veri, çeşitlilik, gerçekçilik ve kullanışlılık açısından ölçülür.
