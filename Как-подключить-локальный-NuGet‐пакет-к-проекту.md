✅ Способ 1: Через локальную папку (рекомендуемый)
1. 📁 Помести .nupkg файл
Создай папку, например nuget-packages, и положи туда файл:

bash
Copy
Edit
/your-solution-root/
├── nuget-packages/
│   └── SnowPro.Shared.1.0.27.nupkg
├── YourProject/
│   └── YourProject.csproj
2. 🛠 Добавь источник в NuGet.config
Если у тебя нет NuGet.config — создай его в корне решения. Пример:

xml
Copy
Edit
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="LocalPackages" value="nuget-packages" />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
3. 📦 Укажи зависимость в .csproj:
Открой YourProject.csproj и добавь:

xml
Copy
Edit
<ItemGroup>
  <PackageReference Include="SnowPro.Shared" Version="1.0.27" />
</ItemGroup>
4. 🔄 Обнови/восстанови пакеты:
Выполни в терминале:

bash
Copy
Edit
dotnet restore
или просто построй проект.

✅ Способ 2: Через команду dotnet nuget add source
Если не хочешь создавать NuGet.config, можно вручную указать источник:

bash
Copy
Edit
dotnet nuget add source ./nuget-packages --name LocalPackages
Затем просто используй PackageReference как обычно.

⚠️ Важно
Путь в NuGet.config может быть относительный или абсолютный.

Убедись, что версия в .nupkg точно совпадает с тем, что ты указываешь в PackageReference.

