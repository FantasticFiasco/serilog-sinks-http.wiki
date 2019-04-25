The durable HTTP sink will send log events using HTTP POST over the network. A durable sink will persist log events on disk before sending them, thus protecting against data loss after a system or process restart.

The durable sink comes in two flavors, one that is rolling the buffers based on time and another one that is rolling the buffers based on file size.

## `DurableHttpUsingTimeRolledBuffers` - Durable sink using time rolled buffers

The buffer files will use a rolling behavior defined by the time interval specified in `bufferPathFormat`, i.e. a new buffer file is created every time a new interval is started. The maximum size of a file is defined by `bufferFileSizeLimitBytes`, and when that limit is reached all incoming log events will be dropped until a new interval is started.

### Example

```csharp
ILogger log = new LoggerConfiguration()
  .MinimumLevel.Verbose()
  .WriteTo.DurableHttpUsingTimeRolledBuffers("www.mylogs.com")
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
        "Name": "DurableHttpUsingTimeRolledBuffers",
        "Args": {
          "requestUri": "www.mylogs.com"
        } 
      }
    ]
  }
}
```

### Arguments

The following arguments are available when creating a durable HTTP sink using time rolled buffers.

- `requestUri` - The URI the request is sent to.
- `bufferPathFormat` - The path format for a set of files that will be used to buffer events until they can be successfully sent over the network. Default value is `"Buffer-{Date}.json"`. To use file rotation that is on an 30 or 60 minute interval pass `"Buffer-{HalfHour}.json"` or `"Buffer-{Hour}.json"`.
- `bufferFileSizeLimitBytes` - The maximum size, in bytes, to which the buffer log file for a specific date will be allowed to grow. By default no limit will be applied.
- `retainedBufferFileCountLimit` - The maximum number of buffer files that will be retained, including the current buffer file. Under normal operation only 2 files will be kept, however if the log server is unreachable, the number of files specified by `retainedBufferFileCountLimit` will be kept on the file system. For unlimited retention, pass `null`. Default value is 31.
- `batchPostingLimit` - The maximum number of events to post in a single batch. Default value is 1000.
- `period` - The time to wait between checking for event batches. Default value is 2 seconds.
- `textFormatter` - The formatter rendering individual log events into text, for example JSON. Default value is `NormalRenderedTextFormatter`.
- `batchFormatter` - The formatter batching multiple log events into a payload that can be sent over the network. Default value is `DefaultBatchFormatter`.
- `restrictedToMinimumLevel` - The minimum level for events passed through the sink. Default value is `LevelAlias.Minimum`.
- `httpClient` - A custom `IHttpClient` implementation. Default value is `HttpClient`.

## `DurableHttpUsingFileSizeRolledBuffers` - Durable sink using file size rolled buffers

The buffer files will use a rolling behavior defined by the file size specified in `bufferFileSizeLimitBytes`, i.e. a new buffer file is created when current has passed its limit. The maximum number of retained files is defined by `retainedBufferFileCountLimit`, and when that limit is reached the oldest file is dropped to make room for a new.

### Example

```csharp
ILogger log = new LoggerConfiguration()
  .MinimumLevel.Verbose()
  .WriteTo.DurableHttpUsingFileSizeRolledBuffers("www.mylogs.com")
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
          "requestUri": "www.mylogs.com"
        } 
      }
    ]
  }
}
```

### Arguments

The following arguments are available when creating a durable HTTP sink using file size rolled buffers.

- `requestUri` - The URI the request is sent to.
- `bufferBaseFileName` - The relative or absolute path for a set of files that will be used to buffer events until they can be successfully transmitted across the network. Individual files will be created using the pattern "`bufferBaseFileName`*.json", which should not clash with any other file names in the same directory. Default value is "Buffer".
- `bufferFileSizeLimitBytes` - The approximate maximum size, in bytes, to which a buffer file will be allowed to grow. For unrestricted growth, pass null. The default is 1 GB. To avoid writing partial events, the last event within the limit will be written in full even if it exceeds the limit.
- `retainedBufferFileCountLimit` - The maximum number of buffer files that will be retained, including the current buffer file. Under normal operation only 2 files will be kept, however if the log server is unreachable, the number of files specified by `retainedBufferFileCountLimit` will be kept on the file system. For unlimited retention, pass null. Default value is 31.
- `batchPostingLimit` - The maximum number of events to post in a single batch. Default value is 1000.
- `period` - The time to wait between checking for event batches. Default value is 2 seconds.
- `textFormatter` - The formatter rendering individual log events into text, for example JSON. Default value is `NormalRenderedTextFormatter`.
- `batchFormatter` - The formatter batching multiple log events into a payload that can be sent over the network. Default value is `DefaultBatchFormatter`.
- `restrictedToMinimumLevel` - The minimum level for events passed through the sink. Default value is `LevelAlias.Minimum`.
- `httpClient` - A custom `IHttpClient` implementation. Default value is `HttpClient`.