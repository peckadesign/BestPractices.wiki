## Nové služby
Pokud službu vytváříme a víme, že na projektu bude třeba vyměnit její implementaci, tak by služba měla implementovat interace, který se bude předávat v závislostech místo konkrétní implementace. Služba je pak jednoduše vyměnitelná na projektu a nebude trpět klasickými neduhy jako zbytečná dědičnost a bobtnání závislostí.

## Již existující služby
Pokud narazíme na službu, jejíž implementaci na projektu potřebujeme změnit, zavedeme pro základovou službu interface a ten vyměníme v místech předání závislosti. 

## Interface - ano či ne
To záleží od situace, interface by ale měl plnit nějaký účel / mít smysl - to posoudí codereview a obhajoba řešení.

# Reference
RFC https://github.com/peckadesign/pdproject5/issues/1122