Welcome to the buildfarm wiki!
# Başlangıç
* buildfarm kodları yerel diske indirilir.

    `git clone https://github.com/LimeLinux/buildfarm.git`
* İndirilen dizine girilir kurulum betiği çalıştırılır.

   `python setup.py install`

* Pisi için gerekli ayarlamalar (mimari ,sürüm numarası) yapılır.
  
   `nano /etc/pisi/pisi.conf`

* Buildfarm için gerekli ayarlamalar yapılır

  `nano /etc/buildfarm/auth.conf`

  `nano /etc/buildfarm/buildfarm.conf`

* İlk çalıştırma için komut verilir.

   `buildfarm-init`

   Bu aşamada gerekli dizinler oluşturulur, uzaktaki paket dosyaları ayar dosyasında(buildfarm.conf) belirtilen dizine indirilir.