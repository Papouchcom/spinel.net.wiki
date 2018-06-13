**Nejjednodušší příklad C# WPF aplikace s tlačítky Sepnout a Rozepnout, která ovládají relé 3 na Quidu s Ethernetovým rozhraním.**  
(Komplexnější příklad aplikace v C# i VB.NET je k dispozici přímo v repozitáři v adresářích [QuidoDemo_CS.NET](https://github.com/Papouchcom/quido.net/tree/master/QuidoDemo_CS.NET) a [QuidoDemo_VB.NET](https://github.com/Papouchcom/quido.net/tree/master/QuidoDemo_VB.NET).)
```c#
using Papouch.Communication;
using Papouch.Spinel.Spinel97;
using System;
using System.Windows;

namespace QuidoApp
{
    public partial class MainWindow : Window
    {
        private ICommunicationInterface ci = null;
        public Papouch.Spinel.Spinel97.Device.Quido.Quido MyDevice;

        public MainWindow()
        {
            InitializeComponent();

            // Příklad pro Quido RS (se sériovým portem):
            //ci = new CiSerialPort();
            //ci.ConfigString = "provider=SERIAL_PORT;PortName=COM4;BaudRate=9600;";

            // Příklad pro Quido ETH na adrese 192.168.1.123 s datovým portem 10001:
            // Upozornění: Quido musí být v režimu TCP server!
            ci = new CiTcpClient();
            ci.ConfigString = "provider=TCP_CLIENT;Host=192.168.1.124;Port=10001;";

            if (!ci.Open(true))
            {
                MessageBox.Show("Spojení se nepodařilo otevřít!");
                Application.Current.Shutdown();
            }

            // 0xFE je univerzální adresa.
            MyDevice = new Papouch.Spinel.Spinel97.Device.Quido.Quido(ci, 0xFE);
            if (MyDevice == null)
            {
                MessageBox.Show("Zařízení se nepovedlo inicializovat!");
                Application.Current.Shutdown();
            }
        }

        private void OutputOn_Click(object sender, RoutedEventArgs e)
        {
            if (!MyDevice.CmdSetOutput(3, true))
                MessageBox.Show("Nedošlo k sepnutí výstupu 3");
        }

        private void OutputOff_Click(object sender, RoutedEventArgs e)
        {
            if (!MyDevice.CmdSetOutput(3, false))
                MessageBox.Show("Nedošlo k rozepnutí výstupu 3");
        }

    }
}
```
...jednoduchý XAML s tlačítky: 
```xaml
<Window x:Class="QuidoApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:QuidoApp"
        mc:Ignorable="d"
        Title="QuidoApp" Height="120" Width="300" ResizeMode="NoResize">
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>
        <Button Grid.Column="0" Content="Sepnout" Margin="20" Click="OutputOn_Click" />
        <Button Grid.Column="1" Content="Rozepnout" Margin="20" Click="OutputOff_Click"/>
    </Grid>
</Window>
```