# Your First Project in 10 Minutes (C#)

> **Hands-on Quick Start** - Create a working trading project with MetaTrader 4 and CSharpMT4 from scratch.

---

## Step 0: Obtain Your API Key

To connect to MetaRPC endpoints (`mt4.mrpc.pro:443`), obtain your API key:

1. Register for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_signup&utm_content=csharpmt4_en).
2. Generate your API token in your dashboard at [https://mrpc.pro/my](https://mrpc.pro/my).
3. Set your token in your environment or connection config.

---

## Step 1: Create Your Project

Create a new directory for your trading bot:

```bash
mkdir my_csharpmt4_bot
cd my_csharpmt4_bot
```

Install the package:

```bash
dotnet add package MetaRPC.MT4
```

---

## Step 2: Write Your Trading Code

Create your main application file and paste the following snippet:

```csharp
using mt4_term_api;
using MetaRPC.MT4;

// Session ID generation on Connect and authentication are handled automatically.
var account = new MT4Account(user, password, grpcServer, apiKey);
await account.ConnectByServerNameAsync(serverName, "EURUSD");   // 3rd arg is a bool (waitForTerminalIsAlive), not a timeout
var summary = await account.AccountSummaryAsync();
Console.WriteLine($"Balance: {summary.AccountBalance}, Equity: {summary.AccountEquity}");
```

---

## Step 3: Run the Program

Run your application:

```bash
# Verify connection output
# Balance: 10000.00, Equity: 10000.00
```

---

## 🚀 Next Steps

Congratulations! You have successfully established a direct gRPC connection to MetaTrader 4. Next:

- Explore **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** to listen to live ticks.
- Check the **[API Reference](../API_Reference/MT4Account.md)** for all 40+ available terminal methods.
- Learn about high-level risk management and auto-normalization in **[MT4Sugar](../API_Reference/MT4Sugar.md)**.
