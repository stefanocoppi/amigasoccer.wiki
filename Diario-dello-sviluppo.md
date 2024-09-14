# 12/09/2024
Ho iniziato con il setup degli strumenti di lavoro:
* Visual Studio Code con l'estensione Amiga Assembly per la scrittura del codice, la build ed il debug.
* WinUAE come emulatore Amiga.
* Pro Motion NG come editor grafico in grado di gestire il formato IFF di Amiga.
* ArtPro su Amiga per convertire le immagini da IFF a RAW.
* DeLuxe Paint IV su Amiga come editor grafico.

La configurazione di WinUAE incluso nell'estensione di VS Code ha richiesto del tempo, a causa di qualche opzione non documentata.
Adesso sono in grado di eseguire il debug con VS Code ed è molto comodo, perchè riesco a debuggare anche programmi che prendono il completo controllo dell'hardware di Amiga.
Ho iniziato a scrivere il framework base, che prende il controllo dell'hardware di Amiga, crea ed attiva una copperlist personalizzata.

**Campo di gioco**

Ho trovato la grafica di un campo di gioco di Sensible Soccer, usa 16 colori.
Per il disegno e lo scrolling del campo di gioco, l'idea è la seguente: carico in memoria l'intera immagine del campo. Uso il blitter per copiare la porzione di campo inquadrata dalla telecamera sullo schermo. In questo modo posso poi disegnare sopra gli sprite, senza dover salvare e ripristinare lo sfondo. L'uso del blitter implica la tecnica del double buffering, infatti non è possibile completare le operazioni di blit durante il vertical blank. Quindi tutte le operazioni di disegno vengono effettuate su un buffer non visibile, chiamato draw buffer. Poi, ogni vertical blank (ogni 1/50 di secondo per l'Amiga PAL), si scambia il buffer visibile con il draw buffer, cambiando i puntatori ai bitplane.

Per oggi sono riuscito ad implementare solo la copia della porzione di campo inquadrata dalla telecamera su schermo, senza scrolling, nè double buffering.
