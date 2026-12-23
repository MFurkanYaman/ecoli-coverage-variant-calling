# Dizileme Derinliğinin SNP ve Indel Bulma Doğruluğuna Etkisi

**Effect of Sequencing Coverage on SNP and Indel Calling Accuracy: A Simulation Study on E. coli**

Bu depo, dizileme derinliği (coverage) 30x'ten 5x'e düştüğünde SNP, ekleme (INS) ve silme (DEL) bulma başarısının nasıl değiştiğini inceleyen bir simülasyon çalışmasını içerir.

E. coli genomuna yeri bilinen mutasyonlar eklenir, bu genomdan yapay okumalar üretilir ve bulunan varyantlar eklenen mutasyonlarla karşılaştırılır.

## Veri

Referans genom: *Escherichia coli* K-12 MG1655, 4.641.652 baz

- Kaynak: NCBI RefSeq
- Assembly: [GCF_000005845.2 (ASM584v2)](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000005845.2/)
- Dizi: [NC_000913.3](https://www.ncbi.nlm.nih.gov/nuccore/NC_000913.3)

Mutasyonlar ve okumalar simülasyonla üretilmiştir, gerçek dizileme verisi kullanılmamıştır.

## Yöntem

| Adım | Araç | Çıktı |
|---|---|---|
| 1. Referans genoma 3000 mutasyon ekleme (2000 SNP, 500 ekleme, 500 silme) | Python | `truth.vcf`, `mutasyonlu.fa` |
| 2. Okuma üretme (150 harf, çift uçlu) | ART | FASTQ |
| 3. Okumaları orijinal referansa hizalama ve sıralama | minimap2, samtools | BAM |
| 4. Varyant bulma ve normalizasyon | bcftools | VCF |
| 5. Bulunanları doğru cevapla karşılaştırma | Python | `sonuclar.csv` |

Derinlikler: 30x, 20x, 10x, 5x. Her derinlik, 5 farklı mutasyon setiyle tekrarlandı (tohumlar: 42, 1, 2, 3, 4).

## Sonuçlar

Bulma oranı (recall), %, 5 tekrarın ortalaması ± standart sapma:

| Derinlik | SNP | INS | DEL |
|---|---|---|---|
| 30x | 98,76 ± 0,16 | 98,40 ± 0,14 | 99,00 ± 0,53 |
| 20x | 98,76 ± 0,16 | 97,84 ± 0,26 | 98,96 ± 0,55 |
| 10x | 98,44 ± 0,14 | 90,00 ± 1,38 | 95,40 ± 0,94 |
| 5x | 94,45 ± 0,76 | 65,64 ± 1,42 | 76,68 ± 2,18 |

Kesinlik (precision), %, 5 tekrarın ortalaması ± standart sapma:

| Derinlik | SNP | INS | DEL |
|---|---|---|---|
| 30x | 99,34 ± 0,10 | 99,88 ± 0,11 | 100 |
| 20x | 99,66 ± 0,15 | 99,80 ± 0,25 | 100 |
| 10x | 99,57 ± 0,20 | 99,21 ± 0,33 | 100 |
| 5x | 95,88 ± 0,25 | 98,27 ± 0,59 | 100 |

![Bulma oranı](sonuclar/recall_grafigi.png)

![Kesinlik](sonuclar/precision_grafigi.png)

## Dosyalar

- `ecoli_coverage_variant_calling.ipynb`: bütün kod ve çıktılar
- `data/`: referans genom
- `sonuclar/truth.vcf`: eklenen mutasyonların listesi, tohum 42 (cevap anahtarı)
- `sonuclar/mutasyonlu.fa`: mutasyonlu genom, tohum 42
- `sonuclar/sonuclar.csv`: bütün derinlik ve tekrarların puanları
- `sonuclar/recall_grafigi.png`, `sonuclar/precision_grafigi.png`: grafikler

FASTQ, SAM ve BAM dosyaları büyük oldukları için depoda yok. Tohumlar sabit olduğundan not defteri çalıştırılınca yeniden üretilirler.

## Çalıştırma

1. Not defterini Google Colab'da açın.
2. Google Drive'da `ecoli_projesi` klasörünü, içinde `data` ve `sonuclar` klasörlerini oluşturun.
3. Referans genom dosyasını `data` klasörüne koyun.
4. Hücreleri sırayla çalıştırın. Gerekli araçlar ilk bölümde kuruluyor.

## İlgili çalışma

Seah YM, Stewart MK, Hoogestraat D, Ryder M, Cookson BT, Salipante SJ, Hoffman NG. In Silico Evaluation of Variant Calling Methods for Bacterial Whole-Genome Sequencing Assays. *Journal of Clinical Microbiology*, 2023; 61(8). [DOI: 10.1128/jcm.01842-22](https://doi.org/10.1128/jcm.01842-22)
