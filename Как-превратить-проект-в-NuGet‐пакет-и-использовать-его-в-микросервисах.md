Отлично. Вот пошагово, как превратить Demo.Shared в NuGet-пакет и использовать его в микросервисах — включая поддержку через Docker:

✅ Шаг 1: Сделать Demo.Shared пригодным для упаковки
Открой Demo.Shared.csproj и добавь следующее:

xml
Копировать
Редактировать
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <GeneratePackageOnBuild>true</GeneratePackageOnBuild>
    <PackageId>Demo.Shared</PackageId>
    <Version>1.0.0</Version>
    <Authors>YourName</Authors>
    <Company>YourCompany</Company>
    <Description>Common models and contracts for microservices</Description>
  </PropertyGroup>

</Project>
⚠️ Убедись, что там нет OutputType (Exe, WinExe и т.д.), иначе проект не будет считаться библиотекой.

✅ Шаг 2: Собрать NuGet-пакет
bash
Копировать
Редактировать
cd Demo.Shared
dotnet pack --configuration Release
После этого появится файл:
bin/Release/Demo.Shared.1.0.0.nupkg

✅ Шаг 3: Создать локальный NuGet-репозиторий
Создай папку для локальных пакетов:

bash
Копировать
Редактировать
mkdir ../nuget-packages
cp bin/Release/Demo.Shared.1.0.0.nupkg ../nuget-packages/
И в каждом проекте, где ты хочешь использовать Demo.Shared, добавь в .csproj или через NuGet.config путь:

Вариант 1 — через NuGet.config в корне проекта:
xml
Копировать
Редактировать
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="LocalPackages" value="../nuget-packages" />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
Вариант 2 — временно указать при установке:
bash
Копировать
Редактировать
dotnet add reference ../Demo.Shared/Demo.Shared.csproj
# или если как пакет:
dotnet add package Demo.Shared --version 1.0.0 --source ../nuget-packages
✅ Шаг 4: Dockerfile — как использовать локальный NuGet-пакет
В Dockerfile добавь строчку, чтобы Docker увидел твой локальный nuget-packages/:

dockerfile
Копировать
Редактировать
# Скопируй локальный NuGet-пакет
COPY ../nuget-packages /root/.nuget/local-packages

# Используй NuGet.config, если он есть
COPY NuGet.config ./
И добавь в NuGet.config (если его нет — создай) такую строку:

xml
Копировать
Редактировать
<add key="LocalPackages" value="/root/.nuget/local-packages" />
