   # Terminale
Interprete comandi
   /      \
interni esterni
Shell script
for nome [in parole];do …;done
for nome in …
do
echo $nome
done
nano nome.sh
source nome.sh
le virgolette “” servono per poter stampare 2 parole senza farle contare come di frasi diverse
es:
for nome in “Mario Bianchi”
do
echo $nome
done
risultato:
Mario Bianchi
senza virgolette:
Mario
Bianchi