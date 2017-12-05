# Beschreibung

Dieses ist die Fortsetzung des Mods MoreRealistic GearboxAddon für LS13. Seit LS15 funktioniert er sogar ohne MoreRealistic.

Nicht jeder Traktor hat ein stufenloses Getriebe. Und selbst die stufenlosen Getriebe sind nicht so einfach aufgebaut wie das FS17 Standardgetriebe. Dieser Mod fügt auf Basis der Konfigurationsdatei gearboxAddonConfig.xml den dort konfigurierten Traktoren nachträglich eine Gangschaltung hinzu. Dabei können ganz unterschiedliche Getriebe simuliert werden. Es gibt klassische Getriebe mit Gängen, ein oder zwei Gruppen und den Rückwärtsgängen als Gang, in der ersten oder zweiten Gruppe oder als Wendeschaltung. Wenn man die Schaltzeit auf (knapp über) null verkürzt, dann wird daraus leicht ein Lastschaltgetriebe. In modernen Traktoren werden die Lastschaltstufen dann oft auch automatisch geschaltet.

Neben normalen Stufengetrieben werden auch stufenlose Getriebe unterstützt. Es gibt Modelle mit ein oder zwei Gängen wie bei Fendt Vario. Andere Modelle kombinieren vier automatisch geschaltete mechanische Gänge mit einem stufenlosen hydrostatischen Antrieb. Alle diese stufenlosen Getriebe haben gemeinsam, dass sich der Wirkungsgrad ja nach Übersetzung recht stark ändert.

Zusätzlich gibt es die Modi AllAuto und ECO. Im ECO-Modus steht zwar das maximale Drehmoment, aber nur 90% der Leistung zur Verfügung. Im ECO-Modus ist die Drehzahl bei eingeschalteter Zapfwelle niedriger (50% anstatt 75%) und es wird etwas schneller hoch geschaltet. Im AllAuto-Modus werden Gänge, Gruppen (nur erstes Gruppengetriebe) und Kupplung automatisch gesteuert. In diesem Modus fährt auch der Helfer mit dem Getriebe des GearboxAddons. Schließlich gibt es in Version 1.3 eine andere Steuerung für die manuelle Kupplung mit nur noch einer Taste. Diese teilautomatische Kupplung richtet sich vor allem an Lenkradfahrer, da ein echtes Kupplungspedal in LS15 nicht richtig unterstütz wird.

## Tempomat

Schaut man sich Videos zur Bedienung moderner Traktoren an, dann wird die Geschwindigkeit häufig über einen Tempomaten gesteuert. Die Einstellung der jeweiligen Geschwindigkeit in Landwirtschafts-Simulator 2015 ist sicher einfacher als in der vorherigen Version geworden. Leider fiel dem aber das Umstellen zwischen verschiedenen Geschwindigkeiten zum Opfer. 

Als Lösung habe gibt es nun mit der Taste 4 einen Umschalter auf zwei weitere Geschwindigkeiten. So kann man den Tempomaten auf die richtige Geschwindigkeit zum Arbeiten einstellen. Da passt in der Regel die Maximalgeschwindigkeit, da der Landwirtsschafts-Simulator ja automatisch die jeweilige Geschwindigkeit an das Arbeitsgerät anpasst. Spätesten beim Wenden am Ende des Felds passt es dann aber nicht mehr. Hebt man das Arbeitsgerät aus, will der Traktor gleich auf Maximalgeschwindigkeit beschleunigen. Dabei will man beim Wenden aber eigentlich doch langsamer und nicht schneller fahren! Daher ist die zweite Geschwindigkeit mit 10 km/h voreingestellt. Man kann die aktuelle Tempomat-Geschwindigkeit wie gehabt mit den Tasten 1 und 2 selber anpassen.

Außerdem hat es mich gestört, dass der Traktor beim Einschalten des Tempomaten oder beim Wechseln der Geschwindigkeit immer mit voller Kraft beschleunigt und abbremst. Daher kann man die positive und negative Beschleunigung einstellen. Damit wird lediglich die Beschleunigung über den Tempomaten begrenzt. Es steht trotzdem noch die volle Leistung zur Verfügung.

Das GearboxAddon speichert die zwei weiteren Tempomat-Geschwindigkeiten zum Fahrzeug ab.

## Helfer und Courseplay

Falls der Traktor ein vollautomatisches oder stufenloses Getriebe hat, dann funktioniert es in der Regel auf zusammen mit dem Helfer und Courseplay. Alle anderen Getriebe werden automatisch abgeschaltet sobald man einen Helfer einstellt oder Courseplay verwendet. Beim Deaktivieren des Helfers oder von Courseplay schaltet sich das Getriebe wieder automatisch ein. Bei einigen wenigen Fahrzeugen, z.B. dem MAN, empfiehlt es sich auf hügeligen Karten das Getriebe vor dem Start von Courseplay trotzdem auszuschalten. Die langen Schaltzeiten bringen am Berg das Getriebe durcheinander.

## Mähdrescher und Feldhäcksler

Für Mähdrescher und Feldhäcksler kann man die Leistungsaufnahme festlegen. Es gibt einen Überlastungsschutz. Wird zu viel Leistung fürs Dreschen oder Häckseln benötigt, dann fährt das Fahrzeug entsprechend langsamer.

## Konfigurierte Fahrzeuge

Für die meisten Traktoren im Landwirtschats Simulator gibt es bereits eine Konfiguration und geänderte Motordaten. Die geänderten Motordaten wirken sich allerdings nur bei eingeschaltetem Getriebe aus. Zusätzlich sind auch schon für einige Mods Konfigurationen im GearboxAddon hinterlegt. 

