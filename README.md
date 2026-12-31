<div align="center">
<img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/c/c9/Gnulinux.svg/1280px-Gnulinux.svg.png" alt="GNU ve Tux" width="200">
 
 ÖzgürLinux
  
Özgür yazılım. Sizin kurallarınız.

Gentoo’nun gücünü KDE Plasma’nın rahatlığıyla buluşturan, Türkçe açılan GNU/Linux dağıtımı.
</div>
Not: Proje geliştirme aşamasındadır. ISO henüz yayımlanmadı ve gerçek donanımda test edilmedi.





✨ Öne çıkanlar
* KDE Plasma: Türkçe dil, Q klavye ve İstanbul saat dilimiyle hazır gelir.
* Canlı sistem: Diske dokunmadan USB’den deneyin.
* Calamares kurucu: Dil, disk, kullanıcı ve ekran kartı adım adım seçilir.
* Portage + Flatpak: Sistemi Portage ile yönetin, uygulamaları Flathub’dan kurun.
* Hazır çekirdek: gentoo-kernel-bin sayesinde çekirdek derlemek gerekmez.
* Sade GRUB teması: Canlı ISO’da ve kurulu sistemde aynı mat görünüm.
* 
🖥️ Açılış ekranı

Temsili önizleme; gerçek açılış ekranında küçük farklar olabilir.


🎮 Ekran kartı desteği

Ekran kartı	Sürücü
NVIDIA GTX 16xx ve RTX	Resmi sürücü, ISO içinde
NVIDIA GTX 900 / 1000	580 sürücüsü (kurulumda internet gerekir)
AMD Radeon	amdgpu ve Mesa
Intel	Mesa ve video hızlandırma


📦 Paket yönetimi

paket ara vlc        # paket ara
paket kur vlc        # paket kur
paket kaldir vlc     # paket kaldır
paket guncelle       # sistemi güncelle
paket cekirdek       # çekirdeği güncelle

Masaüstü uygulamaları için KDE Discover veya flatpak install flathub <uygulama> kullanılabilir.

Hazır gelen uygulamalar: Firefox, LibreOffice, VLC, Dolphin, Konsole, Kate, Okular, Gwenview, Ark, Spectacle, KCalc ve KDE Partition Manager.

🚀 Kurulum

Gerekenler: 64 bit (x86_64) bilgisayar, en az 3 GB RAM, 30 GB disk. Secure Boot kapalı olmalı.
1. ISO’yu USB’ye yazın (USB’deki her şey silinir).
2. Bilgisayarı USB’den başlatın. Canlı kullanıcı ozgur, parola live.
3. Masaüstündeki “ÖzgürLinux’u Kur” simgesine tıklayın.
4. Adımları tamamlayıp yeniden başlatın.
🔧 ISO’yu derlemek
GitHub üzerinde: Actions → ISO derle → Run workflow. İş başarıyla biterse ISO, OzgurLinux-ISO adıyla indirilebilir.

Linux bilgisayarda: (en az 40 GB boş alan gerekir)
unzip ozgurlinux.zip
cd ozgurlinux
sudo bash build.sh

🕊️ Dört özgürlük
1. Programı istediğiniz amaçla çalıştırma
2. Kaynak kodunu inceleme ve değiştirme
3. Kopyalarını paylaşma
4. Değiştirilmiş sürümleri dağıtma
NVIDIA sürücüsü, bazı donanım yazılımları ve Flathub’daki bazı uygulamalar özgür yazılım değildir.

❓ Sık sorulanlar

<details> <summary>Her şeyi derlemem gerekiyor mu?</summary>
Çoğunlukla hayır. Gentoo’nun hazır ikili paket sunucusu açıktır; uygun paket yoksa Portage kaynaktan derler.
</details>
<details> <summary>Windows’un yanına kurulabilir mi?</summary>
Kurucuda elle bölümleme yapılabilir, ancak bu henüz denenmedi. Önce dosyalarınızı yedekleyin.
</details>
<details> <summary>Disk şifreleme var mı?</summary>
Henüz yok.
</details>

🤝 Katkı
Hata bildirimi ve önerileriniz için bir Issue açabilirsiniz.

ÖzgürLinux bağımsız bir projedir; GNU, Gentoo, KDE veya Flathub’ın resmi ürünü değildir. GNU ve Tux görseli: <a href="https://commons.wikimedia.org/wiki/File:Gnulinux.svg">Gnulinux.svg</a>, Free Art License. Tux: Larry Ewing, Simon Budig, Anja Gerwinski; GNU başı: Aurelio A. Heckert.
