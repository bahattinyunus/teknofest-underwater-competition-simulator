> *“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”*  
> — **Bediüzzaman Said Nursî**

<!-- TEKNOFEST-README-HEADER: v1 -->
<a id="ust"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/banner-light.svg" />
  <img alt="Teknofest Sualtı Yarışması Simülatörü banner" src="./docs/assets/banner-dark.svg" width="100%" />
</picture>

<h1>Teknofest Sualtı Yarışması Simülatörü</h1>

<p><strong>TEKNOFEST 2026 için geliştirilen açık mühendislik projesi.</strong></p>

<p>
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-E30A17?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/README-TECHNICAL-0B192C?style=for-the-badge" alt="Technical README" />
  <a href="https://github.com/bahattinyunus/teknofest-underwater-competition-simulator/commits/main"><img src="https://img.shields.io/github/last-commit/bahattinyunus/teknofest-underwater-competition-simulator?style=for-the-badge&color=06B6D4&label=SON%20COMMIT" alt="Son commit" /></a>
</p>

<p>
  <a href="#proje-ozeti"><strong>Özet</strong></a> •
  <a href="#mimari-ve-teknik-kapsam"><strong>Mimari</strong></a> •
  <a href="#dogrulama-ve-metrikler"><strong>Metrikler</strong></a> •
  <a href="#kurulum-ve-calistirma"><strong>Kurulum</strong></a> •
  <a href="#guvenli-kullanim"><strong>Güvenlik</strong></a>
</p>

</div>

---

<a id="proje-ozeti"></a>
## Proje Özeti

> [!IMPORTANT]
> **Yarışma bağlamı:** TEKNOFEST 2026
> **Depo:** [`bahattinyunus/teknofest-underwater-competition-simulator`](https://github.com/bahattinyunus/teknofest-underwater-competition-simulator)
> **Kapsam:** Bu README, teknik hakemin ilk incelemesinde projenin amacı, çalıştırılabilirliği ve doğrulama durumunu hızlıca değerlendirebilmesi için standardize edilmiştir.

View this file in [English](README.en.md).

> **Kaynak içerik:** Aşağıdaki özgün dokümantasyon, proje ayrıntılarının asıl kaynağıdır. Bu üst bölüm yalnızca ortak TEKNOFEST sunum standardını sağlar; proje metrikleri ve iddiaları mevcut içerikteki kanıtlarla birlikte değerlendirilmelidir.

<a id="mimari-ve-teknik-kapsam"></a>
## Mimari ve Teknik Kapsam

Bu depodaki modüller, çalışma akışları ve sistem sınırları için aşağıdaki özgün README bölümlerine bakın. Yeni teknik iddialar eklenmemiş; proje sahibinin mevcut dokümantasyonu korunmuştur.

```mermaid
flowchart LR
    A[Veri / Sensör / Girdi] --> B[İşleme ve Karar Katmanı]
    B --> C[Çıktı / Kontrol / Görselleştirme]
    C --> D[Loglama ve Doğrulama]
    D -. geri besleme .-> B
    classDef input fill:#0B192C,stroke:#06B6D4,color:#F8FAFC
    classDef core fill:#1E293B,stroke:#E30A17,color:#F8FAFC
    classDef output fill:#0F172A,stroke:#10B981,color:#F8FAFC
    class A input
    class B core
    class C,D output
```

<a id="dogrulama-ve-metrikler"></a>
## Doğrulama ve Metrikler

> [!NOTE]
> Metrik değerleri, test koşulları veya saha sonuçları bu otomatik üst bölümde uydurulmamıştır. Projeye özgü ölçümler aşağıdaki özgün dokümantasyonda mevcutsa oradan alınmalıdır; yoksa gerçek test sonuçlarıyla güncellenmelidir.

| Kontrol alanı | Beklenen kanıt | Durum |
| :--- | :--- | :---: |
| Kurulum | Bağımlılıklar ve çalıştırma komutu | README aşağıda |
| Test / simülasyon | Tekrarlanabilir test veya demo adımı | Projeye göre |
| Performans | Donanım, veri seti ve ölçüm yöntemiyle birlikte metrik | Projeye göre |
| Güvenilirlik | Hata senaryosu, log ve geri kazanım davranışı | Projeye göre |

<a id="kurulum-ve-calistirma"></a>
## Kurulum ve Çalıştırma

Projenin gerçek kurulum, kullanım ve test komutları özgün README içeriğinde aşağıda korunmuştur. Donanım veya hareketli aktüatör içeren projelerde ilk denemeleri simülasyon, kuru çalışma veya güvenli test düzeneğinde yapın.

<a id="guvenli-kullanim"></a>
## Güvenli Kullanım

> [!WARNING]
> Uçuş, roket, sualtı, otonom araç, yüksek gerilim, tıbbi veya siber güvenlik bağlamındaki bileşenleri yalnızca yetkili ekip, uygun test ortamı ve ilgili mevzuata uygun prosedürlerle çalıştırın. Gerçek sistemde denemeden önce simülasyon/kuru çalışma ve geri dönüş planı kullanın.

---

<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-su-alti-simulatoru-dalgic`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->




# Teknofest Sualtı Yarışması Simülatörü
View this file in [English](README.en.md).

`teknofest_simulator`, `uuv_simulator` üzerinde Teknofest 2021 Uluslararası Sualtı Yarışması için geliştirilmiş bir simülasyon ortamıdır.

### Not
`uuv_simulator` ile oluşturmuş olduğunuz aracı spawn etmeniz gerekmektedir. Yakında [İTÜ AUV Takımı GitHub hesabında](https://github.com/itu-auv)
`uuv_simulator` ile sıfırdan araç oluşturma ile ilgili bir kılavuz yayınlayacağız. Bu kılavuz ile tasarladığınız aracı `uuv_simulator` ile
simülasyon ortamına aktarabilecek, ve bu repository üzerinde paylaşılan yarışma ortamına `spawn` ederek kullanabileceksiniz, takipte kalın.
İletişim, soru, öneri ve simülasyon ortamına katkılarınız için [senceryazici@gmail.com](mailto:senceryazici@gmail.com).

## Dependencies
- [ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu)

  `Not: Ubuntu 18.04, ROS Melodic üzerinde test edilmiştir.`

- `uuv_simulator`
  ```sh
  sudo apt install ros-melodic-uuv-simulator
  ```

## Kurulum & Derleme
```sh
# Workspace klasörü oluşturulur
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone git@github.com:itu-auv/teknofest-su-alti-simulatoru-dalgic.git
cd ~/catkin_ws

# Paket derlenir
catkin build -- teknofest_simulator
# Kaynak yapılıp kurulum tamamlanır
source devel/setup.bash
```

## Çalıştırma
Simülasyon ortamı aşağıdaki komut ile çalıştırılabilir.
```sh
roslaunch teknofest_simulator start.launch
```

## Lisans
Detay için [LICENSE](LICENSE).

## Yazar
Sencer Yazıcı - [senceryazici@gmail.com](mailto:senceryazici@gmail.com)




<h3 align="center">TEKNOFEST Projesi</h3>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">
<img src="./assets/teknofest-project-footer.svg" width="100%" alt="teknofest-su-alti-simulatoru-dalgic — TEKNOFEST Arat Dynamics" />
<br/>
<sub><a href="https://www.teknofest.org/"><strong>TEKNOFEST</strong></a> · <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a> · <a href="#readme">↑ Başa Dön</a></sub>
</div>
<!-- /ARAT-DYNAMICS-BRAND -->

---

<p align="center">
  <em>“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”</em><br>
  <sub>— Bediüzzaman Said Nursî</sub>
</p>
