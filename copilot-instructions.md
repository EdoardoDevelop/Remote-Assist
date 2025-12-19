# 🖥️ Remote Assist

Sistema di **assistenza remota self-hosted per tecnici IT**, progettato per offrire un’alternativa semplice, sicura e sotto pieno controllo rispetto a soluzioni commerciali come TeamViewer o Supremo.

Il progetto si basa su un **motore di connessione remoto esterno (RustDesk self-hosted)** e su un **server applicativo proprietario** che gestisce sessioni, interventi e tracciamento.

---

## 🎯 Obiettivo del progetto

Remote Assist nasce per risolvere esigenze reali di assistenza tecnica:

- avviare sessioni di assistenza remota rapidamente
- assistere **anche clienti non registrati**
- mantenere uno storico degli interventi
- evitare costi di licenza
- avere pieno controllo su dati e infrastruttura

Il focus è su **semplicità, affidabilità e controllo**, non su funzionalità enterprise complesse.

---

## 🧠 Concetto chiave

- **RustDesk** viene usato come *motore di connessione “stupido”*
- **Remote Assist Server** gestisce tutta la logica applicativa

RustDesk **non conosce utenti, clienti o interventi**.  
Tutta l’intelligenza è nel backend di Remote Assist.

---

## 🧱 Architettura generale

RemoteAssist/
├── server/ # Backend applicativo (API)
│ ├── api/
│ ├── auth/
│ ├── services/
│ └── database/
│
├── client/
│ ├── web-client/ # Pagina web per il cliente
│ └── launcher/ # (Futuro) Client personalizzato
│
├── technician/
│ └── dashboard/ # Pannello tecnico web
│
└── remote-engine/
└── rustdesk/ # RustDesk server self-hosted


---

## 🔄 Flusso di utilizzo

### 👨‍🔧 Tecnico
1. Accede alla dashboard
2. Crea una nuova sessione di assistenza
3. Inserisce:
   - nome cliente (anche manuale)
   - motivo intervento
4. Il sistema genera un **link di assistenza**

---

### 👤 Cliente
1. Apre il link ricevuto
2. Visualizza una pagina con:
   - istruzioni chiare
   - pulsante di download
3. Avvia il client RustDesk portable
4. Comunica ID e password al tecnico

---

### 🖥️ Sessione
- il tecnico si connette
- svolge l’intervento
- chiude la sessione

---

### 🧾 Post-intervento
Il sistema registra:
- tecnico
- cliente
- data e ora
- durata
- note intervento

---

## 🔐 Sicurezza

- sessioni temporanee
- nessuna password remota salvata
- comunicazioni cifrate (TLS)
- logging delle attività
- server sotto controllo diretto (VPS)

---

## 🧰 Tecnologie previste

### Backend
- PHP
- Framework leggero (es. CodeIgniter)
- MySQL
- API REST
- JWT per autenticazione

### Frontend
- HTML / CSS / JavaScript
- (Opzionale) Vue.js per dashboard

### Remote Engine
- RustDesk self-hosted (hbbs + hbbr)

---

## 🗺️ Roadmap

### Fase 1 – MVP
- Backend API
- Dashboard tecnico
- Pagina cliente
- RustDesk server su VPS

### Fase 2 – UX
- branding
- flussi semplificati
- generazione automatica link

### Fase 3 – Funzionalità avanzate
- note intervento strutturate
- storico completo
- export PDF

### Fase 4 – Extra
- launcher personalizzato
- integrazione con vault credenziali
- modalità offline per note

---

## 📌 Stato del progetto

🚧 **In fase di progettazione**

---

## 📄 Licenza

Progetto personale.  
Licenza da definire.

---

## 👤 Autore

Sviluppato da un tecnico IT per tecnici IT.
