## Klasa StaircaseLighting

Klasa `StaircaseLighting` omogućuje kontrolu LED osvjetljenja stubišta koristeći Adafruit NeoPixel biblioteku.

### Uključivanje biblioteke

Da biste koristili klasu `StaircaseLighting`, uključite Adafruit NeoPixel biblioteku na sljedeći način:

```cpp
#include <Adafruit_NeoPixel.h>
```
### Podešavanje pinova
Definirajte pin na kojem su spojene LED sijalice i broj LED sijalica koje koristite:
```cpp
#define PIN_LED 6       // Pin na kojem su spojene LED sijalice
#define NUM_LEDS 10     // Broj LED sijalica koje koristimo
```
### Definiranje efekata osvjetljenja
Klasa StaircaseLighting podržava sljedeće efekte osvjetljenja:

* `EFFECT_OFF` - isključuje LED-ice
* `EFFECT_STATIC` - sve LED-ice su jednobojne
* `EFFECT_FADE` - postupno blijedenje LED-ica
* `EFFECT_BLINK` - treptanje LED-ica
* `EFFECT_RANDOM` - slučajan efekt
Efekti se definiraju pomoću enumeracije LightingEffect.

### Konstruktor
Konstruktor klase StaircaseLighting inicijalizira objekt za upravljanje LED-icama i postavlja početne vrijednosti:
```cpp
StaircaseLighting() : pixels(NUM_LEDS, PIN_LED, NEO_GRB + NEO_KHZ800), currentEffect(EFFECT_OFF), currentColor(0), previousMillis(0), interval(1000) {
  pixels.begin();   // Inicijalizacija LED-ica
}```
### Metode
`setEffect`
Metoda `setEffect` postavlja trenutni efekt osvjetljenja. Parametar `effect` je vrijednost iz enumeracije `LightingEffect`.
```cpp
void setEffect(LightingEffect effect)
```
`setColor`
Metoda `setColor` postavlja trenutnu boju osvjetljenja. Parametri `r`, `g` i `b` predstavljaju intenzitete crvene, zelene i plave komponente boje.
```cpp
void setColor(uint8_t r, uint8_t g, uint8_t b)
```
`update`
Metoda `update` ažurira trenutno stanje osvjetljenja ovisno o postavljenom efektu. Metoda se treba redovito pozivati kako bi se efekti ispravno prikazivali.
```cpp
void update()
```
### Privatne metode
Klasa `StaircaseLighting` također sadrži nekoliko privatnih metoda koje se koriste za implementaciju pojedinih efekata:
`turnOff`
Metoda turnOff isključuje sve LED-ice.
```cpp
void turnOff()
staticEffect
```
Metoda `staticEffect` postavlja sve LED-ice na trenutnu boju.
```cpp
void staticEffect()
fadeEffect
```
Metoda `fadeEffect` postupno blijedi boje LED-ica.
```cpp
void fadeEffect()
blinkEffect
```
Metoda `blinkEffect` efektno trepti LED-icama.
```cpp
void blinkEffect()
randomEffect
```
Metoda `randomEffect` postavlja slučajne boje LED-ica.
```cpp
void randomEffect()
```