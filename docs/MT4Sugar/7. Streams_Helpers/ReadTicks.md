# MT4Sugar · `ReadTicks`

> Live tick stream for a single symbol (thin alias over `OnSymbolTickAsync`).

**Check the first MT4 quote.** Match the exact broker symbol, including any suffix. For a bid of 1.08420, an ask of 1.08432 and a point size of 0.00001, the spread is 12 points. Convert both prices to integer points before subtracting (`108432 - 108420`).

The [offline C# example](https://github.com/MetaRPC/MetaRPC/blob/1ef1c6dbab8c80caa2a58cc87d8b22f184f969ae/quote-check/Quote.cs) uses a clock at 10,000 ms. A quote stamped 9,800 ms is 200 ms old. Change the timestamp to 7,999 ms to see `stale`. The two-second cutoff is just for this exercise. Compare timestamps on the same clock and in the same units.

[Watch the MT4 WebSocket walkthrough](https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quote_stream&utm_content=csharpmt4_en) to compare the subscription, incoming quotes and cleanup in the console. Use the SDK calls below in your application.

<details>
<summary>MT4 WebSocket walkthrough in 15 more languages</summary>
<p><a lang="es" hreflang="es" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_es">Español</a> · <a lang="pt" hreflang="pt" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_pt">Português</a> · <a lang="fr" hreflang="fr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_fr">Français</a> · <a lang="ru" hreflang="ru" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_ru">Русский</a> · <a lang="zh" hreflang="zh" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_zh">中文</a> · <a lang="ja" hreflang="ja" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_ja">日本語</a> · <a lang="ko" hreflang="ko" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_ko">한국어</a> · <a lang="vi" hreflang="vi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_vi">Tiếng Việt</a> · <a lang="id" hreflang="id" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_id">Bahasa Indonesia</a> · <a lang="th" hreflang="th" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_th">ไทย</a> · <a lang="tr" hreflang="tr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_tr">Türkçe</a> · <a lang="ar" hreflang="ar" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_ar">العربية</a> · <a lang="hi" hreflang="hi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_hi">हिन्दी</a> · <a lang="bn" hreflang="bn" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_bn">বাংলা</a> · <a lang="ur" hreflang="ur" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=csharpmt4_ur">اردو</a></p>
</details>

→ extension method on **[`MT4Service`](../../MT4Service/Streaming_Methods.md)** — Sugar is just a readable shortcut over the service.

---

## What it does

Live tick stream for one symbol as an `IAsyncEnumerable` — consume with `await foreach`, stop via the `CancellationToken`. A thin reader over the service's tick subscription.

## Signature

```csharp
IAsyncEnumerable<OnSymbolTickData> ReadTicks(string symbol, CancellationToken ct = default)
```

## Parameters

| Parameter | Type | Default | Meaning |
| --------- | ---- | ------- | ------- |
| `symbol` | `string` | — | Instrument, e.g. `"EURUSD"`. |
| `ct` | `CancellationToken` | `default` | Cancellation token — your off-switch for the stream. |

## Returns

`IAsyncEnumerable<OnSymbolTickData>` — each item's `.SymbolTick` has `Symbol`, `Bid`, `Ask`, `Time`.

## Example

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(3));
await foreach (var t in svc.ReadTicks("EURUSD", cts.Token))
    Console.WriteLine($"{t.SymbolTick?.Bid}/{t.SymbolTick?.Ask}");
```

## Scenario

Watch price for a few seconds, acting on each tick, then stop via the token.

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
try
{
    await foreach (var t in svc.ReadTicks("EURUSD", cts.Token))
        if (t.SymbolTick.Bid > 1.1000) { Console.WriteLine("level hit"); break; }
}
catch (OperationCanceledException) { }
```

## Notes

* **Cancel to stop.** Use a `CancellationTokenSource` with `CancelAfter`, and catch `OperationCanceledException`.
* Full lifecycle & reconnect behavior: [gRPC Streaming](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

## See also

* [`ReadTrades`](ReadTrades.md)
* [MT4Sugar overview](../MT4Sugar.Overview.md) · [MT4Service · Subscriptions](../../MT4Service/Streaming_Methods.md)
