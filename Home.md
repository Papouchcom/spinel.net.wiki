#### Nepřehlédněte: 
* [I/O moduly Quido](https://github.com/Papouchcom/spinel.net/wiki/Dokumentace:-Quido): dokumentace a příklad aplikace  
* [Senzory THT2 a TH2E](https://github.com/Papouchcom/spinel.net/wiki/Dokumentace:-THT2,-TH2E): dokumentace a příklad aplikace  
* [Teploměry TQS](https://github.com/Papouchcom/spinel.net/wiki/Dokumentace:-TQS): dokumentace a příklad aplikace  
* [Displeje TDS](https://github.com/Papouchcom/spinel.net/wiki/Dokumentace:-TDS): dokumentace a příklad aplikace  
* [Společné funkce protokolu Spinel](https://github.com/Papouchcom/spinel.net/wiki/Dokumentace:-Společné-funkce)
* [Spinel: Vlastní instrukce](https://github.com/Papouchcom/spinel.net/wiki/Spinel:-Ostatn%C3%AD-instrukce) - knihovnu Spinel.NET můžete použít i pro komunikaci s jinými zařízeními nebo pro využití funkcí, které nejsou v knihovně implementovány.
* Příklad jak [komunikovat v samostatném vlákně](https://github.com/Papouchcom/spinel.net/wiki/Jak-komunikovat-asynchronn%C4%9B)

## Changelog - přehled důležitých změn
#### 2023-09-11  
1. BugFix: Oprava parsování paketů z příchozích dat. ([commit](https://github.com/Papouchcom/spinel.net/commit/b76f69af160961392d02c0b82c8d485a31630be9))
2. Nová instrukce `CmdGetRuntime()`, která přečte dobu od zapnutí nebo restartu zařízení (v sekundách). ([commit](https://github.com/Papouchcom/spinel.net/commit/eff6c3b66861f098b1f57c5d7dfe2aed06999e73))
3. Přidána instrukce Quida `CmdGetIOCounts()` pro zjištění počtu vstupů, výstupů a teploměrů. ([commit](https://github.com/Papouchcom/spinel.net/commit/065250723e9d33e55beedb1bfc0e7a5b87db75e7))
4. Nejnovější verze knihovej je v /Latest. ([commit](https://github.com/Papouchcom/spinel.net/commit/4b6d0fa635e2ee5b39316208f2b73678a512a766))

#### 2018-09-21 ([commit](https://github.com/Papouchcom/spinel.net/commit/fe49ba79c2b3b873d32b9999f010a362b8e56c30))  
1. Přidána podpora pro novou generaci segmentových displejů TDS (TDS101-4, TDS101-6, TDS57-4, TDS57-6).

#### 2018-07-03 ([commit](https://github.com/Papouchcom/spinel.net/commit/f79074e6cff7bac02d18023711f73503bf9fa94f))  
1. Přidána podpora pro senzory měřicí teplotu, vlhkost a rosný bod THT2 (s RS485) a TH2E (s ethernetem). Instrukce pro měření a zjištění typu senzoru.

#### 2018-06-27 ([commit](https://github.com/Papouchcom/spinel.net/commit/216c1e8f39f675d0bcf4413132f67ca45b7536ba))  
1. Quido: Přidána funkce `CmdSetOutputs()` pro nastavení více výstupů najednou.

#### 2018-06-13 ([commit](https://github.com/Papouchcom/spinel.net/commit/8ae6d9bc23ab244645e808cc5635c7b25299f320))  
1. BugFix: Opraveno pořadí hodnot ve `SpinelDeviceSN`. Bylo prohozené typové a sériové číslo.
2. Přidány funkce pro adresování sériových zařízení, včetně funkce adresování pomocí sériového čísla.
3. Přidána podpora pro RS485 teploměry TQS3 a TQS4 - instrukce pro měření teploty.

#### 2018-06-12 ([commit](https://github.com/Papouchcom/spinel.net/commit/85684830c032f56a2f34c84736328f49a46fa3cf))  
1. Přidány funkce pro čtení a nastavení statusu zařízení.

#### 2018-06-11 ([commit](https://github.com/Papouchcom/spinel.net/commit/de677f7f74b370f9f0695a0e1eae954e4b4b5896))  
1. Přidána funkce měření teploty `CmdGetTemperature`.

#### 2018-06-08 ([commit](https://github.com/Papouchcom/spinel.net/commit/b35500958095c3f34fb1b7f39e1dff9504ef3868))  
1. BugFix: Pokud nebyl definován event `EventSpinelPacketReceive`, nevyvolaly se ani eventy `EventQuidoInputsChange` a `EventQuidoInputChange`.
2. New: Do `Papouch.Spinel.Spinel97` přidán výčet možných potvrzení odpovědi od Quida (ACK).

#### 2018-05-24
1. Umístění projektu sem na GitHub.

#### 2017-11-09 ([commit](https://github.com/Papouchcom/spinel.net/commit/018f97c5c4020ebbf731dd8346f9c4561b071356))
1. Přidána funkce pro čtení sériového čísla `CmdGetSN`.
2. Příklad použití funkce `CmdGetSN` doplněn do ukázkové aplikace `QuidoDemo_CS`.

#### 2017-10-10 ([commit](https://github.com/Papouchcom/spinel.net/commit/33657afebbe504efdb4689f09156dc8fbcf1f88c))
1. Přidání ukázkového projektu pro VB.NET `QuidoDemo_VB.NET` (kopie projektu pro C#).
2. Přejmenování ukázkového projektu pro C# `QuidoDemo_CS.NET`.

#### 2017-06-04 ([commit](https://github.com/Papouchcom/spinel.net/commit/3b2d7ddea99ee286e6f93d36535c86146537c7f6))
1. Doplnění funkce `CmdGetOutputs` (`Papouch.Spinel.Spinel97.Device.Quido`).  
2. Přejmenování funkce `CmdSetRele` na `CmdSetOutput`.  
3. Rozšíření funkce `CmdSetOutput` o možnost nastavení stavu na určitou dobu.  
4. Rozšíření ukázkového projektu `QuidoDemo` o čtení stavu výstupů.  
5. Úprava demo projektu - konfigurace připojení.  
