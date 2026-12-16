# Read a MetaTrader 4 account summary in C#

[Try the local example without credentials](https://github.com/MetaRPC/MetaRPC/tree/main/dotnet) or use this guide to read a connected MT4 demo account from a new console project.

## Step 0: Obtain Your API Key

To connect to MetaRPC endpoints (`mt4.mrpc.pro:443`), obtain your API key:

1. Register for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_signup&utm_content=csharpmt4_en).
2. Generate your API token in your dashboard at [https://mrpc.pro/my](https://mrpc.pro/my).
3. Set your token in your environment or connection config.

---

## Step 1 · Create the project

Run these commands from a new directory with the .NET SDK installed.

```sh
dotnet new console -o Mt4Summary
cd Mt4Summary
dotnet add package MetaRPC.MT4 --version 1.0.2666
```

## Step 2 · Configure the demo account

The published `MetaRPC.MT4` package at version `1.0.2666` exposes `MT4Account` in `mt4_term_api`. The examples built from the local `package/` project use `MetaRPC.CSharpMT4` instead. Keep the import that matches your dependency.

Use a separate demo account. This example connects to the hosted service, reads one summary and disconnects. It sends no orders. Hosted terminals may incur charges.

Set these variables in the process environment through your IDE or secret manager. Keep secrets out of source control and shell history.

| Variable | Value |
| --- | --- |
| `MRPC_API_KEY` | Your MetaRPC API key |
| `MT4_DEMO_LOGIN` | Numeric broker demo account number |
| `MT4_DEMO_PASSWORD` | Password for that demo account |
| `MT4_DEMO_SERVER` | Exact broker server name |
| `MT4_DEMO_SYMBOL` | An available symbol with the broker’s exact suffix, if any |

Replace the contents of `Program.cs` in `Mt4Summary` with this code.

```csharp
using System;
using mt4_term_api;

static string Required(string name) =>
    Environment.GetEnvironmentVariable(name) is string s && !string.IsNullOrWhiteSpace(s)
        ? s : throw new InvalidOperationException($"Missing {name}");

var key = Required("MRPC_API_KEY");
var login = ulong.Parse(Required("MT4_DEMO_LOGIN"));
var password = Required("MT4_DEMO_PASSWORD");
var server = Required("MT4_DEMO_SERVER");
var symbol = Required("MT4_DEMO_SYMBOL");
var account = new MT4Account(login, password, "https://mt4.mrpc.pro:443", key);

await account.ConnectByServerNameAsync(server, baseChartSymbol: symbol, timeoutSeconds: 30);
try
{
    var data = await account.AccountSummaryAsync();
    if (data is null) throw new InvalidOperationException("Missing account summary");
    Console.WriteLine($"Balance {data.AccountBalance:F2} {data.AccountCurrency}");
    Console.WriteLine($"Equity {data.AccountEquity:F2} {data.AccountCurrency}");
    Console.WriteLine($"Free margin {data.AccountMarginFree:F2} {data.AccountCurrency}");
}
finally
{
    await account.DisconnectAsync();
}
```

## Step 3 · Run the program

```sh
dotnet run
```

Expect three lines showing balance, equity and free margin in the account currency. If a variable is missing, the program stops before connecting. For a connection error, check the exact broker server name and symbol. If the result is uncertain, check the terminal status in [your dashboard](https://mrpc.pro/my) before retrying.

## Next steps

- Explore **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** to listen to live ticks.
- Check the **[API Reference](../API_Reference/MT4Account.md)** for all 40+ available terminal methods.
- Learn about high-level risk management and auto-normalization in **[MT4Sugar](../API_Reference/MT4Sugar.md)**.
