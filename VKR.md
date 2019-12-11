# Тема ВКР: Разработка средств информационной поддержки организации по реализации швейных изделий
* Объект исследований: Процессы реализации продажи продукции.

* Предмет исследований: Процессы реализации швейных изделий.

* Цель моделирования: Определение автоматизируемых функций.

* Процессы верхнего уровня:<br>
**А1** - Закупка (относится к внешней среде; поддерживается внешнему способу закупок по 44-ФЗ)<br>
**А2** - Транспортировка изделий на склад (относится к внешней среде; обеспечивает регистрацию данных о передаче продукции на склады; поддерживается внешней WMS-системой)<br>
**А3** - Реализация изделий (относится к внутренней среде; обеспечивает обслуживание клиентов и авторизацию операций; поддерживается внутренней CRM-системой)<br>
**А4** - Мониторинг и анализ продаж (относится к внутренней среде; обеспечивает получение данных для анализа продаж; поддерживается внутренней CPM-системой)<br>

**Точка зрения** - директор магазина швейной продукции<br>

# Лабораторная работа №4
Создание контекстной диаграммы и диаграммы уровня A0 c 4 блоками

![none](https://github.com/semionovaa/VKR/blob/master/1!.png) <br>  
   
Декомпозиция автоматизируемых блоков до уровня, прямо сопоставляемого с программными модулями

Ветка А0: 

![none](https://github.com/semionovaa/VKR/blob/master/2!!.png)<br>    

Ветка А1: 

![none](https://github.com/semionovaa/VKR/blob/master/%D0%97%D0%B0%D0%BA%D1%83%D0%BF%D0%BA%D0%B0!.png)  <br> 

Ветка А3: 

![none](https://github.com/semionovaa/VKR/blob/master/%D0%A0%D0%B5%D0%B0%D0%BB%20%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0.png)<br>

Ветка А4: 

![none](https://github.com/semionovaa/VKR/blob/master/%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3.png)<br>

# Лабораторная работа №5

**1.** Определение основных средств автоматизации:
* Определение конфигурации технических средств (рабочие станции, серверы, другое оборудование) - Рабочие станции (ПК), сервер.
* Определение конфигурации программных средств (одноуровневые, многоуровневые, встроенные, распределенные) - Многоуровневая.
* Определение допустимых видов хранилищ и их размещения - ПО на сервере, память на рабочих станциях.

**2.** Разработка диаграмм в RAMUS

Декомпозиция всех автоматизируемых блоков в DFD

Ветка А31:

![none](https://github.com/semionovaa/VKR/blob/master/%D0%9031.png)                           
                        
Ветка А32:

![none](https://github.com/semionovaa/VKR/blob/master/%D0%9032.png)                  
                                                                
Ветка А33:
            
![none](https://github.com/semionovaa/VKR/blob/master/%D0%9033!!.png)    

**3.** Определение типа каждого блока в DFD (экранная форма, печатная форма, модуль обработки). <br>
Определение типа каждого хранилища в DFD (файл, таблица БД, структура в памяти, внешний сервис) - БД.        
                                                 
# Лабораторная работа №6

* Завершение идентификации всех потоков:

![none](http://www.plantuml.com/plantuml/png/bLFDRjD043vtdsAL4npw1XpwKmv1_A2gY4ikhctQLUtTQhqMGe3KcXyEHLH2I710LF049agAcpREAyo-4RDPhsDMaI8kbZppVT_CV3kpaQb0gZnDI7R4-74WWvI6IP1bz2LPsmh2emCfSXvjYqH8-lIGgPYiRKefdjl8Le8G10ePnR8RUasiobskc7f1Wupsu09gNK0D4wXwfCdt-N6kRFgpVeV94KpnUpNWC7FmNeDzbAiE-6mLV5jm9KNYrHvm_GPc-WHA6C8rZ95VwVD5Fm_x_9cGQQ2Ou9Rw3QRwBTH8kO5IluSAPQOOEuEhNijw4AXOiY1XcMAXvNr7T05Zv5LOx5f_T1mtpfCzdxMgcfjiR_V-VxNfY8-bYFAmiV2diG49fnHnvO1J-myZD6XY1FGdDz-E2FCqvWtnmeoqS7_TcAbFsq2fputOoBYDKZV6OrtOdj1fDqF2Mi6lXeFFCR5jJF1TAiTgUtTUPPRp2-M7o3lHPqwoOqcVknc7A3HopqoXdWzh2kWFMAJ2UhfmKb3IMyQGURU5sTFRIxIjyWzTeC9O5wW9lqtRfLE6Fp1kpSJGfHEv9_PtuYoKxDZeD8DyWHf9bqYsbSsBZGSSPQRcNv-uvu3AwMo6eSYvOlnWDq_YhDrmKnmLgeMHDTe_ctTcw9GGqXpadLVhwytnTKFsnhoOEoH2BC44lKFfPlnZ85QpqVUNdZJgDkrlDY7_rZ4WjyNBKcvHb-NinX5Al0PjTh5UnE_H0Zfwgn5zJeWtYyNuAx0SvJym8OSiYcaQf_knpEnFo6IOn2wX3aMKaOsOHtcQ_0K0)

* [Код UML для потоков](https://github.com/semionovaa/VKR/blob/master/1%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех потоков
2. Загрузка модели и диаграммы классов в репозиторий
* Завершение идентификации всех ролей:

![none](http://www.plantuml.com/plantuml/png/VOz1IWCn58RNVQS8i-yDNDIAu4OKkkWwJjuuGvE9l6IKee9jDxhr0keDH2nKfJt3ouqSpJXqHDm4yl_V__E_WVEIV6Kqk4bHdacIHgHQEYSkeJUKwUIKR5MgFQijYN5UU8JUBf6zYCfGrqWDMb98sz8rn9RzqXT-AgGJ2J_oXZzubG0qviZBB1jDdKSJYNjUypBSrk-AtqIOyIRCmqrOyEktz9uqmMEovuL2QbDXyGNoajV_P9lm0Kfrb8qbOMuhXx7ZeSPdOSxF_1BkElWXbgWYzFH7PtFWpbM_txcdOxHx0RQPQFxU0z3Y4OWB022lHM7Gd22v-4aBIZN-63wtoi40IrKP_Ga0)

* [Код UML для ролей](https://github.com/semionovaa/VKR/blob/master/2%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0!.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех ролей
2. Загрузка модели и диаграммы классов в репозиторий
* Завершение идентификации всех модулей:

![none](http://www.plantuml.com/plantuml/png/VLFDZjCm43wldyBgVT-0mx8BPxYjX7fn4ujOIUoLxLN53nAqe1wAL757GaXSaQAgWQYbuHN6RyIqavz659I3xM---VpDZ7FblB3-Fi-OIvM-4rRaFCg4S_mLkxWMKVhScdiTtvZCM7wRA2_PnKDhpPIGwmmfI3GsblOKUiD8vR7soh_Wml4HV8OQDc4EEwX6h8dVAXsRASM_mpQyXGBs-1LXnSDxg17u1SMeOJ-rIdiYVu4oB90s-oVvoSIAYV6fe8HFgFmJ2WuRkY8imuVEnascPAlyhHKQQ_YDknhMKEAwXGgHYkDnZy0xA76jmcgiESQmg0E0VZe3pqGgNlA_HUlEwuuqe4GKlS6MF7OLt6N2YpEkZesSDRv-mAQNmHLBh96oEpGdp5kjHyRzhxw1Hf--x3jlOd56O1sMc7gWVkHz2LrVuMiYe_JinCQw7ndk5tW_vc8cQzxCWzUNb-tx663q2WPGDsl6A8DW6kifH4CP8DJb0OJD6cPH-OmThoQ8IcES9IgMF9VvH5f7XqZPA9Djm2ScTknAwXX_ipy0)
* [Код UML для модулей](https://github.com/semionovaa/VKR/blob/master/3%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B00.txt)

![none](http://www.plantuml.com/plantuml/png/LOy_JiCm5CRd-XHMzzw0eJJSW069pTWMYUp4wDaH4d-aAe0OEdL2OkC66L8r2eGpFDy88oSX31w-z_kzfyzhwnYuCjV4ggouOS1ooZMpbjwJnOPnTGscB4HYj05waMPEaiKfWBcDauqEIX0D20dpqICXySpcZ39BbxXdUCIQOeCrzjZxdNzPZawYCrcuwBtZ9xPu24Qr7F2vqan4-e5Tu3Ks4pCEHlJjAx_rJzXWZorsevAaKl71yQzu-3jyoHIxY-GDQ-p2Eywsk9gs_DvNr3zZwxVuvNUXEGaVEtbOhORolp7cs7QMZOCfnJ9JZ0t-KQu89Mac9CrbVYN1ni0pu5gEmAL6MBAMXIXp_GC0)

* [Код UML для модулей](https://github.com/semionovaa/VKR/blob/master/4%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех модулей
2. Загрузка модели и диаграммы классов в репозиторий