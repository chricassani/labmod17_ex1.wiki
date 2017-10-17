# Modellazione di un mestolo per spaghetti

## 1. Modellazione parte servispaghetti
Per prima creare una sfera con 35 segmenti [2x11 (larg. dente x n.denti) + 10x1 (n. spazi tra i denti) + 3 (manico)],  dimensionare poi la sfera in base alla vista TOP della foto oggetto importata in precedenza.

Creazione dei denti:
- Modificare la sfera con il comando "Edit Poly"
- tagliare la sfera orizzontalmente, basandosi sulla vista laterale;
- selezionare i poligoni da eliminare, alternando n.2 poligoni vicini (larg. dente), e un poligono (spazio da eliminare tra i denti).
- partendo dalla base del dente, selezionare entrambi i vertici estremi e scalare verso l'interno del dente, selezionare i vertici successivi (più in alto) e scalare sempre di più formando quasi un cono.

Creazione del buco centrale:
- Vista TOP
- rendere l'oggetto trasparente (ALT+X)
- selezionare tutti i poligoni che formano il foro centrale (basandosi all'immagine di riferimento)
- eliminare i poligoni selezionati

## 2. Creazione del manico
A questo punto dovremmo avere n.3 poligoni liberi tra due denti, ora si procede con la creazione del manico:

- selezionare il bordo più esterno e tenendo premuto SHIFT allungare il segmento
- sempre avendo la vista TOP, modificare i vertici dei dei nuovi poligoni in modo da seguire fedelmente la forma del manico

Creazione foro da appendere:
- creare nuovi loop con il comando "swift loop", questi devono essere posizionati in base al foro dell'immagine
- modificare i vertici dei loop creati in modo da formare il foro
- eliminare i poligoni 

## 3. Passaggi finali
- Dare spessore all'oggetto usando il comando "Shell"
- Arrotondare i denti ed il manico con il comando "TurboSmooth"
