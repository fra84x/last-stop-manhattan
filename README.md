# Last Stop · Manhattan

**[Release per Windows](https://github.com/fra84x/last-stop-manhattan/releases)**　·　[Comandi](Immagini/Comandi.png)　·　[Prestazioni](PRESTAZIONI.txt)　·　[Crediti](CREDITI.txt)

Alle tue spalle c’è la 43ª. Davanti, il primo taxi fermo e sette infetti nella pioggia. Hai quattordici colpi e una via di fuga. Supera cinque ondate e raggiungi la stazione **Times Sq – 42 St**.

![Combattimento in prima persona sulla piazza di Times Square di notte](Immagini/Partita.png)

## Inizia una partita

1. Nella sezione [Releases](https://github.com/fra84x/last-stop-manhattan/releases) scegli la versione Windows. Fra gli allegati scarica **Last-Stop-Manhattan-Win64.zip**. Gli archivi automatici *Source code* contengono la pagina e le immagini.
2. Estrai l’intero ZIP in una cartella scrivibile. Lascia la cartella `Windows` accanto ai comandi di avvio e leggi le [condizioni d’uso](CONDIZIONI.txt).
3. Apri **AVVIA.cmd** e premi **Invio**. Il gioco salva le preferenze e il record nella cartella locale `Profilo`.

È una demo gratuita per giocatore singolo. Puoi giocarci offline. Contiene scene horror, sangue e lampi di luce.

| Azione | Tasti |
| --- | --- |
| Cammina, corri, salta | WASD, Maiusc, Spazio |
| Guarda intorno | Mouse, touchpad o frecce |
| Spara, mira | Clic sinistro o Ctrl, clic destro o E |
| Scegli un’arma, ricarica | 1, 2, 3 o rotella, R |
| Accendi la torcia, apri la mappa | F, M |
| Comandi, pausa | F1, Esc |
| Foto, scatto rapido | O, K |
| Prestazioni, grafica | F4, F7 |

Parti con 100 punti salute. Passa sopra le armi per raccoglierle. I kit verdi recuperano fino a 35 punti. Se giochi sul portatile, puoi tenere premuto W e usare le frecce insieme a Ctrl per girarti e sparare. La modalità **Sopravvivenza infinita** continua finché rimani in vita.

## Una passeggiata a Manhattan

| Times Square di giorno | La Sirena | West 44th Street |
| --- | --- | --- |
| [![Times Square di giorno](Immagini/Giorno.png)](Immagini/Giorno.png) | [![Primo piano della Sirena](Immagini/Sirena.png)](Immagini/Sirena.png) | [![Strada del quartiere dei teatri](Immagini/Teatri.png)](Immagini/Teatri.png) |

**GIORNO.cmd** e **PANORAMA.cmd** aprono la visita senza nemici. Usa **P** e le frecce per esplorare le 39 vedute. Con **F8** al titolo puoi osservare i quattro personaggi. Le schermate provengono dal gioco.

L’area percorribile è il tratto di Midtown tra la 42ª e la 47ª, dalla Sesta all’Ottava Avenue. Le viste più lontane sono panoramiche. Edifici, strade e arredi combinano dati pubblici di New York e ricostruzioni artistiche. Le auto sono ferme. Le insegne e alcuni particolari sono di fantasia.

## Grafica e requisiti

Windows x64, DirectX 12, GPU compatibile con Shader Model 6, driver aggiornati. Non serve installare Unreal Engine. Per i dettagli tecnici e i comandi completi leggi la [guida](LEGGIMI.txt).

Con **F7** scegli la ricostruzione dell’immagine. Sulle RTX supportate **F6** confronta DLSS Super Resolution e TSR a parità di risoluzione interna. Per un ritratto prova DLAA. Per misurare le cinque ondate sul tuo PC premi **F7** e poi **B** dal titolo.

| Uscita | Profilo | Media su cinque ondate |
| --- | --- | ---: |
| 1920 × 1200 | Ultra · DLSS Qualità | 107,7 fps |
| 2560 × 1600 | Ultra · DLSS Qualità | 75,0 fps |
| 3840 × 2160 | Ultra · DLSS Prestazioni | 50,8 fps |

Misurazioni fuori schermo sulla versione Windows con una GeForce RTX 5070 Laptop GPU. La prova usa comandi automatici in tempo reale, senza generazione di fotogrammi. La velocità effettiva dipende dalla scena e dal computer.

## Integrità del download

In PowerShell, dalla cartella del download, puoi confrontare l’impronta ottenuta con il valore nel [file SHA-256](Last-Stop-Manhattan-Win64.sha256) della versione 0.1.0.

```powershell
Get-FileHash -Algorithm SHA256 .\Last-Stop-Manhattan-Win64.zip
```

Per segnalare un problema usa [Issues](https://github.com/fra84x/last-stop-manhattan/issues) indicando versione, GPU, risoluzione, comandi premuti e passaggi per riprodurlo. Evita dati personali nei messaggi e negli allegati.
