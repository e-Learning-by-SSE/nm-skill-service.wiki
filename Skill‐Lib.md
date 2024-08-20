Der Pfadplanungsalgorithmus wird in einer separaten Bibliothek entwickelt: https://github.com/e-Learning-by-SSE/nm-skill-lib.

# Aufbau

# Einbindung
Derzeit ist die Bibliothek noch als Git Sub-Module eingebunden. Das bedeutet, dass wenn das Projekt ausgecheckt wird, die Bibliothek direkt mir ausgecheckt werden kann in dem man beim Klonen die Option "recursive Checkout" auswählt.

Insofern es Änderungen in der Bibliothek gibt, muss die entsprechende Revision (Branch / Hash) in dr Bibliothek gepullt werden und anschließend im Service-Projekt gepusht werden, damit im Release dieser Stand verwendet wird.

Zukünftig soll automatisch ein NPM-Package gebaut und releast werden. Dann könnte die passende Version über `npm` bezogen werden. Dafür wird dann für GitHub aber auch ein Token benötigt, mit dem man lesend auf Packages zugreifen kann.