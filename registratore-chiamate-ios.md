# MyCallRecorder – Registratore di telefonate iOS self-hosted

> Stato: idea progettuale e studio di fattibilità, non applicazione funzionante. Obiettivo: uso personale senza abbonamenti software.

## 1. Obiettivi
Realizzare un'alternativa personale a TapeACall per registrare chiamate in entrata e in uscita, conservare file audio e gestire un archivio privato. Preferire software gratuito e open source, senza jailbreak. La registrazione automatica di tutte le chiamate sulla SIM corrente non è garantita.

## 2. Vincoli iOS e funzionamento di TapeACall
Le API pubbliche di iOS, inclusi CallKit e AVAudioSession, non offrono accesso diretto al flusso audio delle normali telefonate cellulari. TapeACall utilizza tipicamente una conferenza a tre: iPhone, interlocutore e numero del servizio di registrazione. L'utente deve aggiungere il numero di registrazione e unire le chiamate; il gestore deve supportare la conferenza. La disponibilità della registrazione nativa Apple, introdotta con iOS 18.1, è soggetta a restrizioni regionali (in particolare UE secondo la documentazione discussa); verificare prima dello sviluppo.

## 3. Alternative architetturali
| Soluzione | Entrata/uscita | Automazione | Costi |
|---|---|---|---|
| Asterisk + numero SIP | Sì, se instradate o unite al servizio | Sì per chiamate instradate | Software gratuito; numero e traffico eventualmente a pagamento |
| Asterisk + gateway GSM e seconda SIM | Possibile con hardware e gestore compatibili | Dipende dall'instradamento | Gateway, SIM e traffico |
| Solo Swift/SwiftUI | Non può registrare direttamente le chiamate cellulari | No | Ambiente gratuito |
| VoIP gestito dal proprio server | Sì per chiamate VoIP | Sì | Possibili costi per interconnessione PSTN |

## 4. Architettura consigliata
```mermaid
flowchart TD
  A[iPhone: app SwiftUI o PWA] --> B[API FastAPI]
  C[Rete telefonica / SIP / gateway GSM] --> D[Asterisk]
  D --> E[File WAV su disco o NAS]
  B --> F[SQLite]
  B --> E
```
Per la modalità conferenza, il server riceve l'audio già miscelato dalla conferenza telefonica. Per la modalità VoIP, Asterisk gestisce direttamente i canali e la registrazione. L'app è l'interfaccia di gestione, non il motore di cattura.

## 5. Stack tecnologico
| Componente | Tecnologia |
|---|---|
| Client iOS | Swift, SwiftUI, Xcode |
| Alternativa client | PWA installabile da Safari |
| Telefonia | Asterisk, PJSIP |
| Backend | Python, FastAPI |
| Metadati | SQLite |
| Audio | MixMonitor, FFmpeg |
| Accesso remoto | WireGuard, HTTPS |
| Archiviazione | Disco locale o NAS |
| Trascrizione opzionale | Whisper in locale |

## 6. Primo prototipo Asterisk
Su Debian/Ubuntu o una VM Linux:
```bash
sudo apt update
sudo apt install asterisk ffmpeg
sudo systemctl enable --now asterisk
```
Esempio in `/etc/asterisk/extensions.conf`:
```ini
[registrazione]
exten => 700,1,Answer()
 same => n,Playback(beep)
 same => n,MixMonitor(${UNIQUEID}.wav)
 same => n,Wait(3600)
 same => n,StopMixMonitor()
 same => n,Hangup()
```
Questo esempio registra un singolo canale di test; non crea da solo una conferenza, non collega la PSTN e non implementa un centralino completo. Il limite di 3600 secondi è solo dimostrativo. Configurare PJSIP, autenticazione, routing in entrata e in uscita, eventuale trunk SIP o gateway, e verificare la corretta acquisizione audio di entrambi gli interlocutori. Usare identificativi generati dal server per i nomi dei file.

## 7. Collegamento alla rete telefonica
- Numero VoIP con trunk SIP raggiungibile da telefono cellulare.
- Seconda SIM e gateway GSM/VoLTE compatibile con il gestore.
- Eventuale linea esistente con accesso SIP autorizzato dal gestore.
Per replicare TapeACall: effettuare o ricevere una chiamata, aggiungere il numero del server e unire le chiamate. Per automatizzare occorre invece instradare le conversazioni attraverso il centralino; non basta installare un'app sulla SIM esistente. Verificare conferenza, costi e compatibilità dell'operatore.

## 8. Prototipo SwiftUI
```swift
import SwiftUI

struct ContentView: View {
    @Environment(\.openURL) private var openURL
    let recordingNumber = "+39XXXXXXXXXX"

    var body: some View {
        VStack(spacing: 24) {
            Image(systemName: "waveform.circle.fill")
                .font(.system(size: 80))
                .foregroundStyle(.red)
            Text("My Call Recorder").font(.largeTitle)
            Button("Chiama il server di registrazione") {
                if let url = URL(string: "tel:\(recordingNumber)") {
                    openURL(url)
                }
            }
            .buttonStyle(.borderedProminent)
        }
        .padding()
    }
}
```
Sostituire il numero segnaposto. Il codice apre la richiesta di chiamata, non avvia né unisce automaticamente una conferenza. L'interfaccia dovrà mostrare lo stato reale comunicato dal backend, non presumere che sia in corso una registrazione.

## 9. Backend e archivio
Proposta API: `GET /recordings` (elenco), `GET /recordings/{id}` (metadati), `GET /recordings/{id}/audio` (riproduzione/download), `DELETE /recordings/{id}` (cancellazione). Metadati SQLite: ID, data/ora, durata, direzione, numero se disponibile, percorso file, formato, stato e trascrizione opzionale. Autenticazione obbligatoria e controllo accessi per ogni endpoint. Convertire WAV in MP3/M4A con FFmpeg dopo la chiusura del file.

## 10. Interfaccia e funzionalità
- Schermata Registra: stato server, pulsante di chiamata, istruzioni per la conferenza.
- Archivio: numero/nome, data, ora, durata, direzione; ricerca, riproduzione ed esportazione WAV/MP3/M4A.
- Impostazioni: configurazione server, Face ID per app nativa, archiviazione e backup NAS, conservazione e cancellazione.
- Evoluzioni: trascrizione offline Whisper, ricerca testuale, registrazione automatica delle chiamate effettivamente instradate via VoIP.

## 11. Installazione e costi
Xcode su Mac consente test personali con account Apple gratuito; i profili Personal Team normalmente scadono dopo sette giorni, richiedendo una nuova firma/installazione. Una PWA da Safari evita il rinnovo della firma ma non aggira i limiti di telefonia iOS. Nessun abbonamento software è necessario per lo stack proposto. Restano potenziali costi di numero SIP, traffico, SIM, hardware, elettricità e connettività. Il costo incrementale può essere ridotto riutilizzando infrastrutture esistenti, ma zero euro complessivi non è garantito.

## 12. Privacy e sicurezza
Prevedere avviso di registrazione e verificare le condizioni legali applicabili prima dell'uso, in particolare per conservazione, condivisione e utilizzo professionale. Usare autenticazione, HTTPS/VPN, cifratura dei dati, backup protetti e criteri di conservazione/cancellazione. Non esporre un centralino SIP non protetto a Internet. Non inserire audio reali, numeri personali, credenziali o token nel repository pubblico.

## 13. Roadmap
- [ ] Raccogliere modello iPhone, versione iOS, gestore, hardware disponibile e modalità manuale/automatica/VoIP.
- [ ] Verificare supporto conferenza a tre, disponibilità SIP e costi.
- [ ] Installare Asterisk e testare registrazione con endpoint SIP locali.
- [ ] Collegare la rete telefonica e testare entrata/uscita, entrambe le voci e fine chiamata.
- [ ] Implementare backend e archivio SQLite, autenticazione e download audio.
- [ ] Implementare client SwiftUI oppure PWA.
- [ ] Testare perdita di rete, interruzione, durata, qualità audio, accesso non autorizzato e cancellazione.
- [ ] Aggiungere NAS, backup, trascrizione e ricerca.

## 14. Riferimenti tecnici
- [Asterisk](https://docs.asterisk.org/)
- [Apple CallKit](https://developer.apple.com/documentation/callkit)
- [Apple – confronto programmi sviluppatori](https://developer.apple.com/support/compare-memberships/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [FFmpeg](https://ffmpeg.org/)
- [WireGuard](https://www.wireguard.com/)
- [Whisper](https://github.com/openai/whisper)

Le configurazioni e gli esempi non sono stati eseguiti o verificati su hardware reale. La scelta finale dell'architettura dipende dai test con il gestore e dalle risorse disponibili.