Here is information on how to use Hoot.Standard in an ASP.NET Core 3.1 Web Application.

## appsettings.json
Add the following to the appsettings.json file modifying as needed

    “HootConfig”: { 
        “IndexPath”: “FullTextIndex”, 
        “FileName”: “PolishRoots”, 
        “DocMode”: false, 
        “UseStopList”: true, 
        “IgnoreNumerics”: false 
    } 

## Statup.cs  
Add the following changes to the Startup.cs. First add a new Property to Startup class

    public Microsoft.AspNetCore.Hosting.IHostingEnvironment HostingEnv { get; }
        
Modify Constructor to accept Hosting Environment

    public Startup(IConfiguration configuration, Microsoft.AspNetCore.Hosting.IHostingEnvironment hostingEnv)  
    { 
        Configuration = configuration; 
        HostingEnv = hostingEnv; 
    } 

Add the following to ConfigureServices Method

    //  
    // Initialize the Hoot Full Text Handler  
    //  
    var _hootOptions = Configuration.GetSection(“HootConfig”).Get();  

    _hootOptions.IndexPath = Path.Combine(HostingEnv.WebRootPath, _hootOptions.IndexPath);

    services.AddSingleton(_hootOptions);

## Controller Usage
Then from any controller you can inject the IHootConfig instance:

    public HomeController(ILogger logger, IHootConfig hootConfig)  
    {  
        logger = logger;  
        **hootConfig = hootConfig;**  
    }  
    