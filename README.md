# Jetson Orin Nano • İlk görüntüye kadar geçen süre

İlk sürümde cihazın güç düğmesine bastıktan sonra canlı kameradan ilk model çıktısını almak yaklaşık **38 saniye** sürüyordu. Aynı donanım ve modelle bu süreyi yaklaşık **5,7 saniyeye** indirdim.

## Deney

Başlangıç noktası cihaz tamamen kapalıyken güç düğmesine basılması, bitiş noktası ise ilk tahminin hazır olmasıydı. İşletim sisteminin açılış ekranını ya da ağ bağlantısının kurulmasını bitiş ölçütü olarak kullanmadım.

| Canlı kamerayla soğuk açılış | Süre |
| --- | ---: |
| İlk yapılandırma | ≈ 38 sn |
| Son yapılandırma · 1. deneme | 5,745 sn |
| Son yapılandırma · 2. deneme | 5,631 sn |

İki ölçümün ortalaması **5,688 sn**. Bu yaklaşık %85 kısalma anlamına geliyor. İki deneme uzun dönem kararlılığını değerlendirmek için yeterli değil.

## Demo kaydından

<p align="center"><img src="docs/assets/desk.jpg" width="360" alt="Güç düğmesi ve harici kronometre"><br><img src="docs/assets/display.jpg" width="170" alt="Uygulama ekranındaki 5,75 saniyelik süre"></p>

Telefonla tuttuğum süre elle başlatılıp durduruldu. Alttaki görüntü uygulamanın kendi sayacından alınan ayrıntıyı gösteriyor. Tabloda proje ölçümlerini kullandım.

---

[Ahmet Güldaş](https://github.com/guldasahmet) · Spikedge staj çalışması, 2026. Bu depo yalnızca sonuçları ve demo görüntülerini içerir. Kaynak kod ve iç mimari paylaşılmamaktadır.
