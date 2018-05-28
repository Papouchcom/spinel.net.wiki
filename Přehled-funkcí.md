Níže uvedené příklady používají objekt `quido` tak, jak je definován v [Základním příkladu použití](https://github.com/Papouchcom/quido.net/wiki/Z%C3%A1kladn%C3%AD-p%C5%99%C3%ADklad-pou%C5%BEit%C3%AD).  

## `CmdGetInfo()` - zjištění verze zařízení
#### Deklarace:
`public bool CmdGetInfo(out SpinelDeviceVersion version);`
#### Příklad:
```c#
if (quido.CmdGetInfo(out SpinelDeviceVersion ver))
    Console.WriteLine($"Description: {ver.Description}\nProductId: {ver.ProductId}\nHardwareId: {ver.HardwareId}\nFirmwareId: {ver.SoftwareId}");
else
    Console.WriteLine("CmdGetInfo: Error");
```
#### Výstup: 
> Description: Quido ETH 4/4  
> ProductId: 254  
> HardwareId: 3  
> SoftwareId: 35  