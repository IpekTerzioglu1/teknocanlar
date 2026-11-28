# teknocanlar

## Özet

## Kullanılacak Teknolojiler
1. ML
2. Database
   - PostgreSQL

## RoadMap
1. Tefastan verileri çekicez
2. Verileri temizleyeceğiz ki modele uygun olsun. (hatalar, eksikler düzeltilecek)
3. Temiz verileri databasede depolayacağız.
4. Sadece fonların fiyatlarını (temizlenmiş verilerden bahsediyorum) bilmek yetmiyor. 2 şey var. 1.si: Bu verilerden yeni veriler de türetmek lazım. örneğin bi fonun sadece fiyatını bilmek yetmiyor. pahalı mı ucuz mu belli değil. bi anlam ifade etmiyor. Dün bugüne göre yüzde kaç değişti, Son 5 günde yüzde kaç değişti gibi şeyler de türetmemiz lazım. 2.si: ya başka bilgilere de ihtiyacımız onu asmin yazsın
5. Modeli eğitme:
   diyelim ki elimizde 1 yıllık veri var. ilk 6 aylık veriyi (her günü) sonuçlarıyla birlikte modele veriyoruz (düştü mü düşmedi mi sonuçlarıyla). sonra son 6 aylık veriyi sonuçları olmadan veriyoruz ve model her günü (fon düştü mü düşmedi mi) tahmin üretiyor. tahminleri gerçek sonuçlarla uyuşuyor mu diye bakıyoruz.  bu testin sonucunda çıkan doğruluk oranıyla napıcaz anlamadım.
   bizim model her gün tahmin oluşturacak. bi gün tahmin yaptı, sonraki gün gelince tahmini gerçek sonuçla karşılaştırabilicez.

