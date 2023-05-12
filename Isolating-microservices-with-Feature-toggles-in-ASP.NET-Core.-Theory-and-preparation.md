# Isolating microservices with Feature toggles in ASP.NET Core. Theory and preparation.

If you are working with microservices then you know that have an attribute to form some cohesion. That's fine when the links between microservices are unidirectional but everything is getting more complicated if there cyclical dependencies.

Such dependences lead to deployment difficulties, which can be overcome in different ways - for example, by using docker compose. But on a local computer there is usually no need to raise the entire infrastructure because a developer is commonly interested in a specific part of a task. In this case, microservices isolation tools are useful.

My name is Sergei Prokhorov, I am a backend development tech lead at Ak Bars Digital Technologies so let's look together at how to implement such isolation using the ASP.NET Core WebAPI microservice as an example. The isolation method based on the use of feature toggles or functionality swithes, which we will talk about in two parts of this article.

## Why microservices isolation is necessary

Isolation needs can be very different, here are just a few that are encountered in development and testing.

### For the development

**At onboarding of new employee.** In fintech, gaining access to external dependencies requires writing memos to security (which may not be quick) and in several cases, some services cannot be accessed at all - encryption or GOST channels are prime examples for this.

**When auditing or analyzing microservice for technical or architechtural debt.** Sometimes the logic is not so trivial and a debugger walk is much easier than a trace "in mind".

**If necessary, quickly make changes(bug fixes) with an opportunity of debugging** Accelerate debugging without wasting time raising dependent loops and configuring interactions with them.

**To constantly not keep long-lived branches up-to-date, [prevent merger conflicts(ru)](https://habr.com/ru/post/464021/).** Here it is better to see the link - there this information is well explained.

### For testing

**Integration and regression testing in development.** Isolated testing testing allows the developer independently and quickly detect defects in existing code when changes are made.

**Testing as part of continious integration** (CI), that the built agent performes. Often its environment does not, or even cannot, have access to all the dependencies of the microservice, for example due to all the same security requirements or infrastructural constraints.

**Testing scenarios of interaction with dependences.** This way you can reproduce different variants without explicitly calling an external dependency, getting the appropriate result using internal stub logic.

**While testing a microservice, when the external dependency does not have a test loop** and using the industrial version in such volumes is unacceptable. An example would be external payment services, where sending real money in unreal amounts would be highly undesirable.

**When operating a staging circuit, stubs are needed for testing purposes.** staging with industrial loops is fraught for testing purposes, and pairing with test loops is often irrelevant. In this case, the source code base must be identical to the production loop.

**In load testing,** when the number of queries to external dependencies is limited by the frequency of queries or by their number.

Different tools are used instead of isolation in these scenarios, but in cases where implementation through isolation will be cheaper, you should choose it.

## What are feature toggles?

Feature toggles or feature flags are variables that are used within conditional statements.

Blocks within these conditional statements can be enabled or disabled depending on the value of the function switch. This allows developers to control the execution flow of their software and bypass functionality that should not be executed.

![](https://github.com/sorgpro/FeatureManagement.ImplementationSwitchExtensions/assets/31563331/e5f6b4e9-ef78-4cfe-8e05-5e06f4c0887e)

Toggles can be used in the following scenarios:


* adding a new function;
* improvement of an existing function;
* hide or disable the function;
* interface expansion.

[Toggles(ru)](https://habr.com/ru/company/custis/blog/463471/) can be saved as a property in a configuration file, as an entry in a database, or as an entry in an external function flag service.

### Canary releases

Another benefit of functionality flags are canary releases.

A canary release allows developers to gradually test features on a small group of users. If the performance of a feature for some reason does not suit the development or business, it can be rolled back to avoid side effects.

## Microsoft.FeatureManagement 

The feature management libraries add the implementation of feature flags to the application and are implemented in the Microsoft.FeatureManagement and Microsoft.FeatureManagement.AspNetCore NuGet packages. Both packages have support for .Net Standard 2.0 and later.

Commands for connecting NuGet packages to projects using the dotnet CLI:

``` shell
dotnet add package Microsoft.FeatureManagement 
dotnet add package Microsoft.FeatureManagement.AspNetCore 
```

or using the Visual Studio package manager:

``` shell
Install-Package Microsoft.FeatureManagement 
Install-Package Microsoft.FeatureManagement.AspNetCore
```

Because Microsoft.FeatureManagement is built on top of the configuration system, it can be managed by any of a variety of configuration vendors. This means you can manage features from the appsettings.json file, from environment variables, from a database, or choose from a large number of off-the-shelf vendors or even implement a vendor yourself. Enabling and disabling a feature simply requires changing a value in the selected configuration provider.

The Microsoft.FeatureManagement.AspNetCore library adds functionality to ASP.NET that will depend on the mode set (enabled/disabled):

* action filters to remove controller actions;
* extension methods for conditional route logging, global filters, and middleware;
* auxiliary tagging functions to conditionally hide sections of the MVC user interface.

## Examples of appsettings.json customization

Here are some examples of a simple but very flexible `appsettings.json` setup that will gain functionality with some additions in the application code:

``` json
{
  "FeatureManagement": {
	// Enabling functionality with a boolean value.
	"Beta": true,
    
	// Switching on the New Year banner.
	"NYBanner": {
  	"EnabledFor": [
    	{
      	"Name": "Microsoft.TimeWindow",
      	"Parameters": {
        	"Start": "01.01.2022 00:00:00 +03:00",
        	"End": "01.01.2022 23:59:59 +03:00"
      	}
    	}
  	]
	},
  
	// Canary use of monospace fonts for 10% of users.
	"MonospaceFonts": {
  	"EnabledFor": [
    	{
      	"Name": "Microsoft.Percentage",
      	"Parameters": {
        	"Value": 10
      	}
    	}
  	]
	},

	// A canary test of the Alpha version by certain users.
	"Alpha": {
  	"EnabledFor": [
    	{
      	"Name": "Claims",
      	"Parameters": {
        	"RequiredClaims": [ "Internal" ]
      	}
    	}
  	]
	}
  }
}
```

[Official documentation](https://learn.microsoft.com/en-us/azure/azure-app-configuration/use-feature-flags-dotnet-core?tabs=core5x)  
[Examples of use](https://andrewlock.net/series/adding-feature-flags-to-an-asp-net-core-app/)

Later in this and the next part of this article I will use an example to explain all aspects of working with functionality flags.

### Creating an ASP.NET Core WebAPI

Let's create an application on which we will work out the isolation of a microservice using a stub.

#### Creating a template application in Visual Studio

Step 1: Create an empty ASP.NET Core WebAPI application

![](https://github.com/sorgpro/FeatureManagement.ImplementationSwitchExtensions/assets/31563331/c738eb81-d7c8-44cb-a0d5-411ef71d243a)

At this point enter the name of the project and choose the target platform .NET 5.0 (*the current version at the time of writing the example - editor's note*)

![](https://github.com/sorgpro/FeatureManagement.ImplementationSwitchExtensions/assets/31563331/0324fcef-e652-47b7-8095-a3d0af628691)

Now you can run the application and check its default functionality.

The application generation wizard has generated controller code that generates a random weather forecast.

``` C#
public class WeatherForecastController : ControllerBase 
{ 
      private static readonly string[] Summaries = new[] 
      { 
          "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm", "Balmy", "Hot", "Sweltering", "Scorching" 
      }; 
      private readonly ILogger<WeatherForecastController> _logger; 
      
      public WeatherForecastController(ILogger<WeatherForecastController> logger) 
      { 
          _logger = logger; 
      } 

      [HttpGet] 
      public IEnumerable<WeatherForecast> Get() 
      { 
          var rng = new Random(); 
          return Enumerable.Range(1, 5).Select(index => new WeatherForecast 
          { 
              Date = DateTime.Now.AddDays(index), 
              TemperatureC = rng.Next(-20, 55), 
              Summary = Summaries[rng.Next(Summaries.Length)] 
            }) 
            .ToArray(); 
      } 
 } 
 ```

Let's make the application get the actual forecast from a weather service, and use the generated code later for isolation - we can switch to it using the functionality flag.

## Implementing the weather forecast

For real weather data I chose [OpenWeather](https://openweathermap.org/) - it's free, has a low entry threshold and good documentation.

### OpenWeather configuration class

``` C#
/// <summary> 
/// Configuration of interaction with the OpenWeather weather forecast service.
/// </summary> 
public class OpenWeatherConfiguration 
{ 
	/// <summary> 
	/// Service base address.
	/// </summary> 
	public string BaseAddress { get; set; } 
 
    /// <summary> 
	/// The identifier of the city for which the forecast is requested.
    /// </summary> 
	public string CityId { get; set; } 
 
    /// <summary> 
	/// API key, available after registration at https://home.openweathermap.org/api_keys.
    /// </summary> 
	public string ApiKey { get; set; } 
} 
```

### Finding a City ID

To find the identifier of the desired city, go to http://bulk.openweathermap.org/sample/ and download the archive `city.list.json.gz`. After unpacking the file `city.list.json`, find the city by name, country and geographic coordinates and save its identifier.

For example, Kazan in this file identifier `551487`.

``` C#
{ 
	"id": 551487, 
	"name": "Kazan", 
	"state": "", 
	"country": "RU", 
    "coord": { 
    	"lon": 49.122139, 
    	"lat": 55.788738 
	} 
}, 
```

To make life easy not only for developers, but also for DevOps and QA-engineers, you should copy comments to appsettings.json along with configuration keys. For example like that:


``` json
{ 
  // ... 
  // The settings section of the application.
  "App": { 
	// Configuration of interaction with the OpenWeather weather forecast service.
	"OpenWeather": { 
  	// Service base address.
  	"BaseAddress": "https://api.openweathermap.org/data/2.5/  ", 
  	// The identifier of the city for which the forecast is requested.
  	"CityId": "551487", // Казань, РТ. 
  	// API key, available after registration at https://home.openweathermap.org/api_keys.
  	"ApiKey": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX" 
	} 
  }, 
  // ... 
} 
```


>Each library connected to the project with NuGet can add new sections to appsettings.json. To exclude accidental overlapping of section names, we place sections as subsections in the App.


To map values from `appsettings.json` to instances of the `OpenWeatherConfiguration` classes, a setting is made in `Startup.cs`:

``` C#
public void ConfigureServices(IServiceCollection services) 
{ 
	services.Configure<OpenWeatherConfiguration>(Configuration.GetSection("App:OpenWeather")); 
  // ... 
} 
```

### Implementation of a query service

Then the interface and the service implementation class are declared:

<details>
    <summary>Interface and class of service implementation</summary>

``` C#
public interface IWeatherForecastService 
{ 
	public Task<IEnumerable<WeatherForecastResponse>> GetByIdAsync(string cityId); 
} 
 
     
public class OpenWeatherService : IWeatherForecastService 
{ 
	private readonly HttpClient _httpClient; 
	private readonly IMapper _mapper; 
	private readonly string _apiKey; 
 
	public OpenWeatherService( 
    	HttpClient httpClient, // The configured HTTP client is provided by the factory. For the configuration, see the following article.
    	IOptions<OpenWeatherConfiguration> options, 
    	IMapper mapper) 
	{ 
    	_httpClient = httpClient; 
    	_mapper = mapper; 
    	_apiKey = options.Value.ApiKey; // Getting the API key from the configuration.
	} 
 
	public Task<IEnumerable<WeatherForecastResponse>> GetByIdAsync(string cityId) 
	{ 
    	string path = $"forecast?id={cityId}&appid={_apiKey}&units=metric&cnt=5&lang=ru"; 
    	return GetByPathAsync(path); 
	} 
 
	private async Task<IEnumerable<WeatherForecastResponse>> GetByPathAsync(string path) 
	{ 
    	using HttpResponseMessage httpResponseMessage = await _httpClient.GetAsync(path); 
    	httpResponseMessage.EnsureSuccessStatusCode(); 
    	using Stream stream = await httpResponseMessage.Content.ReadAsStreamAsync(); 
    	var weatherResponse = await JsonSerializer.DeserializeAsync<Response>(stream); 
    	var result = weatherResponse.list.Select(x => _mapper.Map<WeatherForecastResponse>(x)); 
        return result; 
	} 
} 
```
</details>

Register the created service and configure the HTTP clients factory in `Startup.cs`:

``` C#
public void ConfigureServices(IServiceCollection services) 
{ 
	// ... 
	// Registering the OpenWeatherService and configuring the HTTP client for it.
    services.AddHttpClient<IWeatherForecastService, OpenWeatherService>( 
    	"OpenWeather", 
        (serviceProvider, client) => 
    	{ 
        	// Setting the base address according to the configuration.
            var config = serviceProvider.GetRequiredService<IOptions<OpenWeatherConfiguration>>().Value; 
        	client.BaseAddress = new Uri(config.BaseAddress); 
        }); 
	// ... 
} 
```

### Generating and comparing response patterns

#### OpenWeather response model generation

You could use the [documentation](https://openweathermap.org/forecast5) on the site and write the response models manually, but you can go the simple way. With a little modification of the source code we get a response from the server in the form of a string. After executing the context menu command "Quick check" for the response variable, its current value is displayed:

![](https://github.com/sorgpro/FeatureManagement.ImplementationSwitchExtensions/assets/31563331/b5665dba-824a-4257-bb3a-e907d5182b55)

Copy the value to the clipboard, then, after stopping the debugging and moving the cursor to the end of the file, run the following command:

![](https://github.com/sorgpro/FeatureManagement.ImplementationSwitchExtensions/assets/31563331/3ff9accd-c87a-427f-99c9-314e365a1e4e)

Now the `Rootobject` class is renamed to `Response`. All classes are separated into separate files, which are placed in the `Models/OpenWeather` folder, and the namespaces are put in order. The original `WeatherForecast` controller response class has been renamed to `WeatherForecastResponse` and moved to the `Models` folder.

This is the structure of the project:

![](https://github.com/sorgpro/FeatureManagement.ImplementationSwitchExtensions/assets/31563331/a4498300-fa0e-4450-89fd-9962deea937c)

> This approach to model generation has disadvantages: depending on the current value in the text, integer types may be used instead of floating-point types or separate classes will not be generated at all if fields have null value. So it is still worth checking the documentation.

## Connecting AutoMapper 

We use the NuGet package AutoMapper to map the OpenWeather response model to the controller response model.

> For such a simple example it is too much, but in real projects this method significantly simplifies development, so we use it.

The command to connect a NuGet package to a project using the dotnet CLI:

``` C#
dotnet add package AutoMapper
```

or using the Visual Studio package manager:

``` C#
Install-Package AutoMapper 
```

## Answer model mapping configuration class:

``` C#
public class MapperProfile : Profile 
{ 
	public MapperProfile() 
	{ 
    	CreateMap<List, WeatherForecastResponse>() 
        	.ForMember(dest => dest.Date, opt => opt.MapFrom(src => DateTime.Parse(src.dt_txt))) 
        	.ForMember(dest => dest.TemperatureC, opt => opt.MapFrom(src => src.main.temp)) 
        	.ForMember(dest => dest.Summary, opt => opt.MapFrom(src => src.weather[0].description)); 
	} 
}
```

Configuring `AutoMapper` in `Startup.cs`:

``` C#
public void ConfigureServices(IServiceCollection services) 
{ 
	// ... 
	services.AddAutoMapper(typeof(Startup)); 
	// ... 
} 
```

## Changes to the controller

As I mentioned earlier, we will later reuse the code obtained by generating the template solution.

>To avoid taking up the clipboard, let's drag the selected controller code to the element panel so we can drag it back to the editor when writing the stub.

Now that the old code has been set aside in the element panel, the controller code is citing to the following form:

``` C#
[Route("weather-forecast")] 
public class WeatherForecastController 
{ 
	[HttpGet] 
	public async Task<IEnumerable<WeatherForecastResponse>> Get( 
    	[FromServices] IWeatherForecastService weatherForecastService, 
    	[FromServices] IOptions<OpenWeatherConfiguration> options) 
	{ 
    	var result = await weatherForecastService.GetByIdAsync(options.Value.CityId); 
        return result; 
	} 
} 
```

## Checking application functionality

At this point, we have a finished application. Now you can run it and test its combat functionality.

![](https://github.com/sorgpro/FeatureManagement.ImplementationSwitchExtensions/assets/31563331/16894315-fd99-484b-84b6-e531ef7e804e)

## What's next?

As you can see, the application works, but that's not all we need to do. Now we need to implement the stub, which we did in the second part of this article. We also made an experimental endpoint whose functionality can be turned on or off without stopping the application. We also dealt with emergencies that can happen in real development and figured out how to avoid them with functionality flags.

Second part will be published soon.

In the meantime, thank you for your attention, and my colleagues at Ak Bars Digital and I are available to answer any questions in the comments.