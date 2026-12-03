# csharplearn

Mijn oefenrepo om C# te leren aan de hand van de tutorials op [Microsoft Learn](https://learn.microsoft.com/dotnet/csharp/), te beginnen met [A tour of C#](https://learn.microsoft.com/dotnet/csharp/tour-of-csharp/).

## Vereisten

- [.NET 11 SDK](https://dotnet.microsoft.com/download) (controleer met `dotnet --version`)

## Inhoud

```
.
├── csharp-learn.slnx          # solution met het project hieronder
├── helloworld.cs              # los C#-bestand (file-based app)
└── Csharplearn.App/
    ├── Csharplearn.App.csproj # consoleproject (net11.0)
    └── Program.cs             # Hello World met een klassieke Main-methode
```

Beide programma's printen een variant van "Hello, World", elk in een andere schrijfwijze:

| Bestand | Schrijfwijze |
| --- | --- |
| `Csharplearn.App/Program.cs` | Klassiek: een `class Program` met een `static void Main()` |
| `helloworld.cs` | Modern: *top-level statements* in één los bestand, zonder `.csproj` |

## Uitvoeren

**Het project:**

```bash
dotnet run --project Csharplearn.App
```

**Het losse bestand:**

```bash
dotnet helloworld.cs
```

Op Linux, macOS of WSL kun je het losse bestand ook direct starten, dankzij de shebang (`#!/usr/bin/env dotnet`) op de eerste regel:

```bash
chmod +x helloworld.cs
./helloworld.cs
```

**Alles bouwen:**

```bash
dotnet build csharp-learn.slnx
```

## Aandachtspunt

Zet losse `.cs`-bestanden zoals `helloworld.cs` niet in de map `Csharplearn.App/` of een submap daarvan. Het project compileert dan alle `.cs`-bestanden in die map mee. Dat geeft:

- `error CS9314`: een `#!`-regel is alleen toegestaan in een los bestand, niet in een project;
- `warning CS7022`: de top-level statements worden het startpunt en `Program.Main()` wordt overgeslagen.
