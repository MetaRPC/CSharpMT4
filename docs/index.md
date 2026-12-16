---
title: "MetaTrader 4 API — C# SDK"
hide:
  - navigation
  - toc
---

# MetaTrader 4 API — C# SDK

> ℹ️ **Account ID / Session ID**: When connecting via `Connect` / `ConnectEx`, MetaRPC automatically generates a terminal session GUID and returns it in `terminalInstanceGuid`. There is no need to call `GetId` or supply an `id` header prior to connecting. Subsequent calls (such as subscriptions or order requests) use this session ID automatically.

!!! info "Use the MT4 SDK with MetaRPC"

    MetaRPC provides APIs and hosted terminal infrastructure for developers. Build your client on Windows, macOS or Linux; you control your broker accounts and trading decisions.

    Start with the API setup guide, try the browser playground, or connect a trade-copying workflow.

    [API setup and pricing](https://mrpc.pro/start/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=csharpmt4_setup)

    [Try the API playground](https://mrpc.pro/api?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=csharpmt4_playground#live-code)

    [Explore trade copying](https://mrpc.pro/start/copier?lang=en&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=csharpmt4_copier)

[Inspect the C# REST example in LiveCodes](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt4--csharp%22). It shows the headers for `GET https://mt4.mrpc.pro/AccountSummary` without connecting. Keep secrets out of the editor. [Connect an MT4 demo terminal](https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&utm_source=github&utm_medium=referral&utm_campaign=mt4_first_read&utm_content=csharpmt4_en) before running the copied program privately. It prints only the HTTP status.

<details>
<summary>MT4 request headers in 16 languages</summary>
<p>
<a lang="en" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-en-csharp%22">English</a> ·
<a lang="es" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-es-csharp%22">Español</a> ·
<a lang="pt" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-pt-csharp%22">Português</a> ·
<a lang="fr" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-fr-csharp%22">Français</a> ·
<a lang="ru" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-ru-csharp%22">Русский</a> ·
<a lang="zh" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-zh-csharp%22">中文</a> ·
<a lang="ja" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-ja-csharp%22">日本語</a> ·
<a lang="ko" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-ko-csharp%22">한국어</a> ·
<a lang="vi" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-vi-csharp%22">Tiếng Việt</a> ·
<a lang="id" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-id-csharp%22">Bahasa Indonesia</a> ·
<a lang="th" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-th-csharp%22">ไทย</a> ·
<a lang="tr" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-tr-csharp%22">Türkçe</a> ·
<a lang="ar" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-ar-csharp%22">العربية</a> ·
<a lang="hi" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-hi-csharp%22">हिन्दी</a> ·
<a lang="bn" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-bn-csharp%22">বাংলা</a> ·
<a lang="ur" dir="auto" href="https://livecodes.io/?mode=result&amp;config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&amp;htmlAttrs=data-lab%3D%22mt4-ur-csharp%22">اردو</a>
</p>
</details>

<div class="hx-wrap" markdown="0">

<div class="hx-hero">
  <p class="hx-sub">Complete C# SDK for MetaTrader 4 trading automation via gRPC — connect, stream live ticks, and execute trades from any .NET application.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">API Layers</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">Protocol</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Cloud Terminal</span></div>
    <div class="hx-stat"><span class="hx-statV">.NET 8+</span><span class="hx-statL">Runtime</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Get Started</div>
      <div class="hx-gcTitle">Quick Start</div>
      <p class="hx-gcDesc">Your first project from scratch in 10 minutes. Connect, read your balance, place a trade.</p>
      <div class="hx-gcCount">10 min · hands-on</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Learn</div>
      <div class="hx-gcTitle">Getting Started</div>
      <p class="hx-gcDesc">New here? Start with setup, configuration and an overview of how the SDK is organized.</p>
      <div class="hx-gcCount">setup · overview</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Architecture</div>
      <div class="hx-gcTitle">Project Map</div>
      <p class="hx-gcDesc">Architecture overview — how low-level, mid-level and sugar layers fit together.</p>
      <div class="hx-gcCount">structure · layers</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference</div>
      <div class="hx-gcTitle">Glossary</div>
      <p class="hx-gcDesc">MT4 terms, return codes, enums and concepts — a reference while you build.</p>
      <div class="hx-gcCount">terms · concepts</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT5Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference · Low-level</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">Direct gRPC / protobuf layer. Maximum control over every request and response.</p>
      <div class="hx-gcCount">raw gRPC · full control</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference · Mid-level</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">Clean wrapper over MT4Account with native C# types and convenience methods.</p>
      <div class="hx-gcCount">30–50% less code</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Reference · High-level</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">One-liner operations, risk-based sizing and smart defaults for fast strategies.</p>
      <div class="hx-gcCount">one-liners · risk sizing</div>
    </div>
  </a>

</div>

</div>
