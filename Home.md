## Changelog - přehled důležitých změn
#### 2018-05-24
1. Umístění projektu sem na na GutHub.

#### 2017-11-09 ([commit](https://github.com/Papouchcom/quido.net/commit/018f97c5c4020ebbf731dd8346f9c4561b071356))
1. Přidána funkce pro čtení sériového čísla - "CmdGetSN".
2. Příklad použití funkce "CmdGetSN" doplněn do ukázkové aplikace "QuidoDemo_CS".

#### 2017-10-10 ([commit](https://github.com/Papouchcom/quido.net/commit/33657afebbe504efdb4689f09156dc8fbcf1f88c))
1. Přidání ukázkového projektu pro VB.NET "QuidoDemo_VB.NET" (kopie projektu pro C#).
2. Přejmenování ukázkového projektu pro C# "QuidoDemo_CS.NET".

#### 2017-06-04 ([commit](https://github.com/Papouchcom/quido.net/commit/3b2d7ddea99ee286e6f93d36535c86146537c7f6))
1. Doplnění funkce "CmdGetOutputs" (Papouch.Spinel.Spinel97.Device.Quido).  
2. Přejmenování funkce "CmdSetRele" na "CmdSetOutput".  
3. Rozšíření funkce "CmdSetOutput" o možnost nastavení stavu na určitou dobu.  
4. Rozšíření ukázkového projektu "QuidoDemo" o čtení stavu výstupů.  
5. Úprava demo projektu - konfigurace připojení.  


## Jak do projektu přidat referenci na knihovny Quido.NET?
1. Stáhněte si do počítače repozitář Quido.NET odsud z GitHubu.
2. Ve Vašem projektu si pomocí menu _Project > Add reference > Browse..._ vložte referenci na DLL soubory z adresáře Latest: [Papouch.Comunication.dll](https://github.com/Papouchcom/quido.net/raw/master/Latest/Papouch.Comunication.dll), [Papouch.Quido.dll](https://github.com/Papouchcom/quido.net/raw/master/Latest/Papouch.Quido.dll) a [Papouch.Utils.dll](https://github.com/Papouchcom/quido.net/raw/master/Latest/Papouch.Utils.dll) (všem souborům se při přidání automaticky nastaví vlastnost Copy Local na true, takže soubory budou vždy "přibaleny" k projektu).
3. V záhlaví souborů, kde budete knihovny používat bude potřeba vložit některé z těchto direktiv:
```c#
using Papouch.Communication;
using Papouch.Spinel;
using Papouch.Utils;
```
