

### 1) **Nom du service web**

* **ReservationHotelService**

---

### 2) **Méthodes (opérations) fournies**

Définies dans l’élément `portType` **ReservationHotel** :

* **ChercherChambre**
* **ReserverChambre**

---

### 3) **Messages d’entrée et de sortie**

**Opération : ChercherChambre**

* Message d’entrée : `tns:ChercherChambre`
* Message de sortie : `tns:ChercherChambreResponse`

**Opération : ReserverChambre**

* Message d’entrée : `tns:ReserverChambre`
* Message de sortie : `tns:ReserverChambreResponse`

---

### 4) **Protocole de liaison utilisé**

* **SOAP sur HTTP**

  * Transport : `http://schemas.xmlsoap.org/soap/http`
  * Style : **document**
  * Format : **literal**

