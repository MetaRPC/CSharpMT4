# MetaTrader 4 API examples for C#

| Task | Start with | Requirements |
| --- | --- | --- |
| Tell an offline terminal from a missing connection flag | [Run the account summary checks](https://github.com/MetaRPC/MetaRPC/tree/main/dotnet) | .NET 10 SDK and NuGet restore. All sample data is local. |
| Read balance, equity and free margin | [Find `AccountSummaryAsync` in the account example](LowLevel/1_LowLevel.cs) | Connected MT4 demo account |
| Subscribe to live updates | [Review the streaming example](LowLevel/3_Streaming.cs) | Connected MT4 demo account and broker data |
| Install the MT4 SDK | [C# setup and documentation](https://mrpc.pro/sdks/csharp?lang=en&utm_source=github&utm_medium=referral&utm_campaign=dotnet_summary&utm_content=examples_mt4_en&platform=mt4#mt4) | Choose the MT4 section for the gRPC package. |

## Why does my terminal appear offline?

In a connected client, check whether the optional connection flag arrived before reading its value.

```csharp
var data = await acc.AccountSummaryAsync();
if (data is null) throw new InvalidOperationException("Missing account summary");
var state = !data.HasTerminalConnected ? "unknown"
          : data.TerminalConnected ? "online" : "offline";
Console.WriteLine($"{state} | {data.AccountCurrency} | free margin {data.AccountMarginFree:F2}");
```

Handle request failures separately. A failed read should never silently replace the last known balance with zero. Treat a connected status as a snapshot. Check permissions independently.

The local checks use synthetic data. Other examples in this repository can place or close orders. Read the selected example first, use a disposable demo account and keep credentials out of source control. Hosted services can incur charges.

[Return to the MT4 SDK](../README.md) · [Compare MT5 examples](https://github.com/MetaRPC/CSharpMT5/tree/main/Examples)
