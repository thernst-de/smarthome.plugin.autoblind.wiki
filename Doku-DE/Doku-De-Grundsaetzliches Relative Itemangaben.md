#Relative Item-Angaben#
Wenn bei den pluginspezifischen Attributen ("`as_*`") Item Ids angegeben werden müssen, so besteht die Möglichkeit, diese Item Ids relativ zum [[Objekt-Item|Doku-De-Grundkonfiguration-Objekt-Item]] anzugeben.
Relative Item-Angaben werden dadurch gekennzeichnet, dass sie mit einem oder mehreren Punkten ("`.`") beginnen. Ein Punkt steht dabei für die Id des Objekt-Items. Jeder weitere Punkt reduziert die Id des Objekt-Items um den jeweils letzten Teil.

Relative Item-Angaben können auch in [[Vorgabezuständen|Doku-De-Vorgabezustaende]] verwendet werden. Das zugehörige Objekt-Item ist dann jeweils das Objekt-Item, in dem der Vorgabezustand verwendet wird. Dadurch kann in Vorgabezuständen bereits auf Items verwiesen werden, die für jedes AutoBlind Objekt unterschiedlich sind.

Eine solche Angabe kann nur verwendet werden, wenn über ein Attribut ein Item angegeben werden muss. Wenn eine Item-Id als Zeichenkette benötigt wird (beispielsweise als Vergleichswert für "`as_value_laststate`"), kann die eval-Funktion "`get_relative_itemid`" verwendet werden.

##Beispiele##

Das zugehörige Objekt-Item hat die Id "`beispiel.raffstore1.automatik.rules`".

* "`.subitem`" wird zu "`beispiel.raffstore1.automatik.rules.subitem`"
* "`..subitem`" wird zu "`beispiel.raffstore1.automatik.subitem`"
* "`...subitem`" wird zu "`beispiel.raffstore1.subitem`"
* "`....subitem`" wird zu "`beispiel.subitem`"
* "`...subitem.subsubitem`" wird zu "`beispiel.raffstore1.subitem.subsubitem`"