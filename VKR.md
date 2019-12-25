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

![none](https://github.com/semionovaa/VKR/blob/master/1P.png) <br>  
   
Декомпозиция автоматизируемых блоков до уровня, прямо сопоставляемого с программными модулями

Ветка А0: 

![none](https://github.com/semionovaa/VKR/blob/master/%D0%900_.png)<br>    

Ветка А1: 

![none](https://github.com/semionovaa/VKR/blob/master/%D0%901_.png)  <br> 

Ветка А3: 

![none](https://github.com/semionovaa/VKR/blob/master/%D0%903__.png)<br>

Ветка А4: 

![none](https://github.com/semionovaa/VKR/blob/master/%D0%9C%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B34.png)<br>

# Лабораторная работа №5

**1.** Определение основных средств автоматизации:
* Определение конфигурации технических средств (рабочие станции, серверы, другое оборудование) - Рабочие станции (ПК), сервер.
* Определение конфигурации программных средств (одноуровневые, многоуровневые, встроенные, распределенные) - Многоуровневая.
* Определение допустимых видов хранилищ и их размещения - ПО на сервере, память на рабочих станциях.

**2.** Разработка диаграмм в RAMUS

Декомпозиция всех автоматизируемых блоков в DFD

Ветка А31:

![none](https://github.com/semionovaa/VKR/blob/master/%D0%9031__.png)                           
                        
Ветка А32:

![none](https://github.com/semionovaa/VKR/blob/master/%D0%9032__.png)                  
                                                                
Ветка А33:
            
![none](https://github.com/semionovaa/VKR/blob/master/%D0%9033.png)    

**3.** Определение типа каждого блока в DFD (экранная форма, печатная форма, модуль обработки). <br>
Определение типа каждого хранилища в DFD (файл, таблица БД, структура в памяти, внешний сервис) - БД.        
                                                 
# Лабораторная работа №6

* Завершение идентификации всех потоков:

![none](http://www.plantuml.com/plantuml/png/bLFDRjD043vtdsAL4npw1XpwKmv1_A2gY4ikhctQLUtTQhqMGe3KcXyEHLH2I710LF049agAcpREAyo-4RDPhsDMaI8kbZppVT_CV3kpaQb0gZnDI7R4-74WWvI6IP1bz2LPsmh2emCfSXvjYqH8-lIGgPYiRKefdjl8Le8G10ePnR8RUasiobskc7f1Wupsu09gNK0D4wXwfCdt-N6kRFgpVeV94KpnUpNWC7FmNeDzbAiE-6mLV5jm9KNYrHvm_GPc-WHA6C8rZ95VwVD5Fm_x_9cGQQ2Ou9Rw3QRwBTH8kO5IluSAPQOOEuEhNijw4AXOiY1XcMAXvNr7T05Zv5LOx5f_T1mtpfCzdxMgcfjiR_V-VxNfY8-bYFAmiV2diG49fnHnvO1J-myZD6XY1FGdDz-E2FCqvWtnmeoqS7_TcAbFsq2fputOoBYDKZV6OrtOdj1fDqF2Mi6lXeFFCR5jJF1TAiTgUtTUPPRp2-M7o3lHPqwoOqcVknc7A3HopqoXdWzh2kWFMAJ2UhfmKb3IMyQGURU5sTFRIxIjyWzTeC9O5wW9lqtRfLE6Fp1kpSJGfHEv9_PtuYoKxDZeD8DyWHf9bqYsbSsBZGSSPQRcNv-uvu3AwMo6eSYvOlnWDq_YhDrmKnmLgeMHDTe_ctTcw9GGqXpadLVhwytnTKFsnhoOEoH2BC44lKFfPlnZ85QpqVUNdZJgDkrlDY7_rZ4WjyNBKcvHb-NinX5Al0PjTh5UnE_H0Zfwgn5zJeWtYyNuAx0SvJym8OSiYcaQf_knpEnFo6IOn2wX3aMKaOsOHtcQ_0K0)

* [Код UML для потоков](https://github.com/semionovaa/VKR/blob/master/1%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех потоков
2. Загрузка модели и диаграммы классов в репозиторий
* Завершение идентификации всех ролей:

![none](http://www.plantuml.com/plantuml/png/TP1BIWD148RNgLCqsUS6Bc94SEC3iiZ6JJlTSORCJ4jtZn9Ko4D4jnx0nms26Cd3Z5Uelf6Lz1WpGZO5zV_VNrHLtLYkRPR4O3fHUi4rJrWGSsFODLGQFEYSQvMbOa_5IhDM65a9bLsjrPLN6Z4X12ejfDwKRi5FsKzjPBkC6rR5LynnZfCgG64sBM-tcrrZPUA99rpWs3rGdU2KkJxcRk1wReWVAsbMBO8dMbr6GkfroWsN88u9svujmWUIY-DsYsiPgin8F-E5yBuRu0ZVtMC9FvIf51vwsxRF4Gz2Zpox0PbZd3Fo5-wE4Ztymf6xfpvVhaTrUfhYD-O44ah-9yvMRocUjNDJgvL-KpBMjmDiCjxyVnl06b_wVj4_pOl-GW08IMI9JCwaDhu98Xt4yjUmeH86wZ8LMHB_0000)

* [Код UML для ролей](https://github.com/semionovaa/VKR/blob/master/2%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0!.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех ролей
2. Загрузка модели и диаграммы классов в репозиторий
* Завершение идентификации всех модулей:

![none](http://www.plantuml.com/plantuml/png/VPFTwjem6CQF_xcAuFd_3dRWT3lUpeJXITQ6DRHD98d8FWQR2Zjmu0qCnc2d0n4xIvtr5jxSqLwRrbfMXaZCxtbyV3_iq5YcxJnDY8c5d37DKXeap1ZwdZoCM12_qMekmx5AbAQJI5XE7fvghHQUZ1Aqe57faEjxz97ubEVI2lkMCaC7y0rAEBWLd20Va5gV21cgXTT_GU4-mGxE-DgvBNLhA17yWTsWTh_KGbfl_WwP-uAsPO-vTeyJmHlxpqQTIhZWfnBsaE5PG8uaftWz8_WC6PwvsqubHGqhlGAtR4junMBsZluRMjuAEFaCo90UiPq2tySsuCKiOPRrL5LDPrdNzHiETp7O8aNvWjdOiLirMS-K-Lz_dOpswvjsd2faFG5xju53PVrAsnPkSuKV4G_YtZLCfLktGQXaK5GR8VKVuSc7nyTcwHtcLqk8rppp2-oWQlmTukVPGTUnT81lb93gHppoJH1A8X5oclBqDTV6NmAXWuGtWerKQCYGon2Vahy0)
* [Код UML для модулей](https://github.com/semionovaa/VKR/blob/master/3%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B00%3D.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех модулей
2. Загрузка модели и диаграммы классов в репозиторий

# Расчёт эффекта от проекта

Данная информационная система позволяет возможность без посредников в виде сотрудников магазина купить товар в магазине швейных изделий.

Рассмотрим одну неделю - 6 рабочих дней. 
* Без системы: чтобы сотруднику проверить и внести данные о клиенте, непосредственно находясь в магазине и имея личный контакт с покупателем, также произвести оформление заказа потребуется в среднем 21 минут. Чтобы сотрудник провел оплату потребуется 5 и более минуты. В день, примерно, магазин посещают 10 человек. 21 * 5 * 10 = 1050 минут в день на работу с клиентом уходит у сотрудника. 17,5 часа * 10 = 10,5 часов в неделю.<br>
это фигня

* С системой: благодаря отсутствию посредника время подбора товара и процесса оформления (регистрации на сайте) будет составлять уже не 21 минуты, а 2. Это позволяет сотруднику магазина не весь день отвечать на звонки и производить запись, а также выполнять другие должностные обязанности. Проведем повторные расчеты: 30 * 2 = 60 минут в день. 1 * 365 = 365 часов становится свободно у сотрудника на выполнение иных обязанностей. То есть повышается производительность работы.

Вывод: тем самым экономия времени составляет 1800 минут в месяц, что позволяет: сократить нагрузку на персонал и увеличить производительность персонала. Более того, снижается вероятность появления ошибок посредством человеческого фактора.

Расчет не выровненных функциональных точек<br>
![none](https://github.com/semionovaa/VKR/blob/master/1-%D0%A0%D0%B0%D1%81%D1%87%D1%91%D1%82.png)<br>
Расчеты, выполненные методом FPA IFPUG на основании данных функциональной модели, позволяют оценить сложность требуемых для создания информационной системы программных средств в 58 выровненных функциональных точек (DFP), а объем программного кода на языках программирования высокого уровня – в 2697 строк кода.<br>
![none](https://github.com/semionovaa/VKR/blob/master/2019-12-25_11-50-40.png)<br>
Расчеты, выполненные методом COCOMO II, позволяют оценить общие трудозатраты проекта разработки программных средств в 9 человеко-месяца, а ожидаемую продолжительность проекта – в 6 месяцев. Решением этого ограничения является то, что проект находится в разработке с октября этого года, а значит будет выполнен вовремя.<br>
![none](https://github.com/semionovaa/VKR/blob/master/2019-12-25_11-51-14.png)<br>

Вывод: Проектируемая система поможет ускорить и улучшить процесс составления отчетности от использования автоматизированных средст

* Курсовой проект [СКАЧАТЬ](https://github.com/semionovaa/VKR/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87_%D0%A1%D0%B5%D0%BC%D0%B8%D0%BE%D0%BD%D0%BE%D0%B2%D0%B0_.docx)
