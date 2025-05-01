# Valgus pimeduses (Arduino + Tinkercad)

## 💠 Projekti kirjeldus
See projekt kirjeldab, kuidas kasutada fototakistiandurit LED-i valgustamiseks. See on valguse tuvastamiseks väga kasulik.
Selles projektis kustub LED valguse olemasolul ja öösel süttib LED automaatselt.

## 🛠 Kasutatud komponendid

• Arduino Uno R3

• LED

• Takisti

• Ühendjuhtmed

• Fototakistiandur

## 🔌 Ühendusskeem
### Fototakisti (LDR):
Üks tihvt on ühendatud 5 V-ga (punase juhtme kaudu).

### Teine väljund on ühendatud:
Analoogsisend A0 Arduinol (sinine juhe).
Samuti läbi takisti (10 kΩ) GND-sse (must juhe).
See jagab pinge ja Arduino mõõdab seda A0-s.

### Valgusdiood (LED):
Anood (pikk ots) on ühendatud digitaalse klemmiga D9 takisti (~220 oomi) kaudu
Katood (lühike ots) GND-ga (must juhe).

### Arduino:
5V toide ja GND on plaadiga ühendatud.
Kasutusel on tihvtid A0 ja D9.


## 🔧 Tinkercadi simulatsioon
[Vaata Tinkercadi simulatsiooni](https://www.tinkercad.com/things/aLMUwFq5lLg-light-in-the-darkness-/editel?returnTo=%2Fdashboard%2Fdesigns%2Fcircuits&sharecode=15d0xNPKGqOJUbtGw3evuaVV89mL0YSlxjM9cejfkfI)
![image](https://github.com/user-attachments/assets/a6461e9b-8769-4673-b6ba-91e3e3355ad4)

## 🖇️ Tinkercadi code

[valgus-pimeduses.ino.](https://github.com/user-attachments/files/19981695/valgus-pimeduses.ino.txt)



***

## 👤 Autor
### Yuna Antonenko
Projekt loodud Arduino kursuse raames (10 tundi)
