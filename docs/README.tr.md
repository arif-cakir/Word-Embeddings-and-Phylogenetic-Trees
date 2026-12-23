# Bakteri DNA’sında ProtVec ve Word2Vec karşılaştırması

[Notebook](../Word%20Embeddings%20and%20Phylogenetic%20Trees%20Application.ipynb) · [Tez PDF’si](../Word%20Embeddings%20and%20Phylogenetic%20Trees.pdf) · [English](../README.md)

DNA dizilerinden oluşturulan ağaçlar, taksonomi bilgileriyle oluşturulan ağaca ne kadar benziyor? NCBI’dan alınan **51 Acidobacteriota kaydı** için beş farklı vektör temsiliyle ağaçlar oluşturdum ve her birini aynı referansla karşılaştırdım.

**Bu deneyde ProtVec ağaçlarındaki etiket sırası, Word2Vec’e kıyasla referansa daha yakındı.** Ölçüm için aynı kaydı iki ağaçta bir çizgiyle eşleştiren bir grafik (*tanglegram*) kullandım. Dallar yeniden sıralandıktan sonra eşleşen etiketler birbirine ne kadar yakın konumdaysa *entanglement* değeri o kadar düşük oluyor.

![Referans ağaca göre entanglement değerleri ProtVec 0 için 0,16, ProtVec 1 için 0,19, CBOW için 0,31 ve Skip-gram için 0,33.](entanglement.svg)

*Notebook’ta “ProtVec 2” başlığını taşıyan referans karşılaştırması, ProtVec 0 girdisini tekrar kullanıyor. Bu nedenle grafikte yalnızca dört ayrı karşılaştırma yer alıyor.*

## Yöntem ve yorum

Biopython ve pandas ile NCBI kayıtlarını işledim. Referans ağacı, taksonomik kategorilere sayısal kodlar atayarak oluşturdum. Diğer beş ağaç için BioVec’in üç ProtVec çıktısını ve Gensim’in iki Word2Vec mimarisini kullandım. Kosinüs benzerliklerini scikit-learn ile hesaplayıp benzerlik matrisinin satırlarını SciPy kütüphanesindeki Ward yöntemiyle kümeledim.

Kategorilere verilen kodlar referans ağacın biçimini etkiliyor. Ölçülen değer etiketlerin sıralanışını yansıttığı için bu sonuçlardan evrimsel akrabalığın hangi doğrulukla tahmin edildiği çıkarılamaz.

## Projeyi inceleme

[Notebook’un](../Word%20Embeddings%20and%20Phylogenetic%20Trees%20Application.ipynb) 5. bölümünde altı ağaç, 6. bölümünde karşılaştırmalar ve ölçüm sonuçları bulunuyor. [Tezin](../Word%20Embeddings%20and%20Phylogenetic%20Trees.pdf) 14–18. sayfalarında deney, 19–23. sayfalarında bulgular anlatılıyor.

Kayıtlı çıktıları görmek için kurulum gerekmiyor. Deneyi tekrarlamak için uyumlu kütüphane sürümleri ve repoda yer almayan özgün NCBI tablosu (`Acidobateriota.tsv`) gerekiyor.

**Arif Çakır** · İstanbul Teknik Üniversitesi, Matematik Mühendisliği · Şubat 2024

[İlk çalışmamda](https://github.com/arif-cakir/GraduationProject) iki Word2Vec modelinin beş dili nasıl grupladığını karşılaştırmıştım. Bu çalışmada bir referans ağaç ekleyerek karşılaştırmayı sayısal olarak da değerlendirdim.
