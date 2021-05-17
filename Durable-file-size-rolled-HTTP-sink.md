The durable HTTP sink will send log events using HTTP POST over the network. The log events are initially stored on disk to prevent data loss, and then periodically sent over the network to the log server.

The buffer files will use a rolling behavior defined by the file size specified in `bufferFileSizeLimitBytes`, i.e. a new buffer file is created when the current buffer file has reached its limit. The maximum number of retained files is defined by `retainedBufferFileCountLimit`, and when that limit is reached the oldest file is dropped to make room for a new.

A durable sink will protect you against data loss after a system or process restart.

## Example

```csharp
ILogger log = new LoggerConfiguration()
  .MinimumLevel.Verbose()
  .WriteTo.DurableHttpUsingFileSizeRolledBuffers(requestUri: "https://www.mylogs.com")
  .CreateLogger();

log.Information("Logging {@Heartbeat} from {Computer}", heartbeat, computer);
```

Used in conjunction with [Serilog.Settings.Configuration](https://github.com/serilog/serilog-settings-configuration) the same sink can be configured in the following way:

```json
{
  "Serilog": {
    "MinimumLevel": "Verbose",
    "WriteTo": [
      {
        "Name": "DurableHttpUsingFileSizeRolledBuffers",
        "Args": {
          "requestUri": "https://www.mylogs.com"
        }
      }
    ]
  }
}
```

## Arguments

The following arguments are available when creating a durable HTTP sink using file size rolled buffers.

- `requestUri` - The URI the request is sent to.
- `bufferBaseFileName` - The relative or absolute path for a set of files that will be used to buffer events until they can be successfully transmitted across the network. Individual files will be created using the pattern "`bufferBaseFileName`*.json", which should not clash with any other file names in the same directory. Default value is "Buffer".
- `bufferFileSizeLimitBytes` - The approximate maximum size, in bytes, to which a buffer file will be allowed to grow. For unrestricted growth, pass null. The default is 1 GB. To avoid writing partial events, the last event within the limit will be written in full even if it exceeds the limit.
- `bufferFileShared` - Allow the buffer file to be shared by multiple processes. Default value is false.
- `retainedBufferFileCountLimit` - The maximum number of buffer files that will be retained, including the current buffer file. Under normal operation only 2 files will be kept, however if the log server is unreachable, the number of files specified by `retainedBufferFileCountLimit` will be kept on the file system. For unlimited retention, pass null. Default value is 31.
- `batchPostingLimit` - The maximum number of events to post in a single batch. Default value is 1000.
- `period` - The time to wait between checking for event batches. Default value is 2 seconds.
- `textFormatter` - The formatter rendering individual log events into text, for example JSON. Default value is `NormalRenderedTextFormatter`.
- `batchFormatter` - The formatter batching multiple log events into a payload that can be sent over the network. Default value is `DefaultBatchFormatter`.
- `restrictedToMinimumLevel` - The minimum level for events passed through the sink. Default value is `LevelAlias.Minimum`.
- `httpClient` - A custom `IHttpClient` implementation. Default value is `HttpClient`.
- `configuration` - Configuration passed to `httpClient`. Parameter is either manually specified when configuring the sink in source code or automatically passed in when configuring the sink using [Serilog.Settings.Configuration](https://www.nuget.org/packages/Serilog.Settings.Configuration).
