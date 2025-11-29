## Diğer Grup Sunumu

### Genel Özellikler:

* Onboarding sayfası tanıtıldı (hocaya göre değerlendirilebilir bir fikir).

* TTS (Text-to-Speech) özelliği kullanılmış.

* Wikidata instance’a göre node renkleri belirleniyor; advanced search sırasında seçilen node’ların rengi değişiyor.

* CMS benzeri bir sistem üzerinden dinamik dil değiştirme yapılabiliyor.

### Gelecek Geliştirmeler:

* Node’ları “bookmark” etme özelliği.

* Yeni bağlantılar için öneri sistemi.

* Activity bar üzerinde geliştirmeler.

* Kullanıcıların kişisel notlarını tutabileceği “notepad” alanı.

* En çok bağlantıya sahip node’ların vurgulanması (daha büyük veya parlak).

* Grafın yaşam döngüsünün (life cycle) görselleştirilmesi (bizdeki snapshot mantığına benziyor).

* “Suggested boards” özelliği.

* Raporları yönetmek için admin panel geliştirmesi.

### Hocanın Yorumu:

* “Delivery” zayıftı; farklı kullanıcı tiplerini (ör. yeni gelen, sık kullanıcı) de düşünmeliydiniz.

* “Node’a tıkladığında kullanıcı ne görmek ister?” sorusuna odaklanın.

* Greta Thunberg örneğinde: Node bilgileri organize şekilde görünmeli.

* Genel olarak şu sorular yanıtlanmalı: Ne, nerede, neden?

* Özellikle kişi node’larında: isim, doğum yeri, meslek, aktif olduğu alan, ödüller, ürettikleri işler (ör. “creator of”), tanınırlık nedenleri, yaşıyor mu/ölmüş mü vb. bilgilerin tekil ve düzenli şekilde gösterilmesi gerektiğini vurguladı.

* Yinelenen property’ler birleştirilmeli, awards gibi alanlar gruplanmalı.

* “Rumor” node’unda “What are the rumors?” sorusu cevaplanabilir olmalı.

* Genel olarak flow state — kullanıcının keşfederken akışta kalabilmesi — önemli.

## Bizim Grup Notları

### Genel Geri Bildirimler:

* Activity Stream: “OpenAI” veya “Esra” gibi isimlere tıklanabilmeli; tıklandığında ilgili node graph üzerinde highlight edilebilir. (Muhtemelen discussion kısmında da beklenir.)

* Map: Location’a gitme özelliği beğenildi ancak edge’lerin çok “messy” olduğu belirtildi.

* Graph UI: Görsel düzenin ve okunabilirliğin geliştirilmesi gerektiği ima edildi.

* Node Listesi: Node listesinde başlık (title) bilgisi olmalı. 500+ node durumunda yönetim nasıl olacak soruldu. Yusuf advanced search’ü gösterdi; ancak hocaya göre bazı genel bilgiler (ör. profession, photo) doğrudan görünmeli.

* Property Gruplama: Aynı isimli property’ler tek başlıkta toplanmalı; fotoğraf varsa gösterilmeli.

* Comments: Yorumlarda node mention özelliği olmalı.

* Rival Case: “Who are rivals?” araması yalnızca ilgili node’ları öne çıkarmalı; sonrasında “Why are they rivals?” sorusuna sistemde yanıt bulunabilmeli.

* Bidirectional Edge: Bazı ilişkiler çift yönlü olabileceği için buna özel bir buton eklenebilir.

* Map Search: “Where is Vatican?” gibi mekân bazlı aramalar veya “most distant artwork” gibi konum tabanlı sorgular yapılabilmeli.

* Onboarding: Kullanıcı “büyük node ne anlama geliyor?” gibi soruları anlamalı — onboarding ekranında açıklanmalı.

* Edge Bilgisi: Edge detayında ilişki türü (“manufactured by” vb.) net biçimde görünmeli; bu bilgiler üstte yer almalı.

* Collaborators: En çok katkı sağlayan kullanıcılar “collaborators” alanında gösterilebilir.

* Full Screen: Uygulanacak.

* Generic Human Info: İnsan odaklı board’larda kişi bazlı default bilgiler (nereli, yaşıyor mu, fotoğraf, mezun olduğu okul vb.) otomatik sunulmalı.

* Node Ekleme: “Add all” özelliği eklenebilir.

* Edge Search: Yalnızca property bazlı arama olumlu bulundu.

* Reports: Rapor sayısına göre sıralama yapılmalı; ayrıca kullanıcıların geçmiş aktiviteleri görüntülenebilmeli.

* Permission: Başkalarının eklediği içeriği doğrudan silme hakkı sorgulandı.

### Genel Çıkarımlar

#### Akış:
* Kullanıcı etkileşimleri doğal ve keşif temelli olmalı. Örneğin activity stream’den bir node’a tıklanınca diğer node’ların küçülmesi veya bağlamın görsel olarak vurgulanması bekleniyor.

#### UI/UX Önceliği:
* Hocanın özellikle vurguladığı konu “Focus on the graph.” Görsellik, etkileşim akışı ve okunabilirlik en kritik kısımlar.

#### Veri Sunumunda Organizasyon:
* Node ve edge detaylarının düzenli, gruplanmış, yinelenmeyen ve bilgi yoğunluğunu kaldırabilecek biçimde sunulması bekleniyor.