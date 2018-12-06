setti inn alla routera og switch setti inn serial ljósleiðara og internet og tengdi fiber og serial á milli routera 
TENGINGAR

Varða-Main er G9/0 - G9/0 hjá Skólavarða- internal

Skólavarða- internal er G8/0 - G9/0 Hjá skólavarða-Edge

skólavarða-Edge G9/1 - G8/0 á fake internetinu

er svo tengdur með 2 serial portum S7/0 - s7/0

og s6/0 - s8/0 á Hafnarfjordur-edge

svo tengdur s5/0 - s8/0

og s4/0 - s7/0 á Héteigsvegur-edge

Varða-Main(G0/1) - (g0/1) Varda-Distribution

Varda-Dist (Fa0/2) -(Fa0/3) Varda-3. hæð

Varda-Dist (Fa0/1) -(Fa0/4) Varda-2. hæð

Varda-Dist (Fa0/3) -(Fa0/3) Varda-1. hæð

Varda-3. hæð(Fa0/1)-(g0/1) stofa301

Varda-3. hæð(Fa0/2)-(g0/1)stofa 302

Varda-1. hæð(Fa0/1)-(g0/1)stofa 101

Varda-1. hæð(Fa0/2)-(g0/1)stofa 102

Varda-2. hæð(Fa0/1)-(g0/1)stofa 201

Varda-2. hæð(Fa0/3)-(g0/1)stofa 202

Varda-2. hæð(Fa0/2)-(fa0/1)starfsmenn

Hafnafjordur-Edge (G9/0) - (G0/1) hafnafjordur-main

hafnafjordur-main(Fa0/1)-(g0/1) hfj-Tölvustofa1

hafnafjordur-main(Fa0/2)-(g0/1) hfj-Tölvustofa2

hafnafjordur-main(Fa0/3)-(g0/1) hfj-Tölvustofa3

hafnafjordur-main(Fa0/4)-(g0/1) hfj-Skrifstofa

átegisvegur-edge (G9/0)-(G0/1) Háteigisvegur-main

Háteigisvegur-main(Fa0/1)-(g0/1) ht- Tölvustofa1

Háteigisvegur-main(Fa0/2)-(g0/1) ht- Tölvustofa1

Háteigisvegur-main(Fa0/3)-(g0/1) ht- Tölvustofa1

Háteigisvegur-main(Fa0/4)-(g0/1) ht-Skrifstofa

Skólavarda-internal(G7/0)-(G0/1)Skólavarda-Skrifstofa

Skólavarda-internal(G6/0)-(G0/4)Skólavarda-Servers

V1PC1(FA0)-(FA0/2)stofa101

V1PC2(FA0)-(FA0/13)stofa101

V1PC3(FA0)-(FA0/2)stofa102

V1PC4(FA0)-(FA0/13)stofa102

V3PC1(FA0)-(FA0/2)stofa301

V3PC2(FA0)-(FA0/13)stofa301

V3PC3(FA0)-(FA0/2)stofa302

V3PC4(FA0)-(FA0/13)stofa302

2PC1(FA0)-(FA0/2)stofa201

V2PC2(FA0)-(FA0/13)stofa201

V2PC3(FA0)-(FA0/2)stofa202

V2PC4(FA0)-(FA0/13)stofa202

V2STAR(FA0)-(FA0/2)starfsmenn

HFJPC1(fa0)-(fa0/2)Tölvustofa1

HFJPC2(fa0)-(fa0/13)Tölvustofa1

HFJPC3(fa0)-(fa0/2)Tölvustofa2

HFJPC4(fa0)-(fa0/13)Tölvustofa2

HFJPC5(fa0)-(fa0/2)Tölvustofa3

HFJPC6(fa0)-(fa0/13)Tölvustofa3

HFJSKR(fa0)-(fa0/2)Skrifstofa

HTPC1(fa0)-(fa0/2)Tölvustofa1

HTPC2(fa0)-(fa0/13)Tölvustofa1

HTPC3(fa0)-(fa0/2)Tölvustofa2

HTPC4(fa0)-(fa0/13)Tölvustofa2

HTPC5(fa0)-(fa0/2)Tölvustofa3

HTPC6(fa0)-(fa0/13)Tölvustofa3

HTSKR(FA0)-(fa0/2)Skrifstofa

VSKR(FA0)-(FA0/1)Skólavarda-Skrifstofa

VSER(FA0)-(FA0/1)Skólavarda-Servers


IP TALAN

192.168.0.0

MANEGEMENT

192.168.199.0/24

N1.192.168.199.0/26 => 26 netbitar => 6 hostbitar

N2.192.168.199.64/26

N3.192.168.199.128/26

N4.192.168.199.192/26

192.168.199.0/24
 
STARFSMANNA VLAN

10.10.0.0/24

N1 10.10.1.2 255.255.255.0 10.10.1.1 (starfsmenn) 192.168.199.1 mask 255.255.255.0

N2 10.10.2.2 255.255.255 0 10.10.2.1 (skolavarda) 10.10.2.1 mask 255.255.255.0

N3 10.10.3.2 255.255.255 0 10.10.3.1 (hateigs) 192.168.199.129 mask 255.255.255.0

N4 10.10.4.2 255.255.255.0 10.10.4.1 (hfj) 192.168.199.65 mask 255.255.255.0

2N = fjoldi neta

2N = 4 => 2 bitar


VLAN
s
vlan skólastofur

vlan 699 ip 192.168.199.2 mask 255.255.255.192 default gateway .1

601 --- stofa 101(V601) port 1 - 12 - 192.168.1.0/24 .1  g8/0.601

607 --- stofa 101(V607) port 13 - 24 - 192.168.2.0/24 .1  g8/0.607

602 --- stofa 102(V602) port 1 - 12 .3  - 192.168.3.0/24 .1 g8/0.602

608 --- stofa 102(V608) port 13 - 24  - 192.168.4.0/24 .1 g8/0.608

603 --- stofa 201(V603) port 1 - 12 .4  - 192.168.5.0/24 .1 g8/0.603

609 --- stofa 201(V609) port 13 - 24  - 192.168.6.0/24 .1 g8/0.609

604 --- stofa 202(V604) port 1 - 12 .5  - 192.168.7.0/24 .1 g8/0.604

610 --- stofa 202(V610) port 13 - 24  - 192.168.8.0/24 .1 g8/0.610

605 --- stofa 301(V605) port 1 - 12 .6  - 192.168.9.0/24 .1 g8/0.605

611 --- stofa 301(V611) port 13 - 24  - 192.168.10.0/24 .1 g8/0.611

606 --- stofa 302(V606) port 1 - 12 .7  - 192.168.11.0/24 .1 g8/0.606

612 --- stofa 302(V612) port 13 - 24  - 192.168.12.0/24 .1 g8/0.612


vlan 799 ip 192.168.199.66 mask 255.255.255.192 default gateway .65

701 --- hfj-Tölvustofa1(HF701) port 1 - 12 - 192.168.64.0/24 .1 g9/0.701

702 --- hfj-Tölvustofa1(HF702)port 13 - 24 - 192.168.65.0/24 .1 g9/0.702

703 --- hfj-Tölvustofa2(HF703)port 1 - 12 .67- 192.168.66.0/24 .1 g9/0.703

704 --- hfj-Tölvustofa2(HF704)port 13 - 24- 192.168.67.0/24 .1 g9/0.704

705 --- hfj-Tölvustofa3(HF705)port 1 - 12 .68- 192.168.68.0/24 .1 g9/0.705

706 --- hfj-Tölvustofa3(HF706)port 13 - 24- 192.168.69.0/24 .1 g9/0.706


vlan 899 ip 192.168.199.130 mask 255.255.255.192 default gateway .129

801 --- Ht -Tölvustofa1(HT801)port 1 - 12 - 192.168.128.0/24 .1 g9/0.801

802 --- Ht -Tölvustofa1(HT802)port 13 - 24- 192.168.129.0/24 .1 g9/0.802

803 --- Ht -Tölvustofa2(HT803)port 1 - 12 . 131- 192.168.130.0/24 .1 g9/0.803

804 --- Ht -Tölvustofa2(HT804)port 13 - 24- 192.168.131.0/24 .1 g9/0.804

805 --- Ht -Tölvustofa3(HT805)port 1 - 12 .132- 192.168.132.0/24 .1 g9/0.805

806 --- Ht -Tölvustofa3(HT806)port 13 - 24- 192.168.133.0/24 .1 g9/0.806


ROUTERAR

172.16.0.0

varða main port g9/0 fær 172.16.1.1 255.255.255.252

skolavarda internal g9/0 fær 172.16.1.2 255.255.255.252

skolavarda internal g8/0fær 172.16.2.1 255.255.255.252

skolavarda-edge g9/0 fær 172.16.2.2 255.255.255.252

skolavarda-edge s4/0 fær 172.16.3.1 255.255.255.252

skolavarda-edge s5/0 fær 172.16.4.1 255.255.255.252

skolavarda-edge s6/0 fær 172.16.5.1 255.255.255.252

skolavarda-edge s7/0 fær 172.16.6.1 255.255.255.252

skolavarda-edge g9/1 fær 172.16.7.1 255.255.255.252

skolavarda-internal g7/0 fær 172.16.8.1 255.255.255.252

skolavarda-internal g6/0 fær 172.16.9.1 255.255.255.252

hafnafjordur-edge s7/0 fær 172.16.6.2 255.255.255.252

hafnafjordur-edge s8/0 fær 172.16.5.2 255.255.255.252

hateigsvegur-edge s8/0 fær 172.16.4.2 255.255.255.252

hateigsvegur-edge s7/0 fær 172.16.3.2 255.255.255.252


---------------------------                         
29.11.2018
---------------------------
setti inn vlön fyrir allt og trunkaði hjá öllum ip tölurnar eru skráðar hjá vlönunum og gateway og maski 
gerði allt nema starfsmanna ip tölur og á main er búin að útvega portum fyrir alla og nánari upplýsingar eru fyrir ofan
um tengingar og vlön.
----------------------------
3.12.2018
----------------------------
allir trunkar eru komnir og starfsmanna vlan og allt er komið er búin að gera öll subinterfacein fyrir
allar stofurnar ip tölurnar eru lika komnar a routerana og eg  buin að trunka fyrir þa a switchunum.
á eftir að setja ip tölur á vlön 699,799,899
----------------------------
6.12.2018
----------------------------
Ég er búin að gera ip tölur fyrir allt 699,799,899 (þetta eru subinterface og eru með gateway tölurnar
fyrir sín skipti sem er merkt fyrir ofan í VLAN dálkunum). gerði lika 1p tölur a routeera svo allar linur
eru grænar
