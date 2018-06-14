**Knihovnu je možné pohodlně použít pro komunikaci i s jinými zařízeními, která používají protokol Spinel** (formát 97). Níže uvedený příklad ukazuje, jak Quido.NET použít pro sestavení vlastní instrukce v protokolu Spinel a jak zpracovat odpověď. Příklad je předveden na instrukci **Měření teploty** (kód `0x51`), kterou umí [I/O moduly Quido](https://www.papouch.com/cz/website/mainmenu/clanky/vyberte-si/io-pro-ethernet-usb-rs485-rs232/).  
  
Podrobný popis instrukcí, včetně funkčních kódů je v dokumentacích, které jsou volně dostupné u jednotlivých zařízení na [papouch.com](https://www.papouch.com).
  
Níže uvedený příklady používá objekt `MyDevice` tak, jak je definován v _Základních příkladech použití_, které jsou uvedeny u jednotlivých zařízení ([příklad pro Quido zde](https://github.com/Papouchcom/quido.net/wiki/Dokumentace:-Quido#z%C3%A1kladn%C3%AD-p%C5%99%C3%ADklad-pou%C5%BEit%C3%AD)).
## `SendAndReceive()` - vlastní instrukce protokolu Spinel
```c#
byte inst = 0x51;       // Instrukční kód (INST) - měření teploty
byte[] data = { 0x01 }; // Data instrukce (DATA) - číslo teploměru
string txt;

PacketSpinel97 txPacket = new PacketSpinel97(inst, data);

if (MyDevice.SendAndReceive(ref txPacket, out PacketSpinel97 rxPacket))
{
    if (rxPacket.INST == (int)Papouch.Spinel.Spinel97.ResponseACK.AllIsOk) 
    {
        // Data odpovědi převede na řetězec
        txt = BitConverter.ToString(rxPacket.SDATA);
        Console.WriteLine($"Response is Ok.\nHex DATA bytes: {txt}");

        // Příklad převodu získané hodnoty na výslednou teplotu
        float temp = (float)(rxPacket.SDATA[1] * 256 + rxPacket.SDATA[2]) / 10;
        Console.WriteLine($"Current temperature is {temp} °C");
    }
    else
        // Při chybě vypíše kód chyby
        Console.WriteLine($"Response code: {(ResponseACK)rxPacket.INST}");
}
```
#### Příklad výstupu z výše uvedeného kódu:  
> Response is Ok.  
> Hex DATA bytes: 01-01-53  
> Current temperature is 33,9 °C  