# Configuration de Windows

Ajouter le français comme langage pack

# Installation de scoop

https://scoop.sh/#/

# Installation des logiciels

```
scoop install git
scoop bucket add extras
scoop install googlechrome notepadplusplus git vscode 7zip gitkraken responsively mongodb-compass caffeine windows-terminal terminal-icons dotnet-sdk spotify meld vlc
```

# Installation de visual studio

Télécharger VisualStudio Community et installer ASP.NET and Web Development

Step 01. Go to Package Manager Settings (Tools > Nuget Package Manager > Package Manager Settings)

Step 02. Check the Package Source(s). As you can see, the package source is here already downloaded SDK/nugets/packages. I don't know the reason but the online package source from nuget.org was missing from my system installation of Visual Studio.

Step 03. Install the nuget.org as package source and then 'Clear All Nuget Cache(s)' and then restore the packages. The error will go away.
* Source : [https://api.nuget.org/v3/index.json](https://api.nuget.org/v3/index.json)
* [Pour plus de détails : StackOverflow](https://stackoverflow.com/questions/52376567/how-to-resolve-unable-to-find-package-nuget-error)
# Extension Visual Studio
- SonarLint


# Installation de .Net Framework

Récuérer le script 
Article https://docs.microsoft.com/fr-fr/dotnet/core/tools/dotnet-install-script

Script https://dot.net/v1/dotnet-install.ps1

Ajouter le répretoire d'install dans le PATH

Version de .Net SDK : https://dotnet.microsoft.com/download/dotnet-core

## Installation des outils complémentaire

### Installation de Versionize
```
dotnet tool install --global Versionize
```


## Customise Prompt

Source : [https://gist.github.com/RomelSan/1698b83ad2b07dd8a52e7191d1a0e907](https://gist.github.com/RomelSan/1698b83ad2b07dd8a52e7191d1a0e907)

### Installation des Fonts
Télécharger la dernière release de la font Caskaydia Cove Nerd Font https://www.nerdfonts.com/font-downloads
Installer les fonts Windows Compatible (ttf)

### Installation des Modules PowerShell
```
Install-Module posh-git -Scope CurrentUser
Install-Module oh-my-posh -Scope CurrentUser
```
### PowerShell profile
Créer ou éditer le ficher PowerShell Profile
```
notepad $PROFILE
```
Coller la configuration suivante :
```
Import-Module posh-git
Import-Module oh-my-posh
Set-PoshPrompt -Theme space
```
### Windows Terminal profile
Ouvrir **Windows Terminal** Settings.
```json
            {
                "commandline": "powershell.exe -NoLogo",
                "font": 
                {
                    "face": "CaskaydiaCove NF"
                },
                "guid": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",
                "hidden": false,
                "name": "Windows PowerShell"
            },
```
Sauvegarder

# Installation des autres logiciels

* CDispolayEx
* MiPony