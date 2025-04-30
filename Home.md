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
[Vaata Tinkercadi simulatsiooni](https://www.tinkercad.com/things/aLMUwFq5lLg-light-in-the-darkness-/editel?returnTo=%2Fdashboard%2Fdesigns%2Fcircuits)
![image](https://github.com/user-attachments/assets/a6461e9b-8769-4673-b6ba-91e3e3355ad4)

## 🖇️ Tinkercadi code
`
int light = 0; 

void setup() {
    // put your setup code here, to run once:
    Serial.begin(9600); //configure serial to talk to computer
    pinMode(7, OUTPUT); // configure digital pin 7 as an output
}

void loop() {
    // put your main code here, to run repeatedly:
    light = analogRead(A0); // read and save value from PR
    
    Serial.println(light); // print current light value
 
    if(light > 450) { // If it is bright...
        Serial.println("It is quite light!");
        digitalWrite(7,LOW); //turn  LED off
    }
    else if(light > 229 && light < 451) { // If it is average light...
        Serial.println("It is average light!");
       digitalWrite(7, HIGH); // turn LED on
    }
    else { // If it's dark...
        Serial.println("It is pretty dark!");
        digitalWrite(7,HIGH); // Turn  LED on
    }
    delay(1000); // don't spam the computer!
}
`

***

## 👤 Autor
### Yuna Antonenko
Projekt loodud Arduino kursuse raames (10 tundi)
