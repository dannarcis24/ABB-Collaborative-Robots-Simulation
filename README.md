# 🤖 ABB Dual-Robot Pick-and-Place & Stacking Simulation

Acest proiect reprezintă simularea unui sistem automatizat de manipulare și stivuire a obiectelor, realizată în **ABB RobotStudio**. Sistemul utilizează doi roboți industriali ABB — **IRB 1100** și **IRB 140** — care execută operații coordonate de tip *pick-and-place*.

Scopul proiectului este dezvoltarea unui flux automatizat în care doi roboți manipulează succesiv obiecte și le poziționează unul peste celălalt, respectând o secvență de execuție și o logică de sincronizare între roboți.

---

## 🚀 Funcționalități Principale

* **Manipulare automată:** Roboții execută secvențe de preluare și poziționare a obiectelor folosind poziții definite în spațiul de lucru.
* **Stivuire progresivă:** Al doilea robot poziționează obiectele peste cele deja plasate, ajustând înălțimea țintei în funcție de numărul obiectelor stivuite.
* **Controlul gripper-ului:** Acționarea efectorilor terminali este realizată prin semnale digitale de intrare și ieșire.
* **Sincronizare între roboți:** Comunicarea dintre cei doi roboți este implementată prin semnale digitale de tip request/acknowledgment.
* **Execuție coordonată:** Secvențele de mișcare sunt organizate astfel încât fiecare robot să aștepte confirmarea celuilalt înainte de continuarea anumitor operații.

---

## ⚙️ Arhitectura Sistemului

Sistemul este alcătuit din doi roboți industriali ABB:

* **ABB IRB 1100:** Execută operațiile de manipulare și poziționare în cadrul secvenței automatizate.
* **ABB IRB 140:** Participă la procesul de preluare și stivuire a obiectelor.

Mișcările roboților sunt programate folosind limbajul **RAPID**, iar coordonarea operațiilor se realizează prin intermediul semnalelor digitale configurate în RobotStudio.

### Comunicarea dintre roboți

Pentru evitarea execuției nesincronizate, a fost implementat un mecanism de tip *handshake* bazat pe două categorii de semnale:

* **Request:** Un robot transmite o solicitare sau indică finalizarea unei etape.
* **Acknowledgment:** Celălalt robot confirmă recepționarea semnalului și permite continuarea secvenței.

În RAPID, comunicarea utilizează instrucțiuni precum `SetDO` și `WaitDI`, care permit transmiterea și așteptarea semnalelor digitale.

---

## 🧠 Programarea Roboților

Programarea mișcărilor este realizată în RAPID, utilizând poziții de tip `robtarget` pentru definirea punctelor importante din spațiul de lucru.

Principalele operații implementate includ:

* Definirea pozițiilor de siguranță, preluare și plasare.
* Deplasarea roboților între punctele de lucru folosind instrucțiuni de mișcare RAPID.
* Controlul gripper-elor prin semnale digitale.
* Actualizarea poziției de plasare pentru construirea progresivă a stivei.
* Sincronizarea secvențelor de lucru prin semnale digitale.

---

## 🛠️ Tehnologii și Instrumente

* **ABB RobotStudio** – configurarea stației și simularea celulei robotizate.
* **RAPID** – programarea mișcărilor și a secvențelor de manipulare.
* **Digital I/O** – controlul gripper-elor și sincronizarea roboților.
* **ABB IRB 1100 & IRB 140** – roboții industriali utilizați în simulare.

---

## ▶️ Ghid de Utilizare

### 1. Cerințe preliminare

* ABB RobotStudio instalat.
* Stația proiectului și configurațiile roboților disponibile.
* Controller-ele virtuale necesare pentru executarea programelor RAPID.

### 2. Rularea simulării

1. Deschide proiectul stației în ABB RobotStudio.
2. Verifică disponibilitatea controller-elor virtuale pentru ambii roboți.
3. Verifică modulele RAPID și configurarea semnalelor digitale.
4. Resetează starea inițială a stației și a semnalelor.
5. Încarcă și pornește programele pentru cei doi roboți.
6. Urmărește secvența de manipulare și stivuire în mediul de simulare.

---

## 🎯 Obiective și Rezultate

Prin realizarea acestui proiect au fost urmărite:

* Aplicarea programării RAPID în simularea roboților industriali ABB.
* Înțelegerea definirii și utilizării punctelor de lucru în spațiul tridimensional.
* Implementarea operațiilor automate de manipulare și stivuire.
* Utilizarea semnalelor digitale pentru controlul efectorilor terminali.
* Dezvoltarea unui mecanism de sincronizare între două sisteme robotizate independente.

Proiectul demonstrează implementarea unui proces de manipulare automatizată cu doi roboți, punând accent pe coordonarea secvențelor de lucru și pe comunicarea dintre controllere.
