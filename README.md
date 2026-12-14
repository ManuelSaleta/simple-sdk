# Simple.Sdk

[![CI](https://github.com/ManuelSaleta/simple-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/ManuelSaleta/simple-sdk/actions/workflows/ci.yml)
[![Publish to NuGet](https://github.com/ManuelSaleta/simple-sdk/actions/workflows/publish.yaml/badge.svg)](https://github.com/ManuelSaleta/simple-sdk/actions/workflows/publish.yaml)
[![NuGet Version](https://img.shields.io/nuget/v/Simple.Sdk.svg?style=flat-square)](https://www.nuget.org/packages/Simple.Sdk/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![.NET Compatibility](https://img.shields.io/badge/.NET-%3E%3D%2010.0-512BD4.svg?style=flat-square)](https://dotnet.microsoft.com/)

Lightweight, DRY generic client provider SDK for .NET 10, built for homelab and automation services (`sync-sharp`, `jarvis-sharp`, etc.). Published under **[ChaoticDreams](https://www.nuget.org/profiles/ChaoticDreams)** via NuGet Trusted Publishing (OIDC) and GitHub Packages.

## Installation

```bash
dotnet add package Simple.Sdk
```

## Features

- **`IClientProvider<TClient>`** generic abstraction exposing:
  - `Task<ClientResponse?> PostAsync(Message message, CancellationToken cancellationToken = default)`
  - `Task<ClientResponse?> UpdateAsync(string messageId, Message message, CancellationToken cancellationToken = default)`
  - `Task<ClientResponse?> ReadAsync(ReadRequest? request = null, CancellationToken cancellationToken = default)`
- **`SlackClient`** supporting both **Incoming Webhooks** and **Bot Token (`chat.postMessage`, `chat.update`, `conversations.history`, `conversations.replies`)**.
- **Graceful no-op** when unconfigured (returns `null` instead of throwing).
- **Zero third-party Slack SDK bloat** — built directly on `HttpClient` + `System.Text.Json`.
- **DI Helper**: `services.AddSlackClient(...)` via delegate, `SlackClientOptions`, or `IConfiguration`.

## Quick Start

### 1. Register via Dependency Injection

```csharp
using Simple.Sdk.Abstractions;
using Simple.Sdk.Extensions;
using Simple.Sdk.Models;
using Simple.Sdk.Slack;

builder.Services.AddSlackClient(opts =>
{
    opts.WebhookUrl = Environment.GetEnvironmentVariable("SLACK_WEBHOOK_URL");
    opts.BotToken = Environment.GetEnvironmentVariable("SLACK_BOT_TOKEN");
    opts.DefaultChannel = Environment.GetEnvironmentVariable("SLACK_NOTIFICATION_CHANNEL");
});
```

### 2. Inject and Use `IClientProvider<SlackClient>`

```csharp
public class MovieNotificationService(IClientProvider<SlackClient> slack)
{
    public async Task NotifyCompletedAsync(string title, int year, CancellationToken ct)
    {
        var response = await slack.PostAsync(new Message($"🎬 Downloaded *{title}* ({year})"), ct);
        // response is null when Slack is unconfigured (graceful no-op)
    }

    public async Task<ClientResponse?> GetRecentMessagesAsync(CancellationToken ct)
    {
        return await slack.ReadAsync(new ReadRequest { Limit = 10 }, ct);
    }
}
```

## Publishing

Packages are published automatically via GitHub Actions without any stored long-lived API keys:

- **NuGet Trusted Publishing (OIDC):** `.github/workflows/publish.yaml` exchanges a short-lived GitHub OIDC token via `NuGet/login@v1` (scoped to the `dev` environment under `ChaoticDreams`) and pushes `.nupkg` + `.snupkg` to [NuGet.org](https://www.nuget.org/packages/Simple.Sdk/).
- **GitHub Packages:** Simultaneously publishes `Simple.Sdk` to [GitHub Packages](https://github.com/ManuelSaleta/simple-sdk/pkgs/nuget/Simple.Sdk) using `GITHUB_TOKEN`.
- **CI (`.github/workflows/ci.yml`):** Restores, builds, runs unit tests, and verifies `dotnet pack` on every push and pull request to `main`.

## License

This project is licensed under the [MIT License](LICENSE).
