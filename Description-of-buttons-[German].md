## Erklärung der Buttons im Hauptmenü
### Status of Trade Sets
Dieser Button zeigt dir alle eingerichteten Trade Sets. 

Ein Trade Set ist nichts weiter als eine Sammlung von buy und sell Orders und optional einem Stopp loss, die du alle für einen bestimmten Coin ausführen willst (z.B kaufe 2 ETH für 500 USD, dann verkaufe 1 ETH bei 520 USD und 1 ETH bei 550 USD, aber verkaufe alles wenn der Preis unter 479 USD geht (=stop loss)). 

Jedes Trade Set wird in einer separaten Nachricht gepostet, und jede dieser Nachrichten hat darunter dazugehörige Buttons, über die du das Trade Set editieren, sofort verkaufen und/oder löschen kannst.

### New Trade Set 
Dieser Button richtet mit dir im Dialog ein neues Trade Set ein. Zuerst wirst du nach der Börse gefragt (es werden nur Börsen angezeigt für die du den API Key hinterlegt hast) auf der du handeln willst, und dann nach dem Trading Pair (z.B. XLM/BTC). Daraufhin wird ein neues, inaktives Trade Set eingerichtet, das du über die erschienen Buttons mit beliebig vielen buy (Add buy level) und sell Orders (Add sell level) füllen kannst, sowie einen Stop loss setzen und eine Anzahl des Coins angeben kannst, die du schon gekauft hast und mitnutzen willst in dem Set. Auch die Möglichkeit eines timed buys wird abgefragt, während du ein neues buy level einrichtest. Timed buy bedeutet nichts anderes als, "setze die buy Order erst ab wenn die tageskerze über dem Wert X geschlossen hat".

### Check Balance
Unter Check Balance kannst du die Anzahl an Coins checken, die du auf einer Börse hast. Auch hier werden natürlich nur Börsen angezeigt, für die du den API Key hinterlegt hast )

### Add/update exchanges (APIs.json)
Mit diesem Button kannst du neue exchange keys aus der APIs.json einladen, ohne den Bot neu starten zu müssen.

### Settings
In den Settings gibt es drei Buttons:
- _Define your fiat_ : Damit richtest du ein, was deine Fiat currency ist (zb USD). Dies ist für den zweiten Button wichtig und evt. für Features, die noch nicht eingebaut sind. Du kannst auch mehrere Fiat currencies angeben falls eine Börse die erste currency nicht hat kann sie dann die zweite nutzen und so weiter. 
- _Toggle showing gain/loss in baseCurrency or fiat_ : Normalerweise wird dir der aktuelle Profit eines trades in der Basis Währung angezeigt (bei XLM/BTC wäre das BTC). Mit diesem Button kannst du aber auch einstellen, dass dir der Profit in Fiat (also z.B. USD) umgerechnet wird, falls die jeweilige Börse einen Umrechnungskurs besitzt (im Beispiel also BTC/USD oder USD/BTC).
- _Stop bot_ : Damit machst du einen Notfallstopp des Bots. Dies sollte wirklich nur im Notfall gemacht werden, da du den Bot dann über Python wieder starten musst. Anmerkung: Der Knopf stoppt nur den Bot, dass dieser nichts mehr unternimmt, die schon gesetzten Orders bleiben aber, und müssten manuell gelöscht werden auf der Börse, falls dies wichtig ist.

### BotInfo
Unter BotInfo wird dir deine Version des Bots angezeigt, ggf. wirst du darüber informiert, dass es eine aktuellere Version gibt, und du hast die Möglichkeit zu spenden :-)