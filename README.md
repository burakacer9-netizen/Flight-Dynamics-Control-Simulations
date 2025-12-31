# Flight-Dynamics-Control-Simulations
MATLAB/Simulink based 3-DOF and 6-DOF flight dynamics modeling and control for stable and unstable aircarft.

# Uçuş Dinamiği Modelleme ve Kontrol Simülasyonları (Cessna 182 & F-16)

Bu depo (repository); **Cessna 182** ve **F-16** hava aracı platformları için geliştirilen 3-DOF ve 6-DOF (Serbestlik Dereceli) uçuş dinamiği modelleme, simülasyon ve kontrol çalışmalarımı içermektedir. Ayrıca geliştirilen projelerin sunumlarını içermektedir.

## 🚀 Proje Özeti

Bu çalışmada, hava araçlarının aerodinamik katsayıları ve fiziksel özellikleri referans alınarak **MATLAB & Simulink** ortamında doğrusal olmayan hareket denklemleri (Equations of Motion) modellenmiştir. Amaç, hava aracının kararlılık analizlerini gerçekleştirmek ve otopilot sistemleri için kontrolcü tasarımlarını doğrulamaktır.

## 🛠 Teknik Yetkinlikler ve Kapsam

Bu proje kapsamında aşağıdaki mühendislik çalışmaları gerçekleştirilmiştir:

### 1. Matematiksel Modelleme
*   **6-DOF Dinamik Model:** Rijit cisim dinamiği kullanılarak öteleme ve dönme hareketlerinin modellenmesi.
*   **Aerodinamik Modelleme:** Kaldırma, sürükleme ve moment katsayılarının (Cl, Cd, Cm) hücum açısı ve kontrol yüzeyi sapmalarına göre hesabı.
*   **Atmosfer ve İtki Modelleri:** ISA (Uluslararası Standart Atmosfer) modeli ve motor itki denklemlerinin entegrasyonu.

### 2. Uçuş Analizleri
*   **Trim (Denge) Analizi:** Belirli irtifa ve hız koşulları (Örn: 5000 ft, 60 m/s) için uçağı dengede tutacak kontrol yüzeyi açılarının `fsolve` ile hesaplanması.
*   **Kararlılık Analizi:** Phugoid (Uzun Periyot) ve Short-Period (Kısa Periyot) salınım modlarının incelenmesi.

### 3. Kontrol Sistemi Tasarımı
*   **PID Kontrol:** Ziegler-Nichols yöntemi kullanılarak kontrolcü katsayılarının (Kp, Ki, Kd) belirlenmesi.
*   **Otopilot Fonksiyonları:** İrtifa tutma (Altitude Hold) ve Hız sabitleme (Throttle Control) döngülerinin tasarımı.
*   **Gain Scheduling:** Farklı uçuş zarfları için kontrolcü katsayılarının optimize edilmesi.

## 📂 Depo İçeriği

Bu depoda aşağıdaki dosyaları bulabilirsiniz:

*   **📄 Proje Raporu (PDF):** `Cessna_182_Ucus_Simulasyonu_Raporu.pdf`
    *   Matematiksel modelin detaylı türetimi, Trim tablosu ve simülasyon sonuçlarının grafiksel analizini içerir.
*   **💻 Simulink Modelleri:** `Simulink_Models/` klasörü.
    *   3-DOF ve 6-DOF blok diyagramları.
*   **code MATLAB Kodları:** `Scripts/` klasörü.
    *   `main_simulation.m`: Simülasyonu başlatan ana kod.
    *   `trim_calculator.m`: Denge noktası hesaplama algoritması.
    *   `plot_results.m`: Sonuç grafiklerini çizen kodlar.

## 📊 Kullanılan Araçlar
*   **MATLAB R2023b**
*   **Simulink** (Control System Toolbox)
*   **FlightGear** (Görselleştirme Arayüzü)

---
**İletişim:** [LinkedIn Profilim](https://linkedin.com/in/burakacer)
