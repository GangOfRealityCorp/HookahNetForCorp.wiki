## Case

1. В конструкторе класса Startup добавить код

> this.Configuration = new ConfigurationBuilder()  
> &emsp;                    .AddJsonFile("appsettings.json")  
> &emsp;                    .AddJsonFile($"appsettings.{Environment.EnvironmentName}.json")  
> &emsp;                    .AddEnvironmentVariables()  
> &emsp;                    .Build();

2. Добавить файлы для конфигов
Например `appsettings.Development.json`

3. В Azure перейти
Служба приложений(само приложение) -> Конфигурация -> Новый параметр приложения

4. Добавить параметр ASPNETCORE_ENVIRONMENT со значением в виде названия файла конфига

5. Нажать кнопку `сохранить`