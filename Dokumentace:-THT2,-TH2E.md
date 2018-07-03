#### Hlavní části této stránky:  
* [Základní příklad použití](#z%C3%A1kladn%C3%AD-p%C5%99%C3%ADklad-pou%C5%BEit%C3%AD)
* [Dokumentace funkcí](#funkce)

#### Může se hodit: 
* [Dokumentace společných funkcí protokolu Spinel](https://github.com/Papouchcom/spinel.net/wiki/Dokumentace:-Spole%C4%8Dn%C3%A9-funkce) - většinu těchto funkcí umí i senzory THT2 a TH2E
* [Dokumentace funkce `SendAndReceive()`](https://github.com/Papouchcom/spinel.net/wiki/Spinel:-Ostatn%C3%AD-instrukce), kterou můžete snadno začít používat vlastní instrukce nebo ty, které nejsou v naší knihovně implementovány.  

# Základní příklad použití
Nejjednodušší příklad C# WPF aplikace s tlačítkem Měřit.  
```c#
using Papouch.Communication;
using Papouch.Spinel.Spinel97;
using Papouch.Spinel.Spinel97.Device.Tht2Th2e;
using System;
using System.Windows;

namespace TestApp
{
    public partial class MainWindow : Window
    {
        private ICommunicationInterface ci;
        public Tht2Th2e MyDevice;

        public MainWindow()
        {
            InitializeComponent();

            // Příklad pro THT2 ("sériový port" RS485):
            ci = new CiSerialPort();
            ci.ConfigString = "provider=SERIAL_PORT;PortName=COM4;BaudRate=9600;";

            // Příklad pro TH2E na adrese 192.168.1.124 s datovým portem 10001:
            // Upozornění: TH2E musí být v režimu TCP server!
            //ci = new CiTcpClient();
            //ci.ConfigString = "provider=TCP_CLIENT;Host=192.168.1.124;Port=10001;";

            if (!ci.Open(true))
            {
                MessageBox.Show("Spojení se nepodařilo otevřít!");
                Application.Current.Shutdown();
            }

            // 0x31 je výchozí adresa z výroby
            // 0xFE je univerzální adresa pokud je na lince jen jedno zařízení
            MyDevice = new Tht2Th2e(ci, 0xFE);
            if (MyDevice == null)
            {
                MessageBox.Show("Zařízení se nepovedlo inicializovat!");
                Application.Current.Shutdown();
            }
        }

        private void Measure_Click(object sender, RoutedEventArgs e)
        {
            ResponseACK MeasureAck = MyDevice.CmdGetMeasure(out Tht2Th2e.MeasuredValues values);
            string output = "";
            if (MeasureAck == ResponseACK.AllIsOk)
            {
                output += $"Statusy teploty: {values.TemperatureStatus} \n";
                if (values.TemperatureStatus.HasFlag(Tht2Th2e.FlagsStatus.Valid))
                    output += $"Teplota: {values.Temperature:0.0} ° \n";

                output += $"Statusy vlhkosti: {values.HumidityStatus} \n";
                if (values.HumidityStatus.HasFlag(Tht2Th2e.FlagsStatus.Valid))
                    output += $"Vlhkost: {values.Humidity:0.0} % \n";

                output += $"Statusy rosného bodu: {values.DewPointStatus} \n";
                if (values.DewPointStatus.HasFlag(Tht2Th2e.FlagsStatus.Valid))
                    output += $"Rosný bod: {values.DewPoint:0.0} ° \n";
            }
            else
                output += $"Chyba: {MeasureAck}";

            TxtOutput.Text = output.Trim();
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
        <TextBox x:Name="TxtOutput" Text="?" HorizontalAlignment="Stretch" VerticalAlignment="Stretch" HorizontalContentAlignment="Center" VerticalContentAlignment="Center" FontSize="12" />
        <Button Grid.Column="1" Content="Měřit" Margin="20" Click="Measure_Click"/>
    </Grid>
</Window>
```

# Funkce
## `CmdGetMeasure()` - měření
Provede jeden odměr aktuálních hodnot ze senzoru.
#### Deklarace:
```c#
public ResponseACK CmdGetMeasure(out MeasuredValues values)
```
`values` Třída `MeasuredValues` se statusy a hodnotami jednotlivých veličin.  
#### Příklad:
```c#
ResponseACK MeasureAck = MyDevice.CmdGetMeasure(out Tht2Th2e.MeasuredValues values);
string output = "";
if (MeasureAck == ResponseACK.AllIsOk)
{
    output += $"Statusy teploty: {values.TemperatureStatus} \n";
    if (values.TemperatureStatus.HasFlag(Tht2Th2e.FlagsStatus.Valid))
        output += $"Teplota: {values.Temperature:0.0} ° \n";

    output += $"Statusy vlhkosti: {values.HumidityStatus} \n";
    if (values.HumidityStatus.HasFlag(Tht2Th2e.FlagsStatus.Valid))
        output += $"Vlhkost: {values.Humidity:0.0} % \n";

    output += $"Statusy rosného bodu: {values.DewPointStatus} \n";
    if (values.DewPointStatus.HasFlag(Tht2Th2e.FlagsStatus.Valid))
        output += $"Rosný bod: {values.DewPoint:0.0} ° \n";
}
else
    output += $"Chyba: {MeasureAck}";

Console.WriteLine(output.Trim());
```
#### Výstup pro senzor TH3X (měří teplotu, vlhkost a rosný bod): 
> Statusy teploty: Valid  
> Teplota: 23,9 °  
> Statusy vlhkosti: Valid  
> Vlhkost: 30,4 %  
> Statusy rosného bodu: Valid  
> Rosný bod: 5,5 °  
#### Výstup pro senzor DS (měří jen teplotu): 
> Statusy teploty: Valid, UnderLimit  
> Teplota: 24,1 °  
> Statusy vlhkosti: None  
> Statusy rosného bodu: None  
#### Pokud je odpojený senzor:  
> Chyba: DeviceMalfunction  

## `CmdGetSensorType()` - zjištění typu připojeného senzoru
Vrací typ připojeného senzoru. (Nejedná se o autodetekci typu aktuálně připojeného senzoru. Typ senzoru se detekuje jen při zapnutí, resp. po resetu.)
#### Deklarace:
```c#
public ResponseACK CmdGetSensorType(out SensorType sensor)
```
`sensor` Typ senzou, který byl detekován při zapnutí. Výčet možností: None, TH15, DS, TH3X, TMP, Other
#### Příklad:
```c#
if (MyDevice.CmdGetSensorType(out Tht2Th2e.SensorType sensor) == ResponseACK.AllIsOk)
    Console.WriteLine(sensor.ToString());
else
    Console.WriteLine("error");
```
#### Výstup: 
> TH3X  