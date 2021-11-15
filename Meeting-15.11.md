- Betreuer zum Github repo hinzugefuegt.

- Alle haben RFDN gelesen und das repo angeschaut.
- Versuch auf dem Server zu builden: Docker ging nicht. Jetzt verwenden wir enroot, wir verwenden das template

- early exit: schwierig für non classification / eisr, vllt psnr als Entscheidung
	- guter speedup fuer embedded devices
	- alle damit zufieden
	- Konflikt mit kndolwdge destillation

- erstmal Ergebnisse reproduzieren

- overparametrization: name missleading: bedeuted disablen von residual connections
- repvgg: doppelte residual connections mit 1x1x conv, dann in inference 1x1 conv in die 3x3x conv mergen
- kann hoffentlich leicht auf RFDN angewendet werden

=> 1. Server ans laufen bekommen, 2. RFDN ans laufen bekommen, 3. Overparametrization ausprobieren