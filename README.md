# Seasonal Patterns and Cancellation Analysis in Hotel Booking Data

## 1. Layihənin Məqsədi və Metodologiya
Bu layihədə məqsəd otel rezervasiya datalarını analiz edərək mövsümlülük trendlərini, otel növlərinə (City vs Resort Hotel) görə tələbatı və rezervasiyaların ləğvolunma (cancellation) səbəblərini ortaya çıxarmaqdır.

Analiz zamanı aşağıdakı data təmizləmə və hazırlıq addımları atılmışdır:
* **Boş dəyərlərin təmizlənməsi:** `country` sütunundakı boş dəyərlər `"Unknown"`, `agent` və `company` sütunundakı boş dəyərlər isə `0` ilə əvəzlənmişdir.
* **Tarix Sütununun Yaradılması:** `arrival_date_year`, `arrival_date_month` və `arrival_date_day_of_month` sütunları birləşdirilərək vahid `arrival_date` datetime formatına gətirilmişdir.
* **Hesablamalar:** Aylar və otel tipləri üzrə pivot cədvəllər qurulmuş, ləğv nisbətləri (cancellation rate) və orta gözləmə müddəti (`lead_time`) hesablanmışdır.
* **Texniki Alətlər:** Analiz və vizuallaşdırma Python dilində `pandas`, `matplotlib` və `seaborn` kitabxanalarından istifadə edilərək Jupyter Notebook üzərində icra olunmuşdur.

## 2. Biznes İnsaytları və Revenue Management Tövsiyələri

### İnsayt 1: Ləğvetmə Dərəcəsi Və Otel Tipləri
City Hotel-də ləğvetmə nisbəti (~41.7%) Resort Hotel-ə (~27.8%) nəzərən xeyli yüksəkdir. City Hotel-də ləğvlər xüsusilə yaz aylarında (aprel–iyun, ~44–46%) pik həddə çatır. City Hotel üçün "Overbooking" (həddindən artıq rezervasiya götürmə) strategiyasını daha aktiv idarə etmək lazımdır.

### İnsayt 2: Öncədən Rezervasiya Müddəti (`lead_time`) Riski
Ləğv edilən rezervasiyaların orta gözləmə müddəti (~144 gün) edilməyənlərdən (~80 gün) demək olar ki iki dəfə çoxdur. Uzun müddətli öncədən edilən rezervasiyalarda depozit tələb olunmalıdır.

*Qeyd: datada "Non Refund" depozitli rezervasiyaların ~99%-i ləğv olunub. Bu rezervasiyaların əksəriyyəti Portuqaliyadan və Groups seqmentindən gəlir, yəni ehtimal ki, agentliklərin qrup blok rezervasiyalarıdır. Ona görə bu qrup ayrıca araşdırılmalıdır.*

### İnsayt 3: Coğrafi Risk Zonaları (Top Ölkələr)
Ən çox rezervasiya edən ölkələr arasında Portuqaliya (PRT) üzrə ləğvetmə dərəcəsi 50%-dən yuxarıdır. Yerli bazardan gələn rezervasiyalar üçün depozit tələb etmək və ya öncədən ödəniş şərtlərini sərtləşdirmək tövsiyə olunur.

### İnsayt 4: Bölüştürmə Kanalları (Online TA və Market Segments)
Rezervasiyaların 47.3%-i Online TA (Onlayn Səyahət Agentlikləri) üzərindən gəlir və bu, ən böyük kanaldır (ləğv nisbəti ~36.7%). Ən yüksək ləğv nisbəti isə Groups seqmentindədir (~61%). Birbaşa (Direct) və Korporativ (Corporate) rezervasiyalarda isə ləğv nisbəti daha aşağıdır. Direct rezervasiyaları artırmaq üçün xüsusi endirim və ya bonuslar təklif edilməlidir.
