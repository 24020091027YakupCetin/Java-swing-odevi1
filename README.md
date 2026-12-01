# Java Swing - Sipariş Sepeti Uygulaması (EKİP GO)

Java Swing ve NetBeans GUI Builder kullanılarak geliştirilmiş, çok ekranlı masaüstü alışveriş sepeti ve ödeme simülasyonu uygulaması.

## Özellikler

- Çok Ekranlı Akış (JFrame Geçişleri): Ana Sayfa, Ürünler, Sepet ve Ödeme Ekranı arasında sepet verisini koruyarak geçiş yapabilme.
- Dinamik Sepet Yönetimi (JTable & ArrayList): Seçilen ürünleri listeleme, adet ve birim fiyat üzerinden ara toplam, kargo (500 TL üzeri ücretsiz) ve %20 KDV hesaplama.
- İndirim Kuponu Sistemi:Geçerli kupon kodları (INDIRIM10, INDIRIM20, SEPET100) ile oran veya sabit tutar bazlı indirim uygulama.
- Ürün Temizleme:Tablo üzerinden işaretlenen seçili ürünleri çıkarma veya sepeti tek tuşla sıfırlama.
- Ödeme Doğrulama ve Fatura Özeti: Kart numarası (16 hane), son kullanma tarihi (AA/YY), CVV (3 hane) ve adres doğrulaması sonrasında maskeli kart bilgisiyle sipariş faturası oluşturma.

## Proje Yapısı

- AnaSayfa.java: Uygulamanın karşılama ve yönlendirme ekranı.
- Ürünler.java: Ürünlerin listelendiği ve sepete eklendiği ekran.
- Sepet.java: Sepet tablosu, KDV/kargo hesaplamaları ve indirim kuponu işlemlerinin yönetildiği ekran.
- OdemeEkranı.java: Kart/adres doğrulama, ödeme tamamlama ve fatura özeti ekranı.
- SepetUrunu.java: Sepetteki ürünlerin ad, birim fiyat ve adet bilgilerini tutan model sınıfı.

## Kullanılan Teknolojiler

- Dil: Java (JDK)
- Arayüz Kütüphanesi: Java Swing (javax.swing)
- IDE: Apache NetBeans
