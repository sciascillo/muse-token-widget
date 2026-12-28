# Installazione nel proprio Muse

Muse non espone (per ora) un pulsante di installazione diretta da GitHub.
L'installazione "con un click" funziona così:

1. Apri la pagina del progetto: https://sciascillo.github.io/muse-token-widget/
2. Clicca **"⚡ Installa nel mio Muse con un click"**: il prompt di installazione viene copiato negli appunti.
3. Apri il tuo Muse (https://muse.ai), incolla il prompt in chat e invia.
4. Il tuo Muse crea la pagina dei token e imposta l'aggiornamento automatico.

## Prompt di installazione (per chi preferisce copiarlo a mano)

```text
Installa nel mio Muse il "Muse Token Widget" da https://github.com/sciascillo/muse-token-widget seguendo INSTALL.md: creami una pagina (space) accattivante che mostra la percentuale di utilizzo del mio limite settimanale gratuito, la percentuale rimasta, i token aggiuntivi (percentuale utilizzata e token rimanenti, se presenti), la data/ora di reset e un conto alla rovescia in diretta fino al reset. La pagina deve aggiornarsi da sola ogni 30 minuti con il dato reale del mio utilizzo (percentuale sul limite, non numero esatto di token). Mettila nella barra laterale e dimmi quando è pronta.
```

## Note per il Muse che installa

- Il dato da mostrare è la percentuale di utilizzo del limite (gratuito o in abbonamento) dell'utente e il suo reset: Muse non fornisce un numero esatto di token residui del limite.
- Se l'utente ha token aggiuntivi, mostrali in una sezione dedicata: percentuale utilizzata e token rimanenti (es. "0% utilizzati · 1 mld rimanenti"). Se non ci sono token aggiuntivi, nascondi la sezione.
- La pagina deve essere uno space con aggiornamento automatico programmato (ogni 30 minuti), non un'istantanea statica.
- Design consigliato: percentuale grande in evidenza, barra animata con gradiente viola/rosa/arancio, percentuale rimasta, reset e conto alla rovescia in diretta.
- Nessun dato personale va pubblicato: la pagina vive nel Muse dell'utente.
