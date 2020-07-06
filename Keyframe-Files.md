**Aufbau der Motionnet Dateien (.mef)**  

Die erste Zeile muss ein *nao* enthalten.   
  
Anschließend gibt es drei Blöcke, wobei im ersten die Gelenke aufgelistet sind, die während dieser Motion angesprochen werden.   
  
Der zweite Block enthält die Keyframes, wobei jede Zeile genau einem Keyframe entspricht. Dabei werden die ersten drei Zahlen ignoriert (dabei ist die erste Zahl die Nummer des Keyframes, die anderen beiden sind zur Visualisierung). Die dann folgenden Zahlen entsprechen den Stellungen der  Gelenke (in der Reihenfolge) aus dem ersten Block.   
  
Der dritte Block enthält die Transition, wobei die ersten beiden Zahlen für den Übergang von dem einen zum anderen Keyframe stehen. Die dritte Zahl ist die Zeit in Millisekunden, die anschließend gewartet werden soll.  
  
  
Beispiel einer .mef Datei. Ursprünglich kopiert aus dem NaoTH-2011-RC1 Repository.
```
nao

# Kommentar


keyframe;id;x;y;

keyframe -> Keyframe
trenner -> ;
id -> erste Zahl nach Keyframe
x.val des keyframes -> nächste Zahl 
y.val des keyframes -> nächste Zahl 

Dann kommen die 22 Gelenkwerte als Doublewerte ....außer der Wert wurde nicht,
dann wird ein Stern gesetzt. Bei Stern wird die Varible "valid" auf false gesetzt,
sonst auf true

transition;von_id;nach_id;Duration;String_Condition

description_begin
description_end
```

**Note:** Die Koordinaten der Keyframes haben keine Bedeutung mehr. Der Parser ignoriert diese Werte. 