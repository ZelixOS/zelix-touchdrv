# Zelix Touch Driver

ZelixOS SBE için iki ve dört kameralı optik FATİH tahtalarının x86_64 sürücüsü.
DKMS, OpticalDrv çekirdek modülünü derler. udev, desteklenen USB aygıtına
göre ilgili systemd hizmetini başlatır.

## Kurulum

[ZelixRepo](https://github.com/ZelixOS/zelix-repo) etkin bir sistemde standart
Linux çekirdeği için aşağıdaki komutu çalıştırıp sistemi yeniden başlatın.

```sh
sudo pacman -Syu linux-headers zelix-touchdrv
```

LTS için linux-lts-headers kullanın. Birden fazla çekirdekle çalışıyorsanız
her biri için uygun başlık paketini kurun.

| USB kimliği | Servis |
| --- | --- |
| 6615:0084–0088, 6615:0c20 | zelix-touchdrv@touch2.service |
| 2621:2201, 2621:4501 | zelix-touchdrv@touch4.service |

## Tanılama

```sh
lsusb
dkms status
modinfo OpticalDrv
systemctl status 'zelix-touchdrv@*'
```

Başlatma günlükleri için `journalctl -b -u "zelix-touchdrv@*"` kullanın.
Geçersiz kamera tipi (64) veya çalıştırılamayan sunucu (66) durumunda
systemd otomatik yeniden başlatmayı durdurur. Eksik dosyalar için SBE
Tanılama uygulamasındaki çevrimdışı sürücü kurulumunu kullanabilirsiniz.

## Kaynak ve paketleme

`makepkg -s` komutu PKGBUILD tarifinden paketi oluşturur. Tarif,
[AUR eta-touchdrv-git](https://aur.archlinux.org/packages/eta-touchdrv-git)
uyarlamasıdır ve [eta-touchdrv kaynak sürümünü](https://gitlab.com/vrdons/eta-touchdrv/-/tree/bcaa79863fff06d93a1a582b75b4ba9513feb45e)
sabitler. Başlatıcı, systemd hizmeti ve udev kuralları doğrudan bu
deponun kök dizininden paketlenir. DKMS modülü ve modules-load ayarı
sabitlenen kaynaktan gelir. Vestel dokunma sunucuları ve kalibrasyon
araçları upstream tarafından hazır ikili olarak dağıtılır.
Telif bilgileri COPYRIGHT dosyasındadır. Yeni paket fiziksel tahtada
henüz doğrulanmadı.
