Proje Kurulumu

-Logon 
* Username alanının eklenmesi (header dosyasına (include/fix_message.h) username 553 alanının eklenmesi)

-Test ortamının kurulması (Parity Trading)
*Parity trading 0.0.6 versiyonu kurularak myAlgo programı harici bir terminale bağlantı yapabilmiştir.
**Parity Trading Kullanımı
Kurulduktan sonra
* Application Klasöründen "system" programı çalıştırılır
* Systeme fix bağlantısı yapılabilmesi için yine application klasöründen "fix" programı çalıştırılır.
* Parity Fix programının Nasdaq Standartlarında TCP bağlantısı yapabilmesi için Parity Trading grubunun yazmış olduğu başka bir program olan Nassau kurularak application klasöründeki "gatewayTcp" programı çalıştırılır.

