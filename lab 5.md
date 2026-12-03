# Отчет по лабораторной работе №5
**Тема:** LAG
**Выполнил:** Кочеров, Денисенко,Зеленцова. гр. №539  

## Топология

![Конечная топология сети](img/image-1.png)

## Ответы на вопросы

1. Часть интерфейсов между коммутаторами находится в состоянии err-disabled или notconnect потому, что они ещё не добавлены в EtherChannel/LAG либо на противоположной стороне не настроен совместимый режим агрегации.

2. Po1 и физические Gi0/1–Gi0/2 находятся в состоянии down / not-in-bundle, поэтому канал не готов передавать трафик
```Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port
Port-channel                
Group: 1
                Port-channels in the group:
                
Port-channel:Po1

Age of the Port-channel   = 00d:00h:08m:45s
Logical slot/port   = 2/1       Number of ports = 2
GC                  = 0x00000000      HotStandBy port = null
Port state          = Port-channel 
Protocol            =   PAGP
Port Security       = Disabled

Po1
Port-channel1 is up, line protocol is up (connected)
  Hardware is EtherChannel, address is 0001.968e.4ab1 (bia 0001.968e.4ab1)
  MTU 1500 bytes, BW 2000000 Kbit, DLY 1000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Half-duplex, 2000Mb/s
  input flow-control is off, output flow-control is off
  Members in this channel: Gig0/1 ,Gig0/2 ,
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected. ```



3. канал сформирован и готов передавать трафик

```Summary
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           -      Gig0/1(P) Gig0/2(P) 
2      Po2(SU)           LACP   Fa0/1(P) Fa0/2(P) 

Port-channel

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Gig0/1   On                 0
  0     00     Gig0/2   On                 0
Time since last port bundled:    00d:00h:28m:15s    Gig0/2
```

4. ![LACP](img/image.png)
5. Не помешает
```Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Fa0/2    Passive            0
  0     00     Fa0/1    Passive            0
Time since last port bundled:    00d:00h:03m:50s    Fa0/1
```
6. 
``` Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           -      Gig0/1(P) Gig0/2(P) 
2      Po2(SU)           LACP   Fa0/1(P) Fa0/2(P) 
3      Po3(SU)           PAgP   Fa0/3(P) Fa0/4(P)

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Fa0/3    Desirable-Sl       0
  0     00     Fa0/4    Desirable-Sl       0
```

7. interface FastEthernet0/1
 channel-group 2 mode active
!
interface FastEthernet0/2
 channel-group 2 mode active
8. interface Port-channel2
 switchport mode trunk
 switchport nonegotiate
 spanning-tree portfast trunk
 interface FastEthernet0/1
 switchport mode trunk
 switchport nonegotiate
 channel-group 2 mode active
!
interface FastEthernet0/2
 switchport mode trunk
 switchport nonegotiate
 channel-group 2 mode active
9. Возникнет неравномерная загрузка: один канал перегружен, второй простаивает.
10. dst-mac, потому кадры от разных отправителей к R1 будут распределяться по разным линкам 
