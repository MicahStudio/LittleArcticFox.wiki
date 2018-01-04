~~~csharp
public static IWebHost BuildWebHost(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
        .UseStartup<Startup>()
        .UseDefaultServiceProvider(options => options.ValidateScopes = false)//增加
        .Build();
~~~

~~~csharp
public void ConfigureServices(IServiceCollection services)
{
    services.RegisterLittleArcticFox(option =>
        option.AddEFCore<SimpleDbContext>(services)
    );
    services.AddMvc();
    services.AddDbContext<SimpleDbContext>(options => options.UseSqlite(Configuration.GetConnectionString("Default")));
    //******
}
~~~