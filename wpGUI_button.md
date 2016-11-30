## Funktion
Der Button ist, wie der Name an sich schon sagt, ein Knopf - Element. Klickt man auf diesen drauf, gibt er über die Callback - Funktion die Information zurück, dass er gedrückt wurde.

## Spezifikation
* **Buttons haben eine Mindestgröße** <br>
Min. Größe = Textbreite <br>
ist der Text breiter als der Button, wird beim **Anlegen** oder **Updaten** des Buttons die Mindestbreite überprüft

* **Buttons sind bei Animationsstufe Inactive 20 pixel schmäler als die angegebene Breite** <br>
dieser Fall trifft zu, wenn die Button - Animationen aktiviert sind <br>
die Deaktivierung kann in den wpGUI_settings durchgeführt werden

* **Texte** <br>
die Buttons müssen min. 1 Buchstaben oder eine Zahl enthalten

## Values

* text$
* textAllignment
* positionX
* positionY
* length
* width
* callback$ 

## ToDo
1. **Bilder möglich statt Textinformationen** <br>
in diesem Fall werden Texte alternativ darüber geschrieben, falls diese vorhanden sind

## Ticket - Liste

https://github.com/wpshadow/towerDefence/issues/1