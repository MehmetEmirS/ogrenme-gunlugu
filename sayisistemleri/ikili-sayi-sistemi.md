# İkili (Binary) Sayı Sistemi

## Nerede karşılaştım?
Bilgisayar Mühendisliğine Giriş dersinde verilerin bilgisayar belleğinde nasıl saklandığını ve işlemcilerin mantıksal işlemleri nasıl yürüttüğünü incelerken ikili sayı sistemiyle karşılaştım.

## Ne öğrendim?
Günlük hayatta kullandığımız onluk (decimal) sistemde 0'dan 9'a kadar 10 rakam varken, ikili (binary) sayı sisteminde yalnızca 0 ve 1 rakamları kullanılır. Bilgisayarlardaki her bir bit bu iki durumdan birini temsil eder. Onluk tabandaki bir sayıyı ikilik tabana çevirmek için sayıyı sürekli 2'ye bölüp kalanları sondan başa doğru sıralarız.

## Örnek
```text
Onluk tabandaki 25 sayısını ikilik tabana çevirme:

25 / 2 = 12  -> Kalan: 1
12 / 2 = 6   -> Kalan: 0
 6 / 2 = 3   -> Kalan: 0
 3 / 2 = 1   -> Kalan: 1
 1 / 2 = 0   -> Kalan: 1

Kalanları aşağıdan yukarıya (sondan başa) yazarsak:
(25)₁₀ = (11001)₂

Sağlama: (1×16) + (1×8) + (0×4) + (0×2) + (1×1) = 16 + 8 + 1 = 25
```

## Kaynak
[GeeksforGeeks - Binary Number System](https://www.geeksforgeeks.org/binary-number-system/)
