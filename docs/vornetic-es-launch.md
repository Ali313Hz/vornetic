# Vornetic.es — satışa açılış yoxlaması

Bu depo Node.js mağazasıdır. Terminalda işləyən nüsxə yalnız onun çalışdığı kompüterdən görünə bilər; domenin açılması ayrıca yayım addımıdır. Domeni dəyişməzdən əvvəl mağazanı daimi diskli serverdə və HTTPS üzərindən yoxla.

## 1. Hazır mağazanı qorumaq
- İşlək nüsxənin dəyişdirilməmiş ehtiyatını saxla: SQLite snapshot, yüklənmiş məhsul şəkilləri/videolar və təhlükəsiz məkanda mövcud server ayarları. Ehtiyat verilənlər bazasını layihədəki `npm run restore-check` əmri ilə yoxla.
- Yeni boş mağazanı açıb real kataloq kimi göstərmə. Məhsulların, qiymətlərin, variantların, sifarişlərin və yüklənmiş faylların köçdüyünü sınaq nüsxəsində yoxla. Müştəri və sifariş məlumatlarını repoya qoyma.

## 2. Satış ayarları
- Paneldə: satıcı adı, NIF, ünvan, əlaqə e-poçtu, çatdırılma zonaları və qiymətlər. Ünvanı, telefon nömrəsini və e-poçtu təxmin etmə.
- Yalnız faktiki məhsul və variantları satışda saxla. Qiymətin bir lampaya, yoxsa cütə aid olması, dəqiq ölçülər və uyğunluq müştəriyə aydın göstərilməlidir. İstehsalçı və təhlükəsizlik məlumatlarını məhsul sənədlərindən təsdiqlə; avtomobil lampalarının yol istifadəsinə uyğunluğunu ayrıca yoxla.
- Universal paspas və EVO-nu eyni məhsul kimi təqdim etmə. EVO hazırda sorğu ilə işləyirsə, sınaqda onun ödənişli səbətə çevrilmədiyini yoxla.
- Ödəniş metodlarını real hesabda təsdiqlə. Stripe istifadə olunursa, əvvəl test rejimində checkout və webhook-u başdan sona yoxla. SMTP ilə sifariş təsdiqini sınaq ünvanında qəbul etdiyini yoxla.
- İspan və ingilis dillərində telefonda məhsul → variant → səbət → çatdırılma → ödəniş → təsdiq axınını sına. Canlı sifarişlər bazasına saxta sifariş yazma.

## 3. Domeni köçürmək
- Hostda `PUBLIC_URL=https://vornetic.es` və istehsal ayarlarını yoxla. HTTPS, `/sitemap.xml` və həm əsas, həm də `www` ünvanlarını sına.
- DNS-də yalnız veb mağazaya aid qeydləri, təsdiqlənmiş server ünvanına dəyiş. E-poçt üçün MX və təsdiq qeydlərinə toxunma. Köhnə veb qeydlərini geri dönüş üçün qeyd et.
- Domen yeni mağazaya keçəndən sonra xarici bağlantıdan ana səhifə, məhsul, səbət və checkout-u yenidən aç. Yalnız bundan sonra domeni alıcılarla paylaş.
