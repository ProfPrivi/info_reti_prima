---
title: "4.5 Storia di Internet e Servizi oltre il Web (Email, PEC, Cloud, IoT)"
description: "Linea del tempo di Internet (da ARPANET a Pisa 1986 e al Web), protocolli della posta elettronica (SMTP, IMAP, POP3), PEC, streaming/VoIP e Internet delle Cose (IoT)."
---

### Introduzione

Nella lezione `4.4` abbiamo chiarito una distinzione essenziale: **Internet** è l'infrastruttura globale di reti interconnesse, mentre il **World Wide Web** è soltanto *uno* dei molti servizi che viaggiano sopra quell'infrastruttura.

Ma **come è nata davvero Internet**? E quali altri grandi servizi utilizzano ogni giorno i cavi in fibra ottica e i pacchetti IP oltre alle pagine Web? In questa lezione ripercorreremo le tappe storiche della rete delle reti (incluso il momento storico in cui l'Italia si collegò per la prima volta nel 1986) ed esploreremo i servizi applicativi quotidiani che un tecnico informatico deve conoscere: la **Posta Elettronica** (`SMTP`, `IMAP`, `POP3`), la **PEC**, lo **Streaming / VoIP** e l'**Internet of Things (IoT)**.

---

### Sviluppo dell'Argomento

#### 1. Breve Storia di Internet: Da Progetto Militare a Rete Globale
Internet non è stata costruita da una sola azienda in un solo giorno, ma è cresciuta per tappe decisive:

<figure class="schema-svg">
  <svg viewBox="0 0 760 155" width="720" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Linea del tempo storica di Internet">
  <line x1="45" y1="62" x2="715" y2="62" stroke="#38bdf8" stroke-width="4"/>
  <circle cx="75" cy="62" r="15" fill="#ef4444" stroke="#ffffff" stroke-width="2.5"/>
  <text x="75" y="100" text-anchor="middle" font-family="system-ui,sans-serif" font-size="12" font-weight="800" fill="#f87171">1969</text>
  <text x="75" y="118" text-anchor="middle" font-family="system-ui,sans-serif" font-size="11" fill="#94a3b8">ARPANET</text>
  <circle cx="205" cy="62" r="15" fill="#f59e0b" stroke="#ffffff" stroke-width="2.5"/>
  <text x="205" y="100" text-anchor="middle" font-family="system-ui,sans-serif" font-size="12" font-weight="800" fill="#fbbf24">1983</text>
  <text x="205" y="118" text-anchor="middle" font-family="system-ui,sans-serif" font-size="11" fill="#94a3b8">TCP/IP</text>
  <circle cx="335" cy="62" r="15" fill="#22c55e" stroke="#ffffff" stroke-width="2.5"/>
  <text x="335" y="100" text-anchor="middle" font-family="system-ui,sans-serif" font-size="12" font-weight="800" fill="#4ade80">1986</text>
  <text x="335" y="118" text-anchor="middle" font-family="system-ui,sans-serif" font-size="11" fill="#94a3b8">Pisa (Italia)</text>
  <circle cx="465" cy="62" r="15" fill="#3b82f6" stroke="#ffffff" stroke-width="2.5"/>
  <text x="465" y="100" text-anchor="middle" font-family="system-ui,sans-serif" font-size="12" font-weight="800" fill="#60a5fa">1989–91</text>
  <text x="465" y="118" text-anchor="middle" font-family="system-ui,sans-serif" font-size="11" fill="#94a3b8">WWW (CERN)</text>
  <circle cx="595" cy="62" r="15" fill="#8b5cf6" stroke="#ffffff" stroke-width="2.5"/>
  <text x="595" y="100" text-anchor="middle" font-family="system-ui,sans-serif" font-size="12" font-weight="800" fill="#c084fc">Anni 2000</text>
  <text x="595" y="118" text-anchor="middle" font-family="system-ui,sans-serif" font-size="11" fill="#94a3b8">Web 2.0/Mobile</text>
  <circle cx="705" cy="62" r="15" fill="#06b6d4" stroke="#ffffff" stroke-width="2.5"/>
  <text x="705" y="100" text-anchor="middle" font-family="system-ui,sans-serif" font-size="12" font-weight="800" fill="#22d3ee">Oggi</text>
  <text x="705" y="118" text-anchor="middle" font-family="system-ui,sans-serif" font-size="11" fill="#94a3b8">Cloud &amp; IoT</text>
  </svg>
  <figcaption>Le tappe principali della nascita di Internet: dalla prima rete universitaria americana alla connessione globale di miliardi di dispositivi.</figcaption>
</figure>

*   **1969 — ARPANET:** L'agenzia di ricerca statunitense ARPA collega per la prima volta quattro università usando la **commutazione di pacchetto** (`4.2`), creando una rete decentralizzata capace di resistere ai guasti.
*   **1971 — La prima Email:** Ray Tomlinson invia il primo messaggio di posta elettronica in rete e sceglie il simbolo **`@`** (*at*, "presso") per separare il nome utente dal nome del computer destinatario (`utente@host`).
*   **1983 — Nascita ufficiale di Internet (TCP/IP):** Vint Cerf e Bob Kahn definiscono la suite **TCP/IP**, adottata come lingua comune universale per interconnettere reti diverse tra loro ("Inter-Net").
*   **30 aprile 1986 — L'Italia si connette (Pisa):** Dal centro di calcolo **CNUCE del CNR di Pisa** parte il primo segnale IP italiano verso gli Stati Uniti via satellite: l'Italia diventa uno dei primi paesi europei su Internet!
*   **1989–1991 — Il World Wide Web:** Tim Berners-Lee al CERN inventa URL, HTTP e HTML (`4.4`), e nel 1993 il CERN rende la tecnologia **pubblica e gratuita per tutta l'umanità**.
*   **Web 1.0 → Web 2.0 → Era Mobile:** Si passa da siti statici di sola lettura (Web 1.0) al **Web 2.0** interattivo e collaborativo (Wikipedia, social network, video streaming, app cloud) fino alla connessione costante da smartphone.

#### 2. La Posta Elettronica: Come Viaggia un'Email (`SMTP`, `IMAP`, `POP3`)
La posta elettronica funziona su un'architettura **Client-Server asincrona**: mittente e destinatario non devono essere accesi nello stesso istante, perché i messaggi sostano nei **Server di Posta** come lettere in un ufficio postale.

Dietro un indirizzo come `studente@istitutogreppi.edu.it` lavorano **protocolli applicativi specializzati** per due fasi distinte (invio vs ricezione):

| Protocollo | Direzione | Ruolo Concettuale |
| :--- | :--- | :--- |
| **`SMTP`** (*Simple Mail Transfer Protocol*) | **Invio** (in uscita) | È il "postino" che prende la tua email e la consegna al server di posta del destinatario. |
| **`IMAP`** (*Internet Message Access Protocol*) | **Ricezione** (moderno) | Lascia le email **sul server** e sincronizza cartelle e stato ("letto/non letto") tra PC, smartphone e webmail. |
| **`POP3`** (*Post Office Protocol v3*) | **Ricezione** (storico) | **Scarica** i messaggi in locale sul singolo computer (spesso rimuovendoli dal server): scomodo se usi più dispositivi! |

##### Un'Eccellenza Italiana: La PEC (Posta Elettronica Certificata)
Una normale email ha il valore di una cartolina semplice: non dimostra con certezza legale che il destinatario l'abbia ricevuta né che il testo non sia stato alterato.
In Italia (e oggi in evoluzione a livello europeo) esiste la **PEC (*Posta Elettronica Certificata*)**: quando mittente e destinatario usano entrambi caselle PEC, i gestori certificati emettono **ricevute firmate digitalmente di accettazione e di consegna** con lo stesso valore legale di una **raccomandata con ricevuta di ritorno (A/R)**.

#### 3. VoIP, Streaming e Servizi in Tempo Reale
Molti servizi quotidiani (videochiamate su Teams/Meet, chiamate vocali WhatsApp, dirette streaming, videogiochi online) trasmettono flussi audio/video continui:
*   Il **VoIP (*Voice over IP*)** digitalizza la voce (`1.3`) e la spezzetta in piccoli pacchetti IP, sostituendo le vecchie linee telefoniche a commutazione di circuito.
*   Come anticipato nella `4.2`, questi servizi prediligono spesso il protocollo **`UDP`** (bassa latenza) rispetto a `TCP`, perché in una conversazione dal vivo un micro-disturbo di 20 millisecondi è preferibile a una pausa improvvisa.

#### 4. L'Internet delle Cose (**IoT — *Internet of Things***)
Fino a quindici anni fa, i nodi collegati a Internet erano quasi solo computer, server e telefoni. Oggi la rete si è estesa a decine di miliardi di oggetti fisici dotati di microcontrollori, sensori e connettività Wi-Fi/5G: è il paradigma **IoT (*Internet of Things*)**.
*   **Esempi quotidiani:** termostati intelligenti, lampadine e telecamere di domotica, smartwatch sanitari, semafori intelligenti (*Smart City*), sensori agricoli per irrigare solo quando il terreno è secco, macchinari industriali (*Industria 4.0*).
*   **La sfida critica dell'IoT (ponte con `4.6`):** Miliardi di oggetti economici connessi 24 ore su 24 spesso hanno password di fabbrica deboli e non ricevono aggiornamenti di sicurezza. Per questo i dispositivi IoT trascurati sono un bersaglio frequente di attacchi informatici e vanno protetti esattamente come un PC!

:::tip[Idea chiave]
La posta elettronica usa **due protocolli diversi**: **`SMTP`** per *spedire* i messaggi e **`IMAP`** (o il più vecchio `POP3`) per *leggerli* dal server. La **PEC** aggiunge ricevute digitali firmate che le conferiscono pieno valore legale.
:::

:::caution[Errore tipico in verifica]
Non confondere **`IMAP`** con **`POP3`**: oggi usiamo `IMAP` perché mantiene le email sincronizzate sul server tra telefono, tablet e PC; `POP3` invece scarica le copie su un solo dispositivo. E ricorda: la PEC ha valore legale di raccomandata **solo** se sia il mittente sia il destinatario usano un indirizzo PEC!
:::

### Mettiti alla prova (Domande Flash)

<details>
  <summary><strong>1. Domanda rapida:</strong> Quale protocollo si occupa di inviare un'email in uscita e quale permette di leggerla sincronizzata su più dispositivi?</summary>
  <p><strong><code>SMTP</code></strong> gestisce l'invio in uscita; <strong><code>IMAP</code></strong> gestisce la lettura sincronizzata mantenendo i messaggi sul server.</p>
</details>

<details>
  <summary><strong>2. Domanda rapida:</strong> In che anno e da quale città partì la prima connessione Internet italiana?</summary>
  <p>Il <strong>30 aprile 1986</strong> dal centro CNUCE del CNR di <strong>Pisa</strong>.</p>
</details>

<details>
  <summary><strong>3. Vero o Falso:</strong> Il termine <em>IoT (Internet of Things)</em> indica esclusivamente la connessione tra smartphone e computer portatili.</summary>
  <p><strong>Falso.</strong> Indica l'estensione di Internet agli oggetti fisici dotati di sensori e connettività (domotica, wearable, industria, smart city).</p>
</details>

---

### Sintesi

*   **Storia di Internet:** Da ARPANET (1969) e dalla prima email (1971) allo standard universale TCP/IP (1983), alla prima connessione italiana a Pisa (1986), fino al Web (1989) e al mondo mobile/Cloud.
*   **Posta Elettronica e PEC:** Comunicazione asincrona gestita da `SMTP` (invio) e `IMAP`/`POP3` (ricezione); la **PEC** certifica invio e consegna con valore legale di raccomandata A/R.
*   **Servizi Real-Time:** VoIP e streaming live trasportano voce e video su pacchetti IP privilegiando la bassa latenza (`UDP`).
*   **IoT (*Internet of Things*):** Miliardi di sensori e oggetti intelligenti connessi in rete che portano automazione in casa, città e industria, richiedendo però grande attenzione alla sicurezza.

---

### Glossario

*   **ARPANET:** Rete sperimentale statunitense (1969) basata sulla commutazione di pacchetto, antenata diretta di Internet.
*   **SMTP (*Simple Mail Transfer Protocol*):** Protocollo applicativo standard utilizzato per l'invio e l'inoltro dei messaggi di posta elettronica tra client e server.
*   **IMAP (*Internet Message Access Protocol*):** Protocollo di ricezione email che mantiene i messaggi sul server sincronizzandoli tra tutti i dispositivi dell'utente.
*   **POP3 (*Post Office Protocol v3*):** Protocollo storico di ricezione email che scarica i messaggi sul singolo client locale.
*   **PEC (*Posta Elettronica Certificata*):** Sistema italiano di posta elettronica che attesta invio e avvenuta consegna tramite ricevute firmate digitalmente con valore legale di raccomandata A/R.
*   **VoIP (*Voice over IP*):** Tecnologia che consente di effettuare conversazioni vocali e videochiamate trasmettendo pacchetti digitali su reti IP invece che su linee telefoniche tradizionali.
*   **IoT (*Internet of Things*):** Rete di oggetti fisici, elettrodomestici e sensori dotati di elettronica e connettività in grado di raccogliere e scambiare dati via Internet.
