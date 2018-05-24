## Jak do projektu přidat referenci na knihovny Quido.NET?
1. Stáhněte si do počítače repozitář Quido.NET odsud z GitHubu.
2. Ve Vašem projektu si pomocí menu _Project > Add reference > Browse..._ vložte referenci na DLL soubory z adresáře Latest: [Papouch.Comunication.dll](https://github.com/Papouchcom/quido.net/raw/master/Latest/Papouch.Comunication.dll), [Papouch.Quido.dll](https://github.com/Papouchcom/quido.net/raw/master/Latest/Papouch.Quido.dll) a [Papouch.Utils.dll](https://github.com/Papouchcom/quido.net/raw/master/Latest/Papouch.Utils.dll) (všem souborům se při přidání automaticky nastaví vlastnost Copy Local na true, takže soubory budou vždy "přibaleny" k projektu).
3. V záhlaví souborů, kde budete knihovny používat bude potřeba vložit některé z těchto direktiv:
```c#
using Papouch.Communication;
using Papouch.Spinel;
using Papouch.Utils;
```
