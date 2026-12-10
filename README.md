# Bilişim Kulübü Web Sunucusu (BSAT Dönem Ödevi)

- **Ad Soyad:** Gözde Ece Özdemir
- **Yayın Portu:** 8068

## Yapılan Adımlar
- **Adım 1 (Makineyi Tanıma):** Sunucunun bellek, kök disk alanı, işlemci çekirdek sayısı ve ağ arayüzü IP bilgileri incelenip kaydedildi.
- **Adım 2 (Kulüp Klasörü):** `kulup` kullanıcı grubu oluşturuldu, `/srv/kulup` dizini açılıp sahiplik ve `775` (`drwxrwxr-x`) izinleri ayarlandı.
- **Adım 3 (Web Sunucusu):** Nginx kuruldu, varsayılan yapılandırma dosyası `8068` portunu dinleyecek ve `/srv/kulup` dizinini sunacak şekilde güncellendi.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` içeriğini HTML sayfasına dönüştüren `duyuru.sh` betiği yazıldı ve `crontab` ile 5 dakikada bir otomatik çalışacak şekilde zamanlandı.
- **Adım 5 (Ağdan Kontrol):** `ss` ile `8068` portunun dinlendiği doğrulandı, `curl` ve tarayıcı üzerinden `200 OK` yanıtı alınarak sayfa görüntülendi.
- **Adım 6 (Günlükler):** `journalctl` ile Nginx servis kayıtları ve `/var/log/nginx/access.log` dosyasından erişim kayıtları incelendi.
- **Adım 7 (Yedekleme):** `/srv/kulup` dizini `tar` komutu kullanılarak günün tarihiyle sıkıştırılmış `.tar.gz` arşivi halinde `~/yedek` klasörüne yedeklendi.

## Yapay Zekâ Kullanımı
WSL/Ubuntu kurulum adımlarında karşılaşılan sistem hatalarının çözümünde, bash betiğindeki döngü sözdizimi doğrulamasında ve komut çıktılarının yorumlanmasında yapay zekâ desteğinden yararlanılmıştır.
