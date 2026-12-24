---
title: "TIL - when a local model won't fit, try dropping the drafter before the context"
date: 2026-12-23T00:00:00-06:00
description: "Installing the Basalt inference engine natively on Windows, fitting a 30B model on a 16 GB card by turning off drafting, and wiring it into pi with a small start/stop script."
tags: ["til", "claude"]
---

One project today: getting [Basalt](https://github.com/jesdga95/basalt), an inference engine for NVIDIA Blackwell cards, running natively on my Windows desktop. Claude Code did the typing. The machine is an RTX 5070 Ti (16 GB), a 7800X3D and 32 GB of RAM, and it ended up serving Muse Glimmer 1.5 30B at about 63 tokens per second.

## The install is a zip and one command

There's no installer and nothing to compile. Check the driver first (`nvidia-smi`, 580 or newer), then download the `windows-x64` zip from the releases page, compare its hash with the one GitHub lists, and extract it. From that folder:

```powershell
Get-FileHash .\basalt-v0.11.0-windows-x64.zip -Algorithm SHA256   # before extracting
uv sync                     # private Python environment in .venv
.\bin\basalt.exe doctor     # checks driver, GPU, cuBLAS, Python and the port
```

The one dependency to watch is cuBLAS 13, which the zip doesn't include. I already had the CUDA 13 toolkit installed, so `doctor` found it. Without the toolkit, NVIDIA's two cuBLAS DLLs can go next to `basalt.exe`.

Lesson: run `doctor` before downloading a model. It's a much cheaper way to find a missing DLL than after 15 GB.

## Basalt isn't a llama.cpp frontend

I had this muddled at first. Basalt is its own engine, and it doesn't load GGUFs. It needs models in its own `.basalt` format, so none of the files I already had were any use to it.

That made choosing a model the real decision. The standard Muse pack needs 14.6 GiB for weights plus 1.74 GiB for its drafter, which is already too much for a 16 GB card. Muse is a dense model, so there are no experts to push out to system RAM either. I went with a community pack at about 3 bits per weight, listed in Basalt's docs for 16 GB cards:

```powershell
uv tool run --from huggingface-hub hf download `
  florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt `
  Muse-Glimmer-1.5-30B-STQ-3.00bpw-Attn3.50.basalt --local-dir models
```

By Basalt's published numbers, it agrees with the original model's top token 92.4% of the time, against 93.1% for the bigger standard pack.

## The drafter was the thing to cut

The first start failed:

```text
error: muse did not load: --max-context 65536 needs 2495 MiB, 1240 MiB available; lower --max-context
```

The error says to lower the context, and that turned out to be the wrong lever. Basalt has a dry-run mode, `--gpu-plan`, that works out the memory layout without loading any weights:

```powershell
.\bin\basalt.exe --model models\Muse-Glimmer-1.5-30B-STQ-3.00bpw-Attn3.50.basalt `
  --serve --gpu 0 --kv int8 --max-context 65536 --spec 0 --gpu-plan
```

With my usual desktop apps open, the plans came out like this:

| Context | Drafting | VRAM reserve | Fits? |
| --- | --- | --- | --- |
| 65,536 | on | 300 MiB | no, 546 MiB short |
| 32,768 | on | 300 MiB | no, 325 MiB short |
| 65,536 | off | 1,024 MiB (default) | yes |

Halving the context saved only about 220 MiB. Turning off the drafter, the small extra model that guesses ahead to speed up replies, saved about 2 GiB. I gave up some speed and kept the whole context.

The working config:

```json {title="basalt_config.json"}
{
  "version": 2,
  "models": [
    {
      "model": "models/Muse-Glimmer-1.5-30B-STQ-3.00bpw-Attn3.50.basalt",
      "alias": "muse",
      "gpu": 0,
      "kv": "int8",
      "max-context": 65536,
      "spec": 0
    }
  ],
  "server": { "host": "127.0.0.1", "port": 8090 }
}
```

Start it with `.\bin\basalt.exe serve --config basalt_config.json`. The same address serves an OpenAI-compatible API at `/v1` and a web console with a chat, stats and logs.

Lesson: an error message names one fix, not necessarily the best one. Look for a dry run and compare a few.

## What it does on this card

| Test | Result |
| --- | --- |
| Model load | about 5 seconds |
| Writing and coding | about 63 tok/s |
| Reading an 11,500-token prompt | 4.8 seconds |
| Reading a 33,900-token prompt | 14.6 seconds |
| VRAM left while running | about 2.2 GB |

These are quick checks, not a proper benchmark. It also handled a tool call and found a word buried in both long prompts, but that says little about how good the answers are.

One surprise: I assumed the Twitch stream in a background tab was eating VRAM. All of Chrome was using about half a gigabyte, so the stream stayed.

## Wiring it into pi

Pi reads custom models from `~/.pi/agent/models.json`. This goes under `providers`:

```json
"basalt": {
  "baseUrl": "http://127.0.0.1:8090/v1",
  "api": "openai-completions",
  "apiKey": "basalt",
  "models": [
    {
      "id": "muse",
      "name": "Basalt Muse Glimmer 1.5 30B",
      "contextWindow": 65536,
      "maxTokens": 16384,
      "reasoning": true,
      "thinkingLevelMap": {
        "off": null, "minimal": null,
        "low": "low", "medium": "medium", "high": "high", "xhigh": "xhigh"
      },
      "input": ["text"]
    }
  ]
}
```

The `apiKey` is a dummy value, since the server only listens on this PC and has no key set. The `null` entries hide thinking levels that Muse doesn't have: it treats "none" as "low", so there's no real off switch.

## A script, because it holds the GPU

While it's running, the server keeps about 11 GB of VRAM, so it has to be easy to stop before a game or another model server. A small `basalt.ps1` handles that:

```powershell
.\basalt.ps1 start      # runs in the background, returns when the model is loaded
.\basalt.ps1 status     # running or not, GPU memory, last speed
.\basalt.ps1 restart    # after a config change
.\basalt.ps1 stop       # frees the VRAM
```

The script expects to sit next to the `basalt` folder:

{{< details summary="Show the full basalt.ps1" >}}

```powershell {title="basalt.ps1"}
# basalt.ps1 - start, stop and check the Basalt server
#
#   .\basalt.ps1 start          start in the background and wait until the model is loaded
#   .\basalt.ps1 stop           stop it and free the graphics memory
#   .\basalt.ps1 restart        stop + start (use after editing basalt_config.json)
#   .\basalt.ps1 status         is it running, GPU memory, last speed (the default)
#   .\basalt.ps1 test           send one short prompt and show the speed
#   .\basalt.ps1 open           open the web console in the browser
#   .\basalt.ps1 logs           last 40 log lines (add -Follow to keep watching)
#   .\basalt.ps1 config         open basalt_config.json in Notepad

param(
    [ValidateSet('start', 'stop', 'restart', 'status', 'test', 'open', 'logs', 'config', 'help')]
    [string]$Command = 'status',
    [switch]$Follow,
    [int]$TimeoutSec = 180
)

$ErrorActionPreference = 'Stop'
$Root   = Join-Path $PSScriptRoot 'basalt'
$Exe    = Join-Path $Root 'bin\basalt.exe'
$Config = Join-Path $Root 'basalt_config.json'
$Log    = Join-Path $Root 'server.log'

foreach ($f in $Exe, $Config) {
    if (-not (Test-Path -LiteralPath $f)) { Write-Host "Not found: $f" -ForegroundColor Red; exit 1 }
}
$cfg   = Get-Content -LiteralPath $Config -Raw | ConvertFrom-Json
$Port  = 8080
if ($cfg.server.port) { $Port = [int]$cfg.server.port }
$Model = $cfg.models[0].alias
$Url   = "http://127.0.0.1:$Port"

# Only this folder's server: its basalt.exe, its Python server and the hidden cmd.exe that writes the log.
function Get-ServerProcess {
    Get-CimInstance Win32_Process -Filter "Name='basalt.exe' OR Name='python.exe' OR Name='cmd.exe'" | Where-Object {
        $line = [string]$_.CommandLine
        ($_.Name -eq 'basalt.exe' -and $_.ExecutablePath -eq $Exe) -or
        ($_.Name -eq 'python.exe' -and $line.Contains($Exe) -and $line.Contains('serve.server')) -or
        ($_.Name -eq 'cmd.exe'    -and $line.Contains($Exe) -and $line.Contains(' serve --config '))
    }
}

function Get-Health {
    try { Invoke-RestMethod "$Url/health" -TimeoutSec 3 } catch { $null }
}

function Show-Gpu {
    $g = (nvidia-smi --query-gpu=memory.used,memory.total,temperature.gpu --format=csv,noheader,nounits | Select-Object -First 1) -split ',\s*'
    Write-Host ("GPU memory: {0:N1} of {1:N1} GB used, {2} C" -f ([int]$g[0] / 1024), ([int]$g[1] / 1024), $g[2])
}

function Start-Server {
    if (Get-ServerProcess) {
        Write-Host 'Basalt is already running.' -ForegroundColor Yellow
        Show-Status
        return
    }
    $used = Get-NetTCPConnection -LocalPort $Port -State Listen -ErrorAction SilentlyContinue | Select-Object -First 1
    if ($used) {
        $p = Get-Process -Id $used.OwningProcess -ErrorAction SilentlyContinue
        Write-Host "Port $Port is already used by $($p.ProcessName) (PID $($used.OwningProcess)). Not starting." -ForegroundColor Red
        exit 1
    }
    $others = Get-Process -Name 'llama-server', 'strata' -ErrorAction SilentlyContinue
    if ($others) {
        $names = ($others.ProcessName | Sort-Object -Unique) -join ', '
        Write-Host "Warning: $names is also running, so Basalt may not fit in graphics memory." -ForegroundColor Yellow
    }

    if (Test-Path -LiteralPath $Log) { Move-Item -LiteralPath $Log -Destination "$Log.old" -Force }
    Write-Host "Starting Basalt ($Model)..."
    $cmdArgs = '/d /s /c ""{0}" serve --config "{1}" > "{2}" 2>&1"' -f $Exe, $Config, $Log
    Start-Process -FilePath $env:ComSpec -ArgumentList $cmdArgs -WorkingDirectory $Root -WindowStyle Hidden

    $sw = [Diagnostics.Stopwatch]::StartNew()
    while ($sw.Elapsed.TotalSeconds -lt $TimeoutSec) {
        Start-Sleep -Seconds 1
        $h = Get-Health
        if ($h -and $h.loaded) {
            Write-Host ("Ready after {0:N0} s." -f $sw.Elapsed.TotalSeconds) -ForegroundColor Green
            Write-Host "Console: $Url"
            Write-Host "API:     $Url/v1  (model: $Model)"
            Show-Gpu
            return
        }
        if ($sw.Elapsed.TotalSeconds -gt 3 -and -not (Get-ServerProcess)) {
            Write-Host 'Basalt stopped while starting. Last log lines:' -ForegroundColor Red
            Get-Content -LiteralPath $Log -Tail 15 -ErrorAction SilentlyContinue
            exit 1
        }
    }
    Write-Host "Not ready after $TimeoutSec s, but still running. Check: .\basalt.ps1 logs" -ForegroundColor Yellow
    exit 1
}

function Stop-Server {
    $procs = @(Get-ServerProcess)
    if (-not $procs) { Write-Host 'Basalt is not running.'; return }
    Write-Host 'Stopping Basalt...'
    $procs | ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
    foreach ($i in 1..20) {
        if (-not (Get-ServerProcess)) {
            Start-Sleep -Milliseconds 500      # give the driver a moment to release the memory
            Write-Host 'Stopped.' -ForegroundColor Green
            Show-Gpu
            return
        }
        Start-Sleep -Milliseconds 500
    }
    Write-Host 'Some Basalt processes are still running:' -ForegroundColor Red
    Get-ServerProcess | Select-Object ProcessId, Name | Format-Table
    exit 1
}

function Show-Status {
    $h = Get-Health
    if ($h -and $h.loaded) {
        Write-Host "Running: $($h.model), context $($h.max_context), $Url" -ForegroundColor Green
        try {
            $s = Invoke-RestMethod "$Url/v1/status" -TimeoutSec 3
            if ($s.last_timings) { Write-Host ("Last reply: {0:N0} tokens/s, {1} requests so far" -f $s.last_timings.predicted_per_second, $s.activity.requests) }
        } catch { }
    }
    elseif (Get-ServerProcess) { Write-Host 'Process is running, but the model is not loaded (yet).' -ForegroundColor Yellow }
    else { Write-Host 'Basalt is not running.' }
    Show-Gpu
}

function Test-Server {
    $h = Get-Health
    if (-not ($h -and $h.loaded)) { Write-Host 'Basalt is not ready. Run: .\basalt.ps1 start' -ForegroundColor Red; exit 1 }
    $body = @{
        model = $Model; max_tokens = 400; reasoning_effort = 'low'
        messages = @(@{ role = 'user'; content = 'In two sentences, what is basalt?' })
    } | ConvertTo-Json -Depth 5
    $r = Invoke-RestMethod "$Url/v1/chat/completions" -Method Post -ContentType 'application/json' -Body $body -TimeoutSec 120
    Write-Host $r.choices[0].message.content
    Write-Host ("{0:N0} tokens/s" -f $r.timings.predicted_per_second) -ForegroundColor Green
}

switch ($Command) {
    'start'   { Start-Server }
    'stop'    { Stop-Server }
    'restart' { Stop-Server; Start-Server }
    'status'  { Show-Status }
    'test'    { Test-Server }
    'open'    { Start-Process $Url }
    'config'  { Start-Process notepad.exe -ArgumentList "`"$Config`"" }
    'help'    { Get-Content -LiteralPath $PSCommandPath -TotalCount 10 | ForEach-Object { $_ -replace '^# ?', '' } }
    'logs'    {
        if (-not (Test-Path -LiteralPath $Log)) { Write-Host "No log yet: $Log"; exit 1 }
        if ($Follow) { Get-Content -LiteralPath $Log -Tail 40 -Wait } else { Get-Content -LiteralPath $Log -Tail 40 }
    }
}
```

{{< /details >}}

The useful detail is in `stop`. One running server is several processes: a launcher, Python and the engine itself. The script matches them by this install's path rather than killing everything named `python.exe`. And `start` polls `/health` until `loaded` is true, because the server can answer before the model is ready.

---

*One engine installed, one failed start, one drafter benched, and one Twitch stream cleared of all charges.*
