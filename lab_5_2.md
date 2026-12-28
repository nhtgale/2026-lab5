# Lab 5: LAG (EtherChannel)

**Студент:** [Зернова,Сковпень,Боброва]  
**Группа:** [439]  
**Дата:** [25.11.2026]  
**Файл Packet Tracer:** `lab_5_439_Зернова,Сковпень,Боброва.pkt`

## Цель работы

Освоить настройку статической и динамической агрегации каналов (EtherChannel) на коммутаторах Cisco 2960 и маршрутизаторе 2901 в Cisco Packet Tracer. Изучить режимы LACP и PAgP, настройку транка на агрегированном интерфейсе и алгоритмы балансировки нагрузки.

## Топология
![Топология](srin5/topologi5.jpg)
- **Устройства:** SW1, SW2, SW3 (Cisco 2960), R1 (Cisco 2901).
- **Линии связи:**
  - SW1 ↔ R1: 2×GigabitEthernet (Gi0/1–Gi0/2 ↔ Gi0/0–Gi0/1) — статический LAG.
  - SW1 ↔ SW2: 2×FastEthernet (Fa0/1–Fa0/2) — LACP.
  - SW1 ↔ SW3: 2×FastEthernet (Fa0/3–Fa0/4 ↔ Fa0/1–Fa0/2) — PAgP.

## Часть 1. Начальная конфигурация устройств

На всех устройствах (SW1, SW2, SW3, R1) выполнена базовая настройка:
```
enable
configure terminal
hostname [SW1/SW2/SW3/R1]
no ip domain-lookup
line console 0
logging synchronous
end
copy running-config startup-config
```
-Ответ на Вопрос 1: Часть интерфейсов между коммутаторами находится в состоянии блокировки из‑за работы протокола STP (Spanning Tree Protocol). Он предотвращает петли уровня 2, переводя избыточные линки в состояние blocking. После настройки EtherChannel оба линка становятся одним логическим каналом, петля исчезает, и оба линка передают трафик.

## Часть 2. Статическая агрегация (mode on) между SW1 и R1

SW1:
```
interface range gi0/1 - 2
shutdown
channel-group 1 mode on
no shutdown
end
```
R1:
```
interface port-channel 1
exit
interface range gi0/0 - 1
shutdown
channel-group 1
no shutdown
end
```
-Ответ на Вопрос 2: Агрегированный канал Po1 находится в состоянии SU (Switched, Up), порты — P (bundled). Канал формально готов передавать трафик, но без согласованной настройки на R1 возможна несогласованность: SW1 балансирует трафик, а R1 воспринимает линки как независимые. Это может привести к дублированию кадров и MAC flapping.

## Часть 3. Динамический LAG по протоколу LACP (SW1–SW2)

SW1 (active):
```
interface range fa0/1 - 2
shutdown
channel-group 2 mode active
no shutdown
end
```
SW2 (passive):
```
interface range fa0/1 - 2
shutdown
channel-group 1 mode passive
no shutdown
end
```
-Ответ на Вопрос 3: До настройки SW2 канал Po2 на SW1 находится в состоянии SD (Switched, Down), порты — I (independent). Канал не готов передавать трафик, так как LACP ожидает подтверждения от соседа.

-Ответ на Вопрос 4: В LACPDU поле Partner пустое (нули), потому что SW1 отправляет LACPDU до получения ответа от SW2. Как только SW2 настроен и начинает отвечать, в поле Partner появятся данные о партнёре.
![LACP](image-2.png)
-Ответ на Вопрос 5: Разные номера LAG на SW1 (Po2) и SW2 (Po1) не мешают работе канала. Номер Port-channel локален для устройства; согласование происходит по System ID и параметрам портов.

## Часть 4. Динамический LAG по протоколу PAgP (SW1–SW3)

SW1 (desirable):
```
interface range fa0/3 - 4
shutdown
channel-group 3 mode desirable
no shutdown
end
```
SW3 (auto):
```
interface range fa0/1 - 2
shutdown
channel-group 1 mode auto
no shutdown
end
```
-Ответ на Вопрос 6: Канал Po3 на SW1 находится в состоянии SU, порты — P, протокол — PAgP. Комбинация desirable + auto корректна и позволяет каналу подняться.

## Часть 5. Конфигурация LAG-интерфейса (транк)

Настройка транка на Port-channel2 (SW1):
```
interface port-channel 2
switchport mode trunk
switchport nonegotiate
spanning-tree portfast trunk
end
```
-Ответ на Вопрос 7: До настройки транка на Port-channel2 физические порты содержали только команды channel-group.

-Ответ на Вопрос 8: После настройки транка на Port-channel2 команды switchport mode trunk и switchport nonegotiate автоматически применились ко всем физическим портам группы (Fa0/1, Fa0/2). Это подтверждает правило: все настройки LAG выполняются на логическом интерфейсе Port-channel.

## Часть 6. Настройка балансировки нагрузки

Текущий алгоритм (по умолчанию):
```
show etherchannel load-balance
```
Вывод: Source MAC address.

-Ответ на Вопрос 9: По умолчанию используется хеш по MAC-адресу источника. При трафике от R1 (один MAC-адрес) весь трафик пойдёт по одному линку, второй будет простаивать.

Изменение алгоритма на dst-ip:
```
configure terminal
port-channel load-balance dst-ip
end
```
-Ответ на Вопрос 10: Выбран алгоритм dst-ip (по IP-адресу назначения). При трафике от R1 адрес источника постоянен, а адреса получателей разные — это позволяет равномерно распределить нагрузку по линкам. Проверка: show etherchannel load-balance → Destination IP address.

## Вывод

В ходе работы были освоены:

Настройка статического LAG (mode on) между коммутатором и маршрутизатором.
Настройка динамических LAG по протоколам LACP и PAgP.
Настройка транка на агрегированном интерфейсе с отключением DTP и включением PortFast для транка.
Изменение алгоритма балансировки нагрузки для равномерного распределения трафика.
Работа подтвердила важность огласованной настройки обеих сторон канала, преимущества динамических протоколов (LACP/PAgP) перед статическим режимом и необходимость выбора подходящего алгоритма балансировки в зависимости от характера трафика.