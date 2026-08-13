Synthea Hospital - Səhiyyə Verilənlərinin Təhlili (R)

Bu layihə **Synthea Hospital**-a aid tibbi verilənlər bazası (pasiyentlər, həkim müraciətləri və klinik müşahidələr) əsasında aparılmış kompleks analitik təhlili əks etdirir. 

Məqsəd xəstəxananın tarixi datası üzərindən pasiyent demoqrafiyasını, müraciət trendlərini, xəstəlik paylanmalarını və ehtimal olunan ölüm səbəblərini üzə çıxarmaqdır.

---

Layihənin Əsas İstiqamətləri

1. **Deskriptiv və Demoqrafik Təhlil:**
   * Pasiyentlərin yaş, cins, irq, etnik mənşə və ailə vəziyyəti üzrə paylanması.
   * Müxtəlif etnik qruplar arasında xəstəxanaya müraciət tezliyi.

2. **Müraciət və Müşahidə Trendləri:**
   * İllər üzrə tibbi müşahidələrin dinamikası (2010-cu ildən sonrakı kəskin artım tendensiyası).
   * Ən çox olunan müraciət tipləri (Ambulator, simptomatik, profilaktik və təcili yardım).
   * Ən çox aparılan laborator və vital ölçümlər (Qan təzyiqi, BKI, HbA1c, elektrolitlər).

3. **Xüsusi Klinik Analizlər:**
   * **Dərman(Narkotik) dozasının həddini aşma (Overdose):** Cins, irq və etnik mənşəyə görə paylanma.
   * **Ölüm Statistikası və Ehtimal Olunan Səbəblər:** 
     * Körpə, uşaq, yeniyetmə və gənc yaş qruplarında ölüm göstəriciləri.
     * Ölümdən əvvəlki son klinik diaqnozlar əsasında aparıcı xəstəliklərin (onkoloji, kardiovaskulyar, respirator) təhlili.

---

İstifadə Olunan Alətlər və Kitabxanalar

* **Dil:** R (`RMarkdown`)
* **Məlumatın İşlənməsi:** `dplyr`, `data.table`, `janitor`, `stringr`
* **Vizuallaşdırma:** `ggplot2`, `plotly` (interaktiv qrafiklər), `scales`, `magick`
* **Hesabatlıq və Cədvəllər:** `DT` (interaktiv datatable), `readxl`

---

 Faylların Strukturu

* `Yekun_Layihə.Rmd` — Təhlil kodlarını və vizuallaşdırmaları əhatə edən əsas RMarkdown faylı.
* `Yekun_Layihə.html` — Brauzerdə açıb interaktiv qrafiklərə və cədvəllərə baxmaq üçün hazırlanmış hesabat.
* `*.rds` — Təmizlənmiş və analizə hazır vəziyyətə gətirilmiş data faylları.

---
Synthea Hospital - Interaktiv Analitik Hesabat [(https://shohlatt.github.io/Synthea-Hospital/Yekun_Layihə.html)](https://shohlatt.github.io/Synthea-Hospital/)

Müəllif
* **Şöhlət Əliyev**
