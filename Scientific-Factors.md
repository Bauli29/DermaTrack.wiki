
# Factors
# aktuelle Version

### **Daily Tracking: Faktoren**

1. **Psyche**
   1. Stress level (0–10 Slider)
   2. Sleep (0–10 Slider)
   3. Mental Strain (0–10 Slider)
2. **Contact Factors**
   * Shower: heiß / warm / kalt (Checkbox)
   * Clothing: Wolle/eng/Synthetik (Checkbox)
   * Animal Contact: haaren/ Federn (Checkbox)
3. **Nutrition** (Liste der Triggerlebensmittel): Typische Lebensmittel vorgeben (Darstellung? Mit Checkboxen?)
4. **Care Products**(Auswählen, was benutzt wurde): Typische Kategorien wie Shampoo, Seife, etc. vorgeben (Darstellung? Mit Checkboxen?)
5. **Health**
   * other Allergies (Kontakt mit bekanntem Allergen) (Checkbox)
   * infektions (Checkbox)

### **Daily Tracking: Symptome**

1. **Juck-Kratz-Kreislauf**
   1. Juckreiz (0–10 Slider) Itchyness
   2. Kratzen (Checkbox) Scratching
2. **Hautrötung/Entzündung (0–10)** Inflamation
3. **Trockenheit/Spannungsgefühl (0–10)** Dryness
4. **Nässen/Schuppen (Ja/Nein) Weeping skin**
5. **Hauteinrisse (Ja/Nein) skin cracks**
6. **Ausbreitung der betroffenen Flächen: Foto Upload**

### **Features out of Scope**

* User kann selbst Kategorien hinzufügen, z. B. bei Lebensmitteln oder Pflegeprodukten
* Inhaltsstoffe der Pflegeprodukte durch API abfragen
* Optionale Faktoren, da größerer Aufwand, als mögliches Feature in Zukunft auflisten:
  Zu 5. **Gesundheit**:
  * Hormonell (Zyklusphase)
  6. **Umwelt**
  * Pollen: wird automatisch eingefügt (API???)
  * Temperatur/Luftfeuchte: automatisch (API???)
  * Raumtemparatur/Luftfeuchtigkeit: Slider mit geeigneten Werten
* Symptome:
  7. Betroffene Flächen (Bild mit Mehrfachauswahl, Dropdown?)

### **Weighted Symptoms:**

Itchyness (between 0 - 10): 0.2
Dryness (between 0 - 10): 0.1
Inflamation (between 0 - 10): 0.3
Scratch (if true: 10, if false: 0): 0.1
Weeping Skin (if true: 10, if false: 0): 0.15
Skin Cracks (if true: 10, if false: 0): 0.15
If you calculate all together, you should get a value between 0 an 10. This is the Symptom Weight, which you can use for correlation or statistics in the frontend.

## Sources:     

https://www.ndr.de/ratgeber/gesundheit/neurodermitis-symptome-ursachen-und-behandlung,neurodermitis106.html#:~:text=Ursachen:%20Trigger%20f%C3%BChren%20zu%20Neurodermitis-Sch%C3%BCben%20*%20psychische,mechanische%20Hautirritationen%20(Kratzen%2C%20zu%20enge%2C%20reibende%20Kleidung)

https://www.unimedizin-mainz.de/fileadmin/kliniken/haut/Dokumente/Triggerfaktoren.pdf