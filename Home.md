# Zigbee координатор стик V4.1 релиз платы от [DIY&Zi](https://t.me/Novgorod_DIYZi)

![stick V4.1](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/v4.jpg)

Стик V4 разработал уважаемый [Egony](https://t.me/Egony). Вся документация опубликована на его [Github](https://github.com/egony/cc2652p_cc1352p_RF-STAR/)

Моя версия стика V4.1, является одной из многочисленных реализаций его разработки.

Мой релиз ничем не хуже и не лучше версии V4 от Egony, просто я сделал свой.

![PCB](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/PCB.jpg)

В моем релизе могут устанавливаются два типа модулей:

1. модуль RF-BM-2652P2 с чипом CC2652P1 (для данного чипа релизы прошивок координатора выпускаются с 11/2021 и их не один десяток)
2. модуль RF-BM-2652P4 с чипом CC2652P7 (для данного чипа релизы прошивок координатора выпускаются с 05/2023 и их всего 3 пока)

Разница между чипами в таблицах ниже выделена, CC2652P7 более современный чип с перспективной возможностью поддержки Thread-Matter  протокола. К сожалению, на сегодняшний день в "природе/продаже" существует не более 10 устройств, которые поддерживают данный протокол, и никто не знает, когда начнутся массово производится устройства для него. Решать Вам, какой из модулей Вам больше нравится и с каким Вам строить свой умный дом.

![modules](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/p2_p7.jpg)

## Установка стика и настройка в zigbee2mqtt

Стик V4 подключается через любой USB удлинитель длинной не менее 30 см. в порт USB2.0 вашего ПК на котором установлено ПО Вашего умного дома типа *Home Assistant ([Zigbee2mqtt](https://www.zigbee2mqtt.io/guide/adapters/zstack.html)), Home Assistant ([ZHA](https://www.home-assistant.io/integrations/zha/)), [HOMEd](https://wiki.homed.dev/page/HOMEd) или аналогичные.*

> [!NOTE]
> Питается стик от usb порта *DC 5v USB-A* (потребление не более 300мА)

Установка и настройка Zigbee2mqtt описаны подробно у разработчика на его сайте [zigbee2mqtt.io](https://www.zigbee2mqtt.io/guide/installation/)

![z2m](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/z2m.jpg)

после установки Zigbee2mqtt в его веб потребуется прописать настройки как на скрине выше

## Замена или обновление Firmware в стике

Заменить или обновить прошивку можно с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases) и при подключении к компьютеру может потребоваться установить драйвер [***uart CH340***](https://www.wch-ic.com/downloads/CH341SER_EXE.html)

В стике реализована схема auto BSL, что дает возможность менять прошивку через порт USB без программатора, разборки корпуса и нажатия кнопок.

Актуальные версии прошивок:

* прошивки от разработчика Zigbee2mqtt  [***Koenkk***](https://github.com/Koenkk) размещены у него на [***Github***](https://github.com/Koenkk/Z-Stack-firmware/releases)
  1. релиз для модуля RFStar с чипом CC2652P1 называется [***CC1352P2_CC2652P_launchpad_*.zip***](https://github.com/Koenkk/Z-Stack-firmware/releases/download/Z-Stack_3.x.0_coordinator_20250321/CC1352P2_CC2652P_launchpad_coordinator_20250321.zip)
  2. релиз для модуля RFStar с чипом CC2652P7 называется [***cc1352P7_coordinator_*.zip***](https://github.com/Koenkk/Z-Stack-firmware/releases/download/Z-Stack_3.x.0_coordinator_20250321/CC1352P7_coordinator_20250321.zip)
  3. релиз для модуля Ebyte E72 называется [***CC1352P2_CC2652P_other_*.zip***](https://github.com/Koenkk/Z-Stack-firmware/releases/download/Z-Stack_3.x.0_coordinator_20250321/CC1352P2_CC2652P_other_coordinator_20250321.zip)
* прошивки от разработчика Egony находятся на его Github
  1. релиз для модуля RFStar с чипом CC2652P1 [***модуль RFS***](https://github.com/egony/cc2652p_cc1352p_RF-STAR/tree/main/firmware)
  2. релиз для модуля Ebyte E72 [***модуль E72***](https://github.com/egony/cc2652p_E72-2G4M20S1E/tree/master/firmware)

> [!CAUTION]
> при прошивке стика в нем стирается память NVRAM, в которой находится настроечные данные о созданной этим координатором сети и подключенных к нему устройствах! Если требуется сохранить эти данные, то делаем предварительно BACKUP NVRAM  с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases).

![ZGW_NVRAM](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/ZGW_NVRAM.jpg)

цепочка действий при очистке NVRAM стика V4

> [!WARNING]
> перед прошивкой стика обязательно требуется определить, какой установлен модуль Zigbee на плате! Внимательно посмотрите какой из этих трех модулей установлен в Ваш стик и выберите соответствующую прошивку.

![chips](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/chips.jpg)

![ZGW_RFS_P2](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/ZGW_RFS_P2.jpg)
![ZGW_RFS_P4](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/ZGW_RFS_P4.jpg)
![ZGW_EBYTE_E72](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/ZGW_EBYTE_E72.jpg)

примеры цепочки действий для прошивки модуля RF-BM-2652P2/RF-BM-2652P4/E72-2G4M20S1E

## Как сделать из стика ROUTER

![router](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/router.jpg)

> [!TIP]
> для питания стика в режиме роутера требуется любой блок питания/зарядка с USB2.0 с выдающий только напряжением DC 5v и током до 2А.

При смене штатной прошивки координатора в данном стике на прошивку роутера его можно будет использовать для расширения покрытия вашей сети Zigbee. (прошивки роутера можно найти [***здесь***](https://github.com/Koenkk/Z-Stack-firmware/tree/master/router/Z-Stack_3.x.0/bin))

![ZGW_RFS_P2_ROUTER](https://github.com/DIYZi/RFS_CC2652_V4/blob/main/images/ZGW_RFS_P2_ROUTER.jpg)

пример цепочки действий для прошивки стика V4 с модулем RF-BM-2652P2 в ROUTER

## Видео обзоры по теме стиков и работы с ними

> [!TIP]
> Настоятельно не рекомендую следовать пошагово этим обзорам, они устаревают за 1-2 недели! Буквально с выходом нового релиза/обновления вносятся глобальные изменения в конфигурации и способы настроек. Поэтому я рекомендую включать голову и читать только актуальную документацию к соответствующему софту, а ссылки на видео я даю исключительно для общего ознакомления с использованием и понимания принципов настройки Zigbee оборудования.

* [Home Assistant - Mosquitto broker, Zigbee2mqtt, MQTT - октябрь 2023](https://www.youtube.com/watch?v=fEu_V1pkjGo&pp)
* [Первичная настройка Zigbee стика и zigbee2mqtt под Mac OS и Linux](https://www.youtube.com/watch?v=gq06xuLpd3Q&t)
* [Какой Zigbee стик выбрать вместо CC2531 - CC2538 или СС2652 ?](https://www.youtube.com/watch?v=AIkj3gRJI4E&pp)
* [Сколько устройств можно подключить на Zigbee стик RF-Star CC2652P в zigbee2mqtt](https://www.youtube.com/watch?v=vhDZYdSpEH4&pp)
* [ZigStar GW Multitool - приложение для прошивки и очистки NVRAM Zigbee стиков CC2538+СС2592 и CC2652](https://www.youtube.com/watch?v=o8u1tMEa9lA&pp)

## Вся техническая документация

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_CC2652_V4/tree/main/files) <sup>**- Gerber/BOM/Schematic для всех кто желает самостоятельно изготовить этот устройство**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/v4_stick_rf-bm-2652p2) <sup>**- Full open source project on EasyEDA**</sup>

## Где обсудить и купить

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить DIY Zigbee устройства**</sup>

[**Вернутся в начало**](https://github.com/DIYZi/RFS_CC2652_V4/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!

