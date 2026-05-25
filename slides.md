---
theme: seriph
layout: cover
background: C:\Users\Riana\Downloads\bru-no-tab-2510526.jpg
hideInToc : true
---
# Karteikarten 


---

# Aufbau
![alt text](./assets/img1.png)
![alt text](./assets/image.png)


---

# Gestaltung

![alt text](./assets/img7.png)


---

# MainPage

```csharp
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:viewmodels="clr-namespace:Karteikarten.Core.ViewModels;assembly=Karteikarten.Core"
             x:DataType="viewmodels:MainViewModel"
             x:Class="Karteikarten.Gui.MainPage">

    <Grid RowDefinitions="Auto,Auto,Auto, auto, auto" Padding="100"
           RowSpacing="5" ColumnDefinitions="Auto,Auto,Auto,Auto, auto, *">
        <Picker x:Name="picker" Title="Such dir das gewollte Fach aus"  Grid.Row="0" Margin="20" SelectedItem="{Binding Auswahl}">
            <Picker.ItemsSource>
                <x:Array Type="{x:Type x:String}">
                    <x:String>Englisch</x:String>
                    <x:String>Deutsch</x:String>

                </x:Array>
            </Picker.ItemsSource>
        </Picker>
        <Border StrokeShape="RoundRectangle 40,40,40,40" Grid.Row="1" Grid.ColumnSpan="2">
            <Label Padding="150" Text="{Binding Inhalt}" TextColor="Black" FontSize="Medium" Grid.Row="1" FontAttributes="Bold" BackgroundColor="DarkGoldenrod" 
               HorizontalTextAlignment="Center" Margin="20" />
        </Border>
        <Picker x:Name="emojis" Title="Such dir das gewollte Motivationsemoji aus"  Grid.Row="0" Margin="20" Grid.Column="2"  SelectedItem="{Binding Emoji}"    >
            <Picker.ItemsSource>
                <x:Array Type="{x:Type x:String}">
                    <x:String>😝</x:String>
                    <x:String>😆</x:String> 
                </x:Array>
            </Picker.ItemsSource>
        </Picker>
        <Button Text="Emoji speichern" Grid.Row="2" Margin="10" Command="{Binding SpeichernCommand}" Grid.Column="3" BackgroundColor="Chocolate" />
        <Label Text="{Binding Emoji }" Grid.Row="1" Grid.Column="2" FontSize="300" HorizontalTextAlignment="Center" />
        <Button Text="Drücken Sie hier um die Lösung anzuzeigen" Grid.Row="2" Margin="10" Command="{Binding UmdrehenCommand}" Grid.Column="2" />
        <Button Text="Drücken Sie hier um zur nächsten Karteikarte zu gehen" Grid.Row="2" Margin="10" BackgroundColor="DarkViolet" Grid.Column="1" 
                Command="{Binding NaechstesWortCommand}"/>
        <Button Text="Drücken Sie hier um zur vorherige Karteikarte zu gehen" Grid.Row="2" Margin="10" BackgroundColor="Aquamarine" Grid.Column="0" 
                Command="{Binding VorherigesWortCommand}"/>


    </Grid>
        

</ContentPage>

```

---

# Models u. Services

![alt text](./assets/img6.png)

```csharp
namespace Karteikarten.Data.Models
{
    public class Entry
    {
        public string English { get; set; } = String.Empty;
        public string German { get; set; } = String.Empty;

        public Entry(string english, string german)
        {
            this.English = english;
            this.German = german;
        }
    }
}
```

---

# Services

## Schnittstelle IRepository

```csharp
namespace Karteikarten.Data.Services
{
    public interface IRepository
    {
        List<Entry> EEintrag();

        List<Entryd> DEintrag();

    }
}
```

```csharp
  public class XMLRepository : IRepository
  {
      private XElement _rootElement;
      private string _filename = "Vokabeln.xml";



      public XMLRepository()
      {
          _rootElement = XElement.Load(_filename);
      }

      public List<Entry> EEintrag()
      {
          var result = new List<Entry>();

          var entries = _rootElement.Descendants("entry")
              .Select(e => e.Element("eintrag"))
              .Where(x => x != null);

          foreach (var eintrag in entries)
          {
              var englisch = (string)eintrag.Attribute("englisch") ?? string.Empty;
              var deutsch = (string)eintrag.Attribute("deutsch") ?? string.Empty;
              result.Add(new Entry(englisch, deutsch));
          }

          return result;
      }
```

---

# MainviewModel

# Unsere Eigenschaften

```csharp
public partial class MainViewModel : ObservableObject
{
    private IRepository _repository;
    private IEmojiRepository _emojiRepository;
 
    private List<Entry> _vokabeln;
    private List<Entryd> _stilmittel;
    private List<Emojis> _emojis;

    [ObservableProperty]
    private string _auswahl = string.Empty;

    [ObservableProperty]
    private string _emoji = "";

    [ObservableProperty]
    private string _inhalt = string.Empty;

    [ObservableProperty]
    private bool _knopfGeklickt = false;

    private int _currentIndex = 0;
```

---

# Daten aus der XML ins MainViewModel

```csharp
[RelayCommand]
private void Speichern()
{
    _emojiRepository.Add(new Emojis
    {
        value = Emoji,
        datum = DateTime.Now
    });

    Emoji = "";
}
public MainViewModel(IRepository repository, IEmojiRepository emojiRepository)
{
    
    _repository = repository;
    _emojiRepository = emojiRepository;

    
    _emojis = _emojiRepository.Emojiliste();
    
    
    Auswahl = "Englisch";
    LadeEnglisch();
}


private void LadeEnglisch()
{
    _vokabeln = _repository.EEintrag();
    _stilmittel = null;

    _currentIndex = 0;
    KnopfGeklickt = false;

    ZeigeEnglisch();
}
 private void ZeigeEnglisch()
 {
     if (_vokabeln == null || _vokabeln.Count == 0)
     {
         Inhalt = "Keine Vokabeln vorhanden";
         return;
     }

     var karte = _vokabeln[_currentIndex];

     if (KnopfGeklickt)
         Inhalt = karte.German;
     else
         Inhalt = karte.English;
 }
```

---

# Buttons
```csharp
    [RelayCommand]
    private void Umdrehen()
    {
        KnopfGeklickt = !KnopfGeklickt;

        if (Auswahl == "Englisch")
            ZeigeEnglisch();
        else
            ZeigeStilmittel();
    }

    [RelayCommand]
    private void NaechstesWort()
    {
        if (Auswahl == "Englisch")
        {
            if (_vokabeln == null || _vokabeln.Count == 0) return;

            _currentIndex++;
            if (_currentIndex >= _vokabeln.Count)
                _currentIndex = 0;

            KnopfGeklickt = false;
            ZeigeEnglisch();
        }
        else
        {
            if (_stilmittel == null || _stilmittel.Count == 0) return;

            _currentIndex++;
            if (_currentIndex >= _stilmittel.Count)
                _currentIndex = 0;

            KnopfGeklickt = false;
            ZeigeStilmittel();
        }
    }


    [RelayCommand]
    private void VorherigesWort()
    {
        if (Auswahl == "Englisch")
        {
            if (_vokabeln == null || _vokabeln.Count == 0) return;

            _currentIndex--;
            if (_currentIndex < 0)
                _currentIndex = _vokabeln.Count - 1;

            KnopfGeklickt = false;
            ZeigeEnglisch();
        }
        else
        {
            if (_stilmittel == null || _stilmittel.Count == 0) return;

            _currentIndex--;
            if (_currentIndex < 0)
                _currentIndex = _stilmittel.Count - 1;

            KnopfGeklickt = false;
            ZeigeStilmittel();
        }
    }
```




---

# Unsere Arbeitpakete

![img.png](./assets/img.png)

Das sind unsere Arbeitspakete, wir haben die Arbeit fair untereinander aufgeteilt.

---

# Arbeitszeiten

![img_1.png](./assets/img_1.png)



--- 

# Gant-Diagramm

![img_3.png](./assets/img_3.png)
![img_4.png](./assets/img_4.png)
Hier sieht man bis wann alles fertig sein musste.