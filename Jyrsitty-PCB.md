## Gerber export asetukset (KiCAD)
### Näitä voisit käyttää kun suunnittelet levyjä:
* **Vetojen leveys**

     0.2mm onnistuu, mutta voivat herkästi delaminoitua ja riippuen kuinka huonosti säädät jyrsintä, saattaa tehdä vedoista hyvin ohkasia < 0.2mm.  
      0.4mm, kestää paremmin. Ja ehkäisee sen että vedoista tulee liian ohuita.

* **Clearance** 

     hyvä olla esimerkiksi 0.4mm.

* **Viat**  

    Jos suunnittelen levyn jossa on vioja, niin jyrsin tekee ainoastaan reikiä, eli vetoja eri keroksilla voidut yhdistää manuaalisesti.  
    Esim. Johdon pätkillä tai läpivienti niiteillä.
    Jos käytät niittejä niin reikien pitää olla isommat mitä niittien spekseissä lukee. Esim 0.8mm niiteille kannattaa olla ~1.0mm tai 1.1mm reiät.

    
  

### Gerber
Jyrsintään tarvitaan mm. ylä- ja alapuolen kuparikerrokset (Top ja Bottom) sekä piirilevyn ääriviivat (Edge Cuts).

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/8b16040d-c278-49f8-8456-8f26a8a090e8" />


### Drill files
Nämä ovat varsinaiset reiät läpivientikomponentteja ja vioja (vias) varten.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/201fceca-80c6-4fab-99a7-11e1bdd3166f" />

### Output
Kun olet generoinnut gerber- ja poratiedostot, output kansio pitäisi näyttää suunnilleen tältä.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/b3da5181-d21c-4ee2-ac59-99205305043e" />

