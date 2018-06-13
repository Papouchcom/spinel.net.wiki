#### Hlavní části této stránky:  
* [Teploměr](#teploměr) - měření teploty

Níže uvedené příklady používají objekt `MyDevice` tak, jak je definován v [Základním příkladu použití](https://github.com/Papouchcom/quido.net/wiki/Z%C3%A1kladn%C3%AD-p%C5%99%C3%ADklad-pou%C5%BEit%C3%AD). Funkce, které nejsou v knihovně implementovány můžete snadno sestavit pomocí [této funkce `SendAndReceive()`](https://github.com/Papouchcom/quido.net/wiki/Spinel:-Ostatn%C3%AD-instrukce).  

# Teploměr
## `CmdGetTemperature()` - měření teploty
#### Deklarace:
```c#
public Boolean CmdGetTemperature(out float temp)
```
`temp` Aktuálně naměřená teplota. Pokud z nějakého důvodu není aktuální teplota dostupná, vrací se konstanta `float.NaN`. Přesnost teploty je většinou 0,5 °C. Detailní informace o přesnosti jsou v dokumentaci zařízení.  
#### Příklad:
```c#
if (MyDevice.CmdGetTemperature(out float temp))
{
    Console.WriteLine($"Current temperature is {temp} °C");      // Výpis teploty bez zaokrouhlení
    Console.WriteLine($"Current temperature is {temp:0.0} °C");  // Výpis teploty se zaokrouhlením na formát 0.0
}
else
{
    MessageBox.Show("Temperature is not available.");
}
```
#### Výstup: 
> Current temperature is 27,78125 °C  
> Current temperature is 27,8 °C  