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

![none](https://github.com/semionovaa/VKR/blob/master/%D0%A0%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F%20%D0%A2%D0%BE%D1%80%D0%BE%D0%B2%D0%B0.png)<br>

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
            
![none](https://github.com/semionovaa/VKR/blob/master/%D0%9033!!!!!!!.png)    

**3.** Определение типа каждого блока в DFD (экранная форма, печатная форма, модуль обработки). <br>
Определение типа каждого хранилища в DFD (файл, таблица БД, структура в памяти, внешний сервис) - БД.        
                                                 
# Лабораторная работа №6

* Завершение идентификации всех потоков:

![none](http://www.plantuml.com/plantuml/png/bLFDRjD043vtdsAL4npw1XpwKmv1_A2gY4ikhctQLUtTQhqMGe3KcXyEHLH2I710LF049agAcpREAyo-4RDPhsDMaI8kbZppVT_CV3kpaQb0gZnDI7R4-74WWvI6IP1bz2LPsmh2emCfSXvjYqH8-lIGgPYiRKefdjl8Le8G10ePnR8RUasiobskc7f1Wupsu09gNK0D4wXwfCdt-N6kRFgpVeV94KpnUpNWC7FmNeDzbAiE-6mLV5jm9KNYrHvm_GPc-WHA6C8rZ95VwVD5Fm_x_9cGQQ2Ou9Rw3QRwBTH8kO5IluSAPQOOEuEhNijw4AXOiY1XcMAXvNr7T05Zv5LOx5f_T1mtpfCzdxMgcfjiR_V-VxNfY8-bYFAmiV2diG49fnHnvO1J-myZD6XY1FGdDz-E2FCqvWtnmeoqS7_TcAbFsq2fputOoBYDKZV6OrtOdj1fDqF2Mi6lXeFFCR5jJF1TAiTgUtTUPPRp2-M7o3lHPqwoOqcVknc7A3HopqoXdWzh2kWFMAJ2UhfmKb3IMyQGURU5sTFRIxIjyWzTeC9O5wW9lqtRfLE6Fp1kpSJGfHEv9_PtuYoKxDZeD8DyWHf9bqYsbSsBZGSSPQRcNv-uvu3AwMo6eSYvOlnWDq_YhDrmKnmLgeMHDTe_ctTcw9GGqXpadLVhwytnTKFsnhoOEoH2BC44lKFfPlnZ85QpqVUNdZJgDkrlDY7_rZ4WjyNBKcvHb-NinX5Al0PjTh5UnE_H0Zfwgn5zJeWtYyNuAx0SvJym8OSiYcaQf_knpEnFo6IOn2wX3aMKaOsOHtcQ_0K0)

* [Код UML для потоков](https://github.com/semionovaa/VKR/blob/master/1%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех потоков
2. Загрузка модели и диаграммы классов в репозиторий
* Завершение идентификации всех ролей:

![none](http://www.plantuml.com/plantuml/png/XPBDRXCn58NNzLECikyRiEYFaEW2KIcBRhenCqvdbB4ziZr54I3rXu8GY1VWf_060He8IJEymlKRSKPE1eigP3FIt7FkvtDzlMCTDwwM9RF3GbNSS9ca9RSsUSgszdWwF36wLjc-BhL9ZlB22RQrQun-4Yfx9ImmQfC94vUUiq2vhrpXHWctIOy-KqDpclROKZiKkYf5qDxxTtG3RIazv6dELM6b3V87clWh6jE2flIJRlsR3j9tV33eZwmJCbY_KECl_9c_1A-rp_vI3zH06ybTeLM_hYfjd8qxF_aBz4neVgpGj_0lG3gZMnhxb_XlG5lW-mlgRshWX1VwZ_Y4GwDF2rn505u3S0xecBxvrssKBlK3mRD7WoDkHAvhAuBz8qvw1VFSlmt9UzsCseYX49KmtNN0CQ4Rd8uC7VP0dGe5ysXVAsTq6KzttMRsvpHj8w4NSnqh_CzeZZDRPGR7TsfGlKIEIHjybM0tJNMDLQgJZKZwYlOhW308geYt3isMZ-FUi-tjrME8Q_4hO2mOWX0lFHQw-sTHQolyP_MCnRJW_dSzTotnJXXRIm_UDMlPr7RdqXdBCLmYXNmiZ0q_QM7IKgm4b-lCiXsXibgMVm00)

* [Код UML для ролей](https://github.com/semionovaa/VKR/blob/master/2%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех ролей
2. Загрузка модели и диаграммы классов в репозиторий
* Завершение идентификации всех модулей:

![none](http://www.plantuml.com/plantuml/png/VP9DJy8m6CVFz5CqtFa67X3qh3SImwLkZInqBMbBY2yc2jumuGjuz6go4905P7o5fz_81xe1YyGiIzlV_-b_pylgnZ9j-x4WfXl97jCife5Wnj17Kccme7kdLL-6JIMKfgrEP3cfd6kj1fuq18PWeD8XryVecNYNIsaZUq-PeLNuW0ncRWGhIAiarrkH3DN0wr-mT2-Gm1gVn4seUuCCmGya-_2cYBYqFlopKDiIDhZBO0fpN9UG8aaf7jS8Nc6EQ-ecRKbHmuzlWHkYQsvwmxhiWVurpVO9hBm7p94kCCCblek3mLLFCCjEPBKhU9ZdzGsp8niiaQAyGU_43TseyBfGvh_wIXw7w-FY-hLM8JjXC7LZcEr2t-cX1EmhoITqzbIh5TCWn6yyz3q_HhvZ9U9RK4BRIah0vqP89mevZNbyoxNnXo3IWU25O3igDAJEPOZ_vIy0)
* [Код UML для модулей](https://github.com/semionovaa/VKR/blob/master/3%20%D0%BA%D0%B0%D1%80%D1%82%D0%B8%D0%BD%D0%BA%D0%B0.txt)

1. Построение ERD (диаграммы классов без атрибутов) для всех модулей
2. Загрузка модели и диаграммы классов в репозиторий