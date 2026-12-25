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

## Kaynak ve paketleme

`makepkg -s` komutu PKGBUILD tarifinden paketi oluşturur. Tarif,
[AUR eta-touchdrv-git](https://aur.archlinux.org/packages/eta-touchdrv-git)
uyarlamasıdır ve [eta-touchdrv kaynak sürümünü](https://gitlab.com/vrdons/eta-touchdrv/-/tree/bcaa79863fff06d93a1a582b75b4ba9513feb45e)
sabitler. src ve integration dizinleri paketteki modül kodunu, DKMS,
systemd ve udev ayarlarını incelemek için içerir. Yeniden derleme sırasında
tarif bunları sabitlenmiş kaynaktan üretir. Vestel dokunma sunucuları
ve kalibrasyon araçları upstream tarafından hazır ikili olarak dağıtılır.
Telif bilgileri COPYRIGHT dosyasındadır. Tüm modellerde fiziksel doğrulama
tamamlanmamıştır.
