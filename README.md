n = int(input("Mitu maja kuvada (1–9)? "))

house = [
"   ~~~~~",
"  /_____\\",
"  | []  |",
"   -----"
]

for i in range(n):
    for rida in house:
        print(rida)
    if i < n - 1:      # tühikute veerg majade vahel
        print()



k1 = [5, 4, 3, 5, 4]      # näidisandmed — siia pane omad
k2 = [4, 3, 4, 5, 5]

summa1 = 0
summa2 = 0

for h in k1:
    summa1 += h

for h in k2:
    summa2 += h

kesk1 = summa1 / len(k1)
kesk2 = summa2 / len(k2)

print("1. klassi keskmine:", kesk1)
print("2. klassi keskmine:", kesk2)



hinded = [5, 4, 3, 2, 5, 4]   # näidisandmed

min_h = hinded[0]
max_h = hinded[0]

for h in hinded:
    if h < min_h:
        min_h = h
    if h > max_h:
        max_h = h

print("Minimaalne hinne:", min_h)
print("Maksimaalne hinne:", max_h)


import random

elanikud = []
pindalad = []

for _ in range(12):
    elanikud.append(random.randint(1, 20))     # 1–20 tuhat
    pindalad.append(random.randint(10, 200))   # 10–200 km²

kokku_elanikke = 0
kokku_pindala = 0

for i in range(12):
    kokku_elanikke += elanikud[i] * 1000   # teisendame tuhanded pärisarvuks
    kokku_pindala += pindalad[i]

keskmine_tihedus = kokku_elanikke / kokku_pindala

print("Rahvastikutihedus:", round(keskmine_tihedus, 2), "in/km²")

min_x = float(input("Min x: "))
max_x = float(input("Max x: "))
samm = float(input("Samm: "))

x = min_x
while x <= max_x + 1e-9:   # ujukomavea kaitse
    y = -0.5 * x + x
    print(f"x = {x}, y = {y}")
    x += samm
