The HTTP client has the responsibility of sending log events over the network to a receiving log server. The default client works in many circumstances, but some log servers might place certain requirements on the sender. Perhaps a certain HTTP header is required, or the log server is using a self signed certificate?

This sink is supporting these cases by letting you provide your own implementation of `IHttpClient`, defined below.

```csharp
/// <summary>
/// Interface responsible for posting HTTP requests.
/// </summary>
public interface IHttpClient : IDisposable
{
  /// <summary>
  /// Configures the HTTP client.
  /// </summary>
  /// <param name="configuration">The application configuration properties.</param>
  void Configure(IConfiguration configuration);

  /// <summary>
  /// Sends a POST request to the specified Uri as an asynchronous operation.
  /// </summary>
  /// <param name="requestUri">The Uri the request is sent to.</param>
  /// <param name="content">The HTTP request content sent to the server.</param>
  /// <returns>The task object representing the asynchronous operation.</returns>
  Task<HttpResponseMessage> PostAsync(string requestUri, HttpContent content);
}
```

## Example: The basic authenticated HTTP client

Close your eyes and imagine we have a log server that requires [basic authentication](
https://en.wikipedia.org/wiki/Basic_access_authentication). The default HTTP client does not support any authentication protocol, which would force us to implement a custom client. It is not as hard as it sounds, it only means that we have to implement `IHttpClient` and provide the implementation to the sink.

Lets start with the implementation. Below is the code required to authenticate the sender to the log server.

```csharp
public class BasicAuthenticatedHttpClient : IHttpClient
{
  private readonly HttpClient httpClient;

  public BasicAuthenticatedHttpClient()
  {
    httpClient = new HttpClient();
  }

  public void Configure(IConfiguration configuration)
  {
    var username = configuration["logServer:username"];
    var password = configuration["logServer:password"];

    httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue(
      "Basic",
      Convert.ToBase64String(Encoding.UTF8.GetBytes($"{username}:{password}")));
    }

  public Task<HttpResponseMessage> PostAsync(string requestUri, HttpContent content) => httpClient.PostAsync(requestUri, content);

  public void Dispose() => httpClient?.Dispose();
}
```

### Configure sink using source code

### Configure sink using application settings



```json
{
  "logServer": {
    "username": "<username>",
    "password": "<password>"
  }
}
```



With the custom client in place, we specify it when configuring the sink.

```csharp
var configuration = new ConfigurationBuilder()
  .AddJsonFile("appsettings.json")
  .Build();

ILogger logger = new LoggerConfiguration()
  .WriteTo.Http(
    "https://www.mylogs.com",
    httpClient: new BasicAuthenticatedHttpClient(),
    configuration: configuration)
  .CreateLogger();
```

And now we are done, requests to the log server are basic authenticated!

```json
{
  "logServer": {
    "username": "<username>",
    "password": "<password>"
  },
  "Serilog": {
    "WriteTo": [
      {
        "Name": "Http",
        "Args": {
          "requestUri": "https://www.mylogs.com",
          "httpClient": "MyNamespace.BasicAuthenticatedHttpClient, MyAssembly"
        }
      }
    ]
  }
}
```

```csharp
var configuration = new ConfigurationBuilder()
  .AddJsonFile("appsettings.json")
  .Build();

var logger = new LoggerConfiguration()
  .ReadFrom.Configuration(configuration)
  .CreateLogger();
```
