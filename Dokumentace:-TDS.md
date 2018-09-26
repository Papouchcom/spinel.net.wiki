#### Hlavní části této stránky:  
* [Základní příklad použití](#z%C3%A1kladn%C3%AD-p%C5%99%C3%ADklad-pou%C5%BEit%C3%AD)

#### Může se hodit: 
* [Dokumentace společných funkcí protokolu Spinel](https://github.com/Papouchcom/spinel.net/wiki/Dokumentace:-Spole%C4%8Dn%C3%A9-funkce) - většinu těchto funkcí umí i displeje TDS
* [Dokumentace funkce `SendAndReceive()`](https://github.com/Papouchcom/spinel.net/wiki/Spinel:-Ostatn%C3%AD-instrukce), kterou můžete snadno začít používat vlastní instrukce nebo ty, které nejsou v naší knihovně implementovány.  

# Základní příklad použití
Nejjednodušší příklad pro 6-místný displej. C# WPF aplikace s TextBoxem a tlačítkem Zobrazit.  
```c#
using Papouch.Communication;
using Papouch.Spinel.Spinel97;
using Papouch.Spinel.Spinel97.Device.Tds;
using System;
using System.Windows;

namespace TestApp
{
    public partial class MainWindow : Window
    {
        private ICommunicationInterface ci;
        public Tds MyDevice;

        public MainWindow()
        {
            InitializeComponent();

            // Příklad pro TDS ("sériový port" RS485):
            ci = new CiSerialPort();
            ci.ConfigString = "provider=SERIAL_PORT;PortName=COM4;BaudRate=9600;";

            // Příklad pro TDS na adrese 192.168.1.124 s datovým portem 10001:
            // Upozornění: TDS musí být v režimu TCP server!
            //ci = new CiTcpClient();
            //ci.ConfigString = "provider=TCP_CLIENT;Host=192.168.1.124;Port=10001;";

            if (!ci.Open(true))
            {
                MessageBox.Show("Spojení se nepodařilo otevřít!");
                Application.Current.Shutdown();
            }

            // 0x31 je výchozí adresa z výroby
            // 0xFE je univerzální adresa pokud je na lince jen jedno zařízení
            MyDevice = new Tds(ci, 0xFE);
            if (MyDevice == null)
            {
                MessageBox.Show("Zařízení se nepovedlo inicializovat!");
                Application.Current.Shutdown();
            }
        }

        private void Show_Click(object sender, RoutedEventArgs e)
        {

            if (MyDevice.CmdGetHwInfo(out int SegCount, out int InCount, out int SnsCount))
                Console.WriteLine($"Počet znaků: {SegCount}");
            else
                Console.WriteLine("error");

            if ((SegCount == 6) && (TxtDisplay.Text.Length != 8))
            {
                MessageBox.Show("Pro šestimístný displej je očekáváno 8 znaků!");
                return;
            }
            else if ((SegCount == 4) && (TxtDisplay.Text.Length != 5))
            {
                MessageBox.Show("Pro čtyřmístný displej je očekáváno 5 znaků!");
                return;
            }

            if (MyDevice.CmdSetDataAscii(TxtDisplay.Text))
                Console.WriteLine($"ok");
            else
                Console.WriteLine("error");

        }
    }
}
```
...a definice jednoduchého rozhraní ve WPF: 
```xaml
<Window x:Class="TestApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:QuidoApp"
        mc:Ignorable="d"
        Title="TestApp" Height="152" Width="400" ResizeMode="NoResize">
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="2*" />
            <ColumnDefinition Width="1*" />
        </Grid.ColumnDefinitions>
        <TextBox x:Name="TxtDisplay" Text="123456:." HorizontalAlignment="Center" VerticalAlignment="Center" FontSize="12" TextWrapping="Wrap" Width="100px" />
        <Button Grid.Column="1" Content="Zobrazit" Margin="20" Click="Show_Click"/>
    </Grid>
</Window>
```

# Funkce
## `CmdGetHwInfo()` - zjištění typu hardwaru
Zjistí počet segmentovek, vstupů a teplotních senzorů, osazených na displeji.
#### Deklarace:
```c#
public bool CmdGetHwInfo(out int SegCount, out int InCount, out int SnsCount)
```
`SegCount` počet segmentovek displeje (většinou 4 nebo 6).  
`InCount` počet digitálních vstupů displeje (většinou 4).  
`SnsCount` počet vstupů pro externí teplotní senzor (většinou 1).  
#### Příklad:
```c#
if (MyDevice.CmdGetHwInfo(out int SegCount, out int InCount, out int SnsCount))
{
    Console.WriteLine($"Počet segmentovek: {SegCount}");
    Console.WriteLine($"Počet vstupů: {InCount}");
    Console.WriteLine($"Počet vstupů pro teplotní senzor: {SnsCount}");
}
else
    Console.WriteLine("error");
```
#### Výstup pro diplej TDS57-6: 
> Počet segmentovek: 6  
> Počet vstupů: 4  
> Počet vstupů pro teplotní senzor: 1  

## `CmdSetDataAscii()` - zobrazení řetězce
Zobrazení dat na displeji - vstupem je string.
#### Deklarace:
```c#
public bool CmdSetDataAscii(string ascii)
```
`ascii` řetězec dat k zobrazení na displeji. 5 znaků pro čtyřmístný displej, 8 znaků pro šestimístný. Formátování řetězce je popsáno v dokumentaci displeje.  
#### Příklad:
```c#
// Zobrazení řetězce 12:34.56 na 6-místném displeji
if (MyDevice.CmdSetDataAscii("123456:."))
    Console.WriteLine($"ok");
else
    Console.WriteLine("error");
```
#### Výstup: 
> ok  
