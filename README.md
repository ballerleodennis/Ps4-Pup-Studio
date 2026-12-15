Ich baue dir ein Bootstrap-Skript, das den kompletten Ordner- und Dateibaum anlegt (Kernbibliothek, WinForms-GUI, Schlüsseltresor, Doku mit Offset-/Segment-Legende), das Tool syntaxprüft, einen Launcher kompiliert und die GUI direkt startet.

**Ausführen:** Skript als `Build-PS4PupStudio.ps1` speichern → Rechtsklick „Mit PowerShell ausführen“ (oder `powershell -ExecutionPolicy Bypass -File .\Build-PS4PupStudio.ps1`). Danach liegt alles in `.\PS4-PUP-Studio\` und die GUI öffnet sich.

```powershell
<#
    PS4-PUP-Studio - Bootstrap / Builder
    Legt Projektstruktur + Quellcode an, prüft Syntax, baut Launcher, startet das Tool.
    Parameter:
      -Root <Pfad>   Zielordner (Default: .\PS4-PUP-Studio neben diesem Skript)
      -NoLaunch      Nur bauen, nicht starten
#>
[CmdletBinding()]
param(
    [string]$Root,
    [switch]$NoLaunch
)
$ErrorActionPreference = 'Stop'

if (-not $Root) {
    $base = if ($PSScriptRoot) { $PSScriptRoot } else { (Get-Location).Path }
    $Root = Join-Path $base 'PS4-PUP-Studio'
}
$Root = [IO.Path]::GetFullPath($Root)

Write-Host ''
Write-Host '  PS4 PUP Studio - Builder' -ForegroundColor Cyan
Write-Host ('  Ziel: ' + $Root) -ForegroundColor DarkGray
Write-Host ''

$dirs = @('app','lib','keys','docs','build','work','work\decrypted','out','samples','logs','reports')
foreach ($d in $dirs) { $p = Join-Path $Root $d; if (-not (Test-Path -LiteralPath $p)) { $null = New-Item -ItemType Directory -Path $p -Force } }

$utf8Bom = New-Object System.Text.UTF8Encoding($true)
function Write-Text {
    param([string]$Path,[string]$Content)
    $full = Join-Path $Root $Path
    $parent = Split-Path -Parent $full
    if (-not (Test-Path -LiteralPath $parent)) { $null = New-Item -ItemType Directory -Path $parent -Force }
    [IO.File]::WriteAllText($full, $Content, $utf8Bom)
    Write-Host ('  + ' + $Path) -ForegroundColor DarkGreen
}

# =====================================================================================
# 1) KERNBIBLIOTHEK
# =====================================================================================
Write-Text 'lib\PS4Pup.psm1' @'
<#
  PS4Pup.psm1 - Kernbibliothek für PS4 PUP Studio
  Parser, Extraktor, Vergleichs-Engine, Krypto, Packer, Offset-Annotation.
  Reines PowerShell 5.1, keine externen Abhängigkeiten.
#>

$script:HeaderSize = 0x20
$script:EntrySize  = 0x20
$script:MagicBytes = [byte[]](0x53,0x43,0x45,0x55,0x46,0x00,0x00,0x00)   # "SCEUF\0\0\0"

# ------------------------------------------------------------------------------------
# Segment-ID-Legende (erweiterbar über keys\idmap.json)
# ------------------------------------------------------------------------------------
$script:SegmentMap = @{
    0x0001 = 'eap_kbl - Early-Access-Partition Key Blob (Schlüsselbund Bootloader)'
    0x0002 = 'wlan_firmware - WLAN-Firmware (Marvell-WLAN-Modul)'
    0x0003 = 'mt7697_firmware - MediaTek MT7697 (Bluetooth/WLAN-Koprozessor)'
    0x0004 = 'usb_stor - USB-Massenspeicher / Speicher-Stack'
    0x0005 = 'sflash0 - Serial-Flash 0 (Secure-Boot-/Bootloader-Bereich)'
    0x0006 = 'sflash0s1 - Serial-Flash Sub-Partition 0/1'
    0x0007 = 'sflash0s1.crypt - verschlüsselte Variante von sflash0s1'
    0x0008 = 'coreos - CoreOS-Image (Kernel + Basissystem)'
    0x0009 = 'coreos.crypt - verschlüsselte Variante von coreos'
    0x000A = 'emmc - eMMC-Image (System-/Daten-Partitionen)'
    0x000B = 'bd_firmware - Blu-ray-Laufwerk-Firmware'
    0x000C = 'southbridge - Southbridge-Firmware'
    0x000D = 'syscon - Systemcontroller-Firmware'
    0x000E = 'icc - Integrated Circuit Controller / Sensorik'
    0x000F = 'av_control - Audio/Video-Control-Block'
    0x0010 = 'kernel - Kernel-Image'
    0x0011 = 'kernel_modules - Kernelmodule'
    0x0012 = 'secure_modules - signierte Systemmodule'
    0x0013 = 'fs_image - Dateisystem-Image'
    0x0014 = 'vsh - Visual Shell (System-Oberfläche)'
    0x0015 = 'vsh_data - UI-Ressourcen'
    0x0016 = 'app_data - Anwendungsdaten'
    0x0017 = 'drivers - Treiber'
    0x0018 = 'firmware_extra - zusätzliche Firmware-Blobs'
    0x0019 = 'license - Lizenz-/Rechte-Daten'
    0x001A = 'toc - Inhaltsverzeichnis / Manifest'
    0x001B = 'keys - Schlüsselmaterial'
    0x001C = 'boot - Boot-Konfiguration'
    0x001D = 'recovery - Recovery-Image'
    0x001E = 'debug - Debug-/Entwickler-Build'
    0x001F = 'meta - Metadaten'
}

function Get-SegmentMeaning {
    param([uint32]$Id)
    if ($script:SegmentMap.ContainsKey([int]$Id)) { return $script:SegmentMap[[int]$Id] }
    if ($Id -ge 0x0004 -and $Id -le 0x000F) { return 'System-/Boot-Segment (Bereich 0x0004-0x000F, nicht einzeln dokumentiert)' }
    if ($Id -ge 0x0010 -and $Id -le 0x001F) { return 'Kernel-/Modul-Segment (Bereich 0x0010-0x001F)' }
    if ($Id -ge 0x0020 -and $Id -le 0x00FF) { return 'Userspace-/System-Segment (Bereich 0x0020-0x00FF)' }
    return ('Unbekannte Segment-ID - Bedeutung in docs\SEGMENTS.md oder keys\idmap.json ergänzen')
}

function Get-SegmentMap { return $script:SegmentMap.Clone() }

# ------------------------------------------------------------------------------------
# Hilfsfunktionen
# ------------------------------------------------------------------------------------
function Convert-HexToBytes {
    param([Parameter(Mandatory)][string]$Hex)
    $clean = ($Hex -replace '0x','' -replace '[\s:_-]','')
    if ($clean.Length % 2 -ne 0) { throw 'Hex-String hat ungerade Länge.' }
    $out = New-Object byte[] ($clean.Length / 2)
    for ($i = 0; $i -lt $out.Length; $i++) { $out[$i] = [Convert]::ToByte($clean.Substring($i * 2, 2), 16) }
    return $out
}

function Convert-BytesToHex {
    param([byte[]]$Bytes)
    return (($Bytes | ForEach-Object { $_.ToString('X2') }) -join '')
}

function Get-RangeHash {
    param([string]$Path,[long]$Offset,[long]$Length)
    $fs = [IO.File]::Open($Path,'Open','Read','ReadWrite')
    try {
        $null = $fs.Seek($Offset,'Begin')
        $sha = [Security.Cryptography.SHA256]::Create()
        $buf = New-Object byte[] 1048576
        $remaining = $Length
        while ($remaining -gt 0) {
            $toRead = [int][Math]::Min($buf.Length, $remaining)
            $n = $fs.Read($buf, 0, $toRead)
            if ($n -le 0) { break }
            $null = $sha.TransformBlock($buf, 0, $n, $null, 0)
            $remaining -= $n
        }
        $null = $sha.TransformFinalBlock((New-Object byte[] 0), 0, 0)
        $hash = $sha.Hash
        $sha.Dispose()
        return (Convert-BytesToHex $hash)
    } finally { $fs.Dispose() }
}

function Get-RangeEntropy {
    param([string]$Path,[long]$Offset,[long]$Length,[int]$SampleBytes = 262144)
    $fs = [IO.File]::Open($Path,'Open','Read','ReadWrite')
    try {
        $null = $fs.Seek($Offset,'Begin')
        $take = [int][Math]::Min($SampleBytes, $Length)
        $buf = New-Object byte[] $take
        $n = $fs.Read($buf, 0, $take)
        if ($n -le 0) { return 0.0 }
        $hist = New-Object int[] 256
        for ($i = 0; $i -lt $n; $i++) { $hist[$buf[$i]]++ }
        $e = 0.0
        for ($i = 0; $i -lt 256; $i++) {
            if ($hist[$i] -gt 0) {
                $p = $hist[$i] / $n
                $e -= $p * [Math]::Log($p, 2)
            }
        }
        return [Math]::Round($e, 4)
    } finally { $fs.Dispose() }
}

# ------------------------------------------------------------------------------------
# Header / Eintragstabelle
# ------------------------------------------------------------------------------------
function Read-PupHeader {
    param([Parameter(Mandatory)][string]$Path)
    if (-not (Test-Path -LiteralPath $Path)) { throw "Datei nicht gefunden: $Path" }
    $fi = Get-Item -LiteralPath $Path
    if ($fi.Length -lt $script:HeaderSize) { throw 'Datei ist kleiner als ein PUP-Header (0x20 Bytes).' }
    $fs = [IO.File]::Open($Path,'Open','Read','ReadWrite')
    try {
        $b = New-Object byte[] $script:HeaderSize
        if ($fs.Read($b, 0, $script:HeaderSize) -lt $script:HeaderSize) { throw 'Header unvollständig lesbar.' }
        $magicOk = $true
        for ($i = 0; $i -lt 8; $i++) { if ($b[$i] -ne $script:MagicBytes[$i]) { $magicOk = $false; break } }
        return [pscustomobject]@{
            Path             = (Resolve-Path -LiteralPath $Path).ProviderPath
            ActualFileSize   = [uint64]$fi.Length
            Magic            = (Convert-BytesToHex $b[0..7])
            MagicOk          = $magicOk
            Version          = [BitConverter]::ToUInt32($b, 0x08)
            DeclaredFileSize = [BitConverter]::ToUInt32($b, 0x0C)
            EntryCount       = [BitConverter]::ToUInt32($b, 0x10)
            Flags            = [BitConverter]::ToUInt32($b, 0x14)
            Reserved18       = [BitConverter]::ToUInt64($b, 0x18)
            TableOffset      = [uint64]$script:HeaderSize
        }
    } finally { $fs.Dispose() }
}

function Read-PupEntries {
    param([Parameter(Mandatory)][string]$Path,[int]$MaxEntries = 200000)
    $h = Read-PupHeader -Path $Path
    if (-not $h.MagicOk) { throw 'Kein PUP-Container: Magic "SCEUF" fehlt.' }
    $count = [int]$h.EntryCount
    if ($count -le 0) { throw 'Eintragstabelle ist leer (EntryCount = 0).' }
    if ($count -gt $MaxEntries) { throw "EntryCount unrealistisch hoch: $count" }
    $tableEnd = [uint64]($script:HeaderSize + ($count * $script:EntrySize))
    if ($tableEnd -gt $h.ActualFileSize) { throw 'Eintragstabelle ragt über das Dateiende hinaus.' }
    $nameBase = $tableEnd
    $fs = [IO.File]::Open($Path,'Open','Read','ReadWrite')
    try {
        $fs.Position = [long]$h.TableOffset
        $list = New-Object System.Collections.Generic.List[object]
        for ($i = 0; $i -lt $count; $i++) {
            $b = New-Object byte[] $script:EntrySize
            if ($fs.Read($b, 0, $script:EntrySize) -ne $script:EntrySize) { break }
            $id       = [BitConverter]::ToUInt32($b, 0x00)
            $nameOff  = [BitConverter]::ToUInt32($b, 0x04)
            $nameSize = [BitConverter]::ToUInt32($b, 0x08)
            $dataOff  = [BitConverter]::ToUInt64($b, 0x0C)
            $dataSize = [BitConverter]::ToUInt64($b, 0x14)
            $reserved = [BitConverter]::ToUInt32($b, 0x1C)
            $name = ''
            if ($nameSize -gt 0 -and $nameSize -le 1024) {
                $abs = $nameBase + $nameOff
                if ($abs + $nameSize -le $h.ActualFileSize) {
                    $keep = $fs.Position
                    $fs.Position = [long]$abs
                    $nb = New-Object byte[] $nameSize
                    $null = $fs.Read($nb, 0, $nameSize)
                    $fs.Position = $keep
                    $name = [Text.Encoding]::ASCII.GetString($nb).TrimEnd([char]0)
                }
            }
            $valid = ($dataOff + $dataSize -le $h.ActualFileSize)
            $list.Add([pscustomobject]@{
                Index       = $i
                Id          = $id
                IdHex       = ('0x{0:X4}' -f $id)
                NameOffset  = $nameOff
                NameSize    = $nameSize
                Name        = $name
                DataOffset  = $dataOff
                DataSize    = $dataSize
                Reserved    = $reserved
                RangeValid  = $valid
                Meaning     = (Get-SegmentMeaning -Id $id)
                Sha256      = $null
                Entropy     = $null
            })
        }
        return ,$list
    } finally { $fs.Dispose() }
}

function Get-PupSummary {
    param([Parameter(Mandatory)][string]$Path)
    $h = Read-PupHeader -Path $Path
    $entries = Read-PupEntries -Path $Path
    $total = 0L; foreach ($e in $entries) { $total += $e.DataSize }
    return [pscustomobject]@{
        Header = $h
        Entries = $entries
        SegmentCount = $entries.Count
        PayloadBytes = $total
        UniqueIds = ($entries | Select-Object -ExpandProperty Id -Unique).Count
        InvalidRanges = ($entries | Where-Object { -not $_.RangeValid }).Count
    }
}

# ------------------------------------------------------------------------------------
# Extraktion
# ------------------------------------------------------------------------------------
function Expand-Pup {
    param(
        [Parameter(Mandatory)][string]$Path,
        [Parameter(Mandatory)][string]$OutDir,
        [switch]$Hash,
        [switch]$Entropy
    )
    $entries = Read-PupEntries -Path $Path
    if (-not (Test-Path -LiteralPath $OutDir)) { $null = New-Item -ItemType Directory -Path $OutDir -Force }
    $fs = [IO.File]::Open($Path,'Open','Read','ReadWrite')
    try {
        $manifest = New-Object System.Collections.Generic.List[object]
        foreach ($e in $entries) {
            $leaf = if ($e.Name) { ($e.Name -replace '[\\/]','_') } else { '' }
            if (-not $leaf) { $leaf = ('segment_{0:X4}_{1}.bin' -f $e.Id, $e.Index) }
            $leaf = ($leaf -replace '[<>:"|?*]','_')
            $fileName = ('{0:X4}_{1}' -f $e.Id, $leaf)
            $target = Join-Path $OutDir $fileName
            if ($e.RangeValid -and $e.DataSize -gt 0) {
                $null = $fs.Seek([long]$e.DataOffset,'Begin')
                $out = [IO.File]::Create($target)
                try {
                    $remaining = [long]$e.DataSize
                    $buf = New-Object byte[] 1048576
                    while ($remaining -gt 0) {
                        $toRead = [int][Math]::Min($buf.Length, $remaining)
                        $n = $fs.Read($buf, 0, $toRead)
                        if ($n -le 0) { break }
                        $out.Write($buf, 0, $n)
                        $remaining -= $n
                    }
                } finally { $out.Dispose() }
                if ($Hash)    { $e.Sha256  = Get-RangeHash -Path $Path -Offset $e.DataOffset -Length $e.DataSize }
                if ($Entropy) { $e.Entropy = Get-RangeEntropy -Path $Path -Offset $e.DataOffset -Length $e.DataSize }
            } else {
                $null = [IO.File]::Create($target); 
            }
            $manifest.Add([pscustomobject]@{
                index = $e.Index; id = $e.IdHex; name = $e.Name; file = $fileName
                dataOffset = $e.DataOffset; dataSize = $e.DataSize
                sha256 = $e.Sha256; entropy = $e.Entropy
            })
        }
        $mf = Join-Path $OutDir 'manifest.json'
        [IO.File]::WriteAllText($mf, ($manifest | ConvertTo-Json -Depth 5), (New-Object Text.UTF8Encoding($true)))
        return $manifest
    } finally { $fs.Dispose() }
}

# ------------------------------------------------------------------------------------
# Vergleich
# ------------------------------------------------------------------------------------
function Compare-Pup {
    param([Parameter(Mandatory)][string]$OldPath,[Parameter(Mandatory)][string]$NewPath)
    $old = Read-PupEntries -Path $OldPath
    $new = Read-PupEntries -Path $NewPath
    foreach ($e in $old) { if ($e.RangeValid -and $e.DataSize -gt 0) { $e.Sha256 = Get-RangeHash -Path $OldPath -Offset $e.DataOffset -Length $e.DataSize } }
    foreach ($e in $new) { if ($e.RangeValid -and $e.DataSize -gt 0) { $e.Sha256 = Get-RangeHash -Path $NewPath -Offset $e.DataOffset -Length $e.DataSize } }

    $byIdOld = @{}; foreach ($e in $old) { $byIdOld[[int]$e.Id] = $e }
    $byIdNew = @{}; foreach ($e in $new) { $byIdNew[[int]$e.Id] = $e }

    $rows = New-Object System.Collections.Generic.List[object]
    foreach ($e in $new) {
        if (-not $byIdOld.ContainsKey([int]$e.Id)) {
            $rows.Add([pscustomobject]@{ Status='NEU'; Id=$e.IdHex; Name=$e.Name; SizeOld=$null; SizeNew=$e.DataSize; Delta=[long]$e.DataSize; ShaOld=''; ShaNew=$e.Sha256; OldOffset=$null; NewOffset=$e.DataOffset; Meaning=$e.Meaning })
            continue
        }
        $o = $byIdOld[[int]$e.Id]
        if ($o.Sha256 -ne $e.Sha256 -or $o.DataSize -ne $e.DataSize -or $o.Name -ne $e.Name) {
            $rows.Add([pscustomobject]@{ Status='GEÄNDERT'; Id=$e.IdHex; Name=$e.Name; SizeOld=$o.DataSize; SizeNew=$e.DataSize; Delta=([long]$e.DataSize - [long]$o.DataSize); ShaOld=$o.Sha256; ShaNew=$e.Sha256; OldOffset=$o.DataOffset; NewOffset=$e.DataOffset; Meaning=$e.Meaning })
        } else {
            $rows.Add([pscustomobject]@{ Status='IDENTISCH'; Id=$e.IdHex; Name=$e.Name; SizeOld=$o.DataSize; SizeNew=$e.DataSize; Delta=0; ShaOld=$o.Sha256; ShaNew=$e.Sha256; OldOffset=$o.DataOffset; NewOffset=$e.DataOffset; Meaning=$e.Meaning })
        }
    }
    foreach ($o in $old) {
        if (-not $byIdNew.ContainsKey([int]$o.Id)) {
            $rows.Add([pscustomobject]@{ Status='ENTFERNT'; Id=$o.IdHex; Name=$o.Name; SizeOld=$o.DataSize; SizeNew=$null; Delta=(-1 * [long]$o.DataSize); ShaOld=$o.Sha256; ShaNew=''; OldOffset=$o.DataOffset; NewOffset=$null; Meaning=$o.Meaning })
        }
    }
    return [pscustomobject]@{
        Rows = $rows
        Added = @($rows | Where-Object Status -eq 'NEU').Count
        Removed = @($rows | Where-Object Status -eq 'ENTFERNT').Count
        Changed = @($rows | Where-Object Status -eq 'GEÄNDERT').Count
        Same = @($rows | Where-Object Status -eq 'IDENTISCH').Count
    }
}

function Get-ByteDiff {
    param(
        [Parameter(Mandatory)][string]$PathA,
        [Parameter(Mandatory)][string]$PathB,
        [int]$MaxRanges = 4000,
        [int]$ChunkSize = 1048576
    )
    $a = [IO.File]::Open($PathA,'Open','Read','ReadWrite')
    $b = [IO.File]::Open($PathB,'Open','Read','ReadWrite')
    try {
        $bufA = New-Object byte[] $ChunkSize
        $bufB = New-Object byte[] $ChunkSize
        $pos = [long]0
        $ranges = New-Object System.Collections.Generic.List[object]
        $curStart = -1L; $curLen = 0L; $diffBytes = 0L; $truncated = $false
        while ($true) {
            $na = $a.Read($bufA, 0, $ChunkSize)
            $nb = $b.Read($bufB, 0, $ChunkSize)
            if ($na -le 0 -and $nb -le 0) { break }
            $max = [Math]::Max($na, $nb)
            for ($i = 0; $i -lt $max; $i++) {
                $va = if ($i -lt $na) { [int]$bufA[$i] } else { -1 }
                $vb = if ($i -lt $nb) { [int]$bufB[$i] } else { -1 }
                if ($va -ne $vb) {
                    $diffBytes++
                    if ($curStart -lt 0) { $curStart = $pos + $i; $curLen = 0 }
                    $curLen++
                } elseif ($curStart -ge 0) {
                    $ranges.Add([pscustomobject]@{ Start=$curStart; End=($curStart+$curLen-1); Length=$curLen })
                    $curStart = -1L
                    if ($ranges.Count -ge $MaxRanges) { $truncated = $true; break }
                }
            }
            if ($truncated) { break }
            $pos += $max
        }
        if ($curStart -ge 0) { $ranges.Add([pscustomobject]@{ Start=$curStart; End=($curStart+$curLen-1); Length=$curLen }) }
        return [pscustomobject]@{
            Ranges = $ranges; DiffBytes = $diffBytes; Truncated = $truncated
            SizeA = $a.Length; SizeB = $b.Length; Identical = ($diffBytes -eq 0 -and $a.Length -eq $b.Length)
        }
    } finally { $a.Dispose(); $b.Dispose() }
}

# ------------------------------------------------------------------------------------
# Krypto
# ------------------------------------------------------------------------------------
function Invoke-AesCbc {
    param(
        [Parameter(Mandatory)][string]$InPath,
        [Parameter(Mandatory)][string]$OutPath,
        [Parameter(Mandatory)][string]$KeyHex,
        [Parameter(Mandatory)][string]$IvHex,
        [switch]$Encrypt,
        [ValidateSet('None','PKCS7')][string]$Padding = 'None'
    )
    $key = Convert-HexToBytes $KeyHex
    $iv  = Convert-HexToBytes $IvHex
    if (@(16,24,32) -notcontains $key.Length) { throw 'Key muss 16, 24 oder 32 Bytes lang sein (AES-128/192/256).' }
    if ($iv.Length -ne 16) { throw 'IV muss 16 Bytes (32 Hex-Zeichen) lang sein.' }
    $aes = [Security.Cryptography.Aes]::Create()
    $aes.Mode = [Security.Cryptography.CipherMode]::CBC
    $aes.Padding = [Security.Cryptography.PaddingMode]::$Padding
    $aes.Key = $key
    $aes.IV = $iv
    $in = [IO.File]::Open($InPath,'Open','Read','ReadWrite')
    $out = [IO.File]::Create($OutPath)
    $tf = if ($Encrypt) { $aes.CreateEncryptor() } else { $aes.CreateDecryptor() }
    $cs = New-Object Security.Cryptography.CryptoStream($out, $tf, [Security.Cryptography.CryptoStreamMode]::Write)
    try {
        $in.CopyTo($cs)
    } finally {
        $cs.Dispose(); $out.Dispose(); $in.Dispose(); $aes.Dispose()
    }
}

function Get-KeyTable {
    param([string]$Path)
    if (-not (Test-Path -LiteralPath $Path)) { return @{} }
    $raw = Get-Content -LiteralPath $Path -Raw | ConvertFrom-Json
    $t = @{}
    foreach ($k in $raw.keys) {
        if ($k.id) { $t[$k.id.ToUpper()] = [pscustomobject]@{ Key = $k.key; Iv = $k.iv; Note = $k.note } }
    }
    return $t
}

function Save-KeyTable {
    param([string]$Path,$Rows)
    $obj = [pscustomobject]@{
        version = 1
        note = 'key/iv = Hex. AES-128 = 32 Hex-Zeichen. Werte je Firmware/Entry-ID eintragen.'
        keys = @($Rows)
    }
    [IO.File]::WriteAllText($Path, ($obj | ConvertTo-Json -Depth 5), (New-Object Text.UTF8Encoding($true)))
}

# ------------------------------------------------------------------------------------
# Packer / Verschlüsselung im Container
# ------------------------------------------------------------------------------------
function New-Pup {
    param(
        [Parameter(Mandatory)][string]$SourceDir,
        [Parameter(Mandatory)][string]$OutFile,
        [switch]$Encrypt,
        [hashtable]$KeyTable,
        [string]$ManifestPath,
        [uint32]$Version = 0,
        [uint32]$Flags = 0
    )
    $map = @{}
    if ($ManifestPath -and (Test-Path -LiteralPath $ManifestPath)) {
        foreach ($m in (Get-Content -LiteralPath $ManifestPath -Raw | ConvertFrom-Json)) { if ($m.file) { $map[$m.file] = $m } }
    }
    $files = Get-ChildItem -LiteralPath $SourceDir -File | Where-Object { $_.Name -ne 'manifest.json' } | Sort-Object Name
    if ($files.Count -eq 0) { throw 'Quellordner enthält keine Dateien.' }

    $items = New-Object System.Collections.Generic.List[object]
    $seq = 1
    foreach ($f in $files) {
        $id = $null; $name = $null
        if ($map.ContainsKey($f.Name)) { $id = [Convert]::ToUInt32($map[$f.Name].id, 16); $name = $map[$f.Name].name }
        if ($null -eq $id -and $f.Name -match '^([0-9A-Fa-f]{1,4})_(.+)$') { $id = [Convert]::ToUInt32($Matches[1], 16); $name = $Matches[2] }
        if ($null -eq $id) { $id = [uint32]$seq }
        if (-not $name) { $name = $f.Name }
        $seq++
        $items.Add([pscustomobject]@{ Id = [uint32]$id; Name = $name; Path = $f.FullName; Size = [uint64]$f.Length })
    }

    $count = $items.Count
    $tableEnd = [uint64]($script:HeaderSize + ($count * $script:EntrySize))
    $nameBytes = @()
    $nameCursor = 0UL
    foreach ($it in $items) {
        $nb = [Text.Encoding]::ASCII.GetBytes($it.Name)
        $nameBytes += ,$nb
        $it | Add-Member -NotePropertyName NameOffset -NotePropertyValue ([uint32]$nameCursor) -Force
        $nameCursor += [uint64]$nb.Length
    }
    $dataStart = $tableEnd + $nameCursor
    if ($dataStart % 16 -ne 0) { $dataStart += (16 - ($dataStart % 16)) }

    $cursor = $dataStart
    foreach ($it in $items) {
        $it | Add-Member -NotePropertyName DataOffset -NotePropertyValue ([uint64]$cursor) -Force
        $cursor += [uint64]$it.Size
        if ($cursor % 16 -ne 0) { $cursor += (16 - ($cursor % 16)) }
    }
    $totalSize = $cursor

    $fs = [IO.File]::Create($OutFile)
    $bw = New-Object IO.BinaryWriter($fs)
    try {
        $bw.Write($script:MagicBytes)
        $bw.Write([uint32]$Version)
        $bw.Write([uint32]$totalSize)
        $bw.Write([uint32]$count)
        $bw.Write([uint32]$Flags)
        $bw.Write([uint64]0)
        foreach ($it in $items) {
            $bw.Write([uint32]$it.Id)
            $bw.Write([uint32]$it.NameOffset)
            $bw.Write([uint32]$nameBytes[$items.IndexOf($it)].Length)
            $bw.Write([uint64]$it.DataOffset)
            $bw.Write([uint64]$it.Size)
            $bw.Write([uint32]0)
        }
        foreach ($nb in $nameBytes) { $bw.Write($nb) }
        $bw.Flush()
        foreach ($it in $items) {
            $fs.Position = [long]$it.DataOffset
            $bytes = [IO.File]::ReadAllBytes($it.Path)
            $keyEntry = $null
            if ($Encrypt -and $KeyTable) {
                $idKey = ('0X{0:X4}' -f $it.Id)
                if ($KeyTable.ContainsKey($idKey)) { $keyEntry = $KeyTable[$idKey] }
            }
            if ($keyEntry -and $keyEntry.Key -and $keyEntry.Iv) {
                $aes = [Security.Cryptography.Aes]::Create()
                $aes.Mode = [Security.Cryptography.CipherMode]::CBC
                $aes.Padding = [Security.Cryptography.PaddingMode]::None
                $aes.Key = Convert-HexToBytes $keyEntry.Key
                $aes.IV = Convert-HexToBytes $keyEntry.Iv
                $enc = $aes.CreateEncryptor()
                $padded = $bytes
                if ($padded.Length % 16 -ne 0) {
                    $pad = 16 - ($padded.Length % 16)
                    $padded = New-Object byte[] ($bytes.Length + $pad)
                    [Array]::Copy($bytes, $padded, $bytes.Length)
                }
                $out = $enc.TransformFinalBlock($padded, 0, $padded.Length)
                $bw.Write($out)
                $aes.Dispose()
            } else {
                $bw.Write($bytes)
            }
        }
    } finally { $bw.Dispose(); $fs.Dispose() }
    return $totalSize
}

# ------------------------------------------------------------------------------------
# Offset-Annotation
# ------------------------------------------------------------------------------------
function Get-OffsetMeaning {
    param([Parameter(Mandatory)][long]$Offset,[Parameter(Mandatory)]$Header,$Entries)
    if ($Offset -lt 0x08) { return 'HEADER 0x00: Magic "SCEUF\0\0\0" - Container-Signatur (8 Bytes)' }
    if ($Offset -lt 0x0C) { return 'HEADER 0x08: Version/Typ (uint32)' }
    if ($Offset -lt 0x10) { return 'HEADER 0x0C: deklarierte Gesamtgröße des Containers (uint32)' }
    if ($Offset -lt 0x14) { return 'HEADER 0x10: Anzahl der Einträge in der Tabelle (uint32)' }
    if ($Offset -lt 0x18) { return 'HEADER 0x14: Flags / Attribut-Bits (uint32)' }
    if ($Offset -lt 0x20) { return 'HEADER 0x18: reserviert / unbekannt (8 Bytes)' }
    $tableEnd = 0x20 + ([int]$Header.EntryCount * 0x20)
    if ($Offset -lt $tableEnd) {
        $rel = $Offset - 0x20
        $idx = [int][Math]::Floor($rel / 0x20)
        $fo  = [int]($rel % 0x20)
        $field = switch ($fo) {
            { $_ -lt 4 }  { 'Entry-ID (uint32) - bestimmt Segmenttyp und Schlüssel' }
            { $_ -lt 8 }  { 'Dateiname-Offset, relativ zur Namensbasis (uint32)' }
            { $_ -lt 12 } { 'Dateiname-Länge in Bytes (uint32)' }
            { $_ -lt 20 } { 'Daten-Offset, absolut in der Datei (uint64)' }
            { $_ -lt 28 } { 'Daten-Größe in Bytes (uint64)' }
            default       { 'reserviert (uint32)' }
        }
        $idHex = if ($idx -lt $Entries.Count) { $Entries[$idx].IdHex } else { '??' }
        return ('ENTRY-TABELLE, Eintrag #{0} (ID {1}), Feld +0x{2:X2}: {3}' -f $idx, $idHex, $fo, $field)
    }
    $nameBase = $tableEnd
    $nameEnd = $nameBase
    foreach ($e in $Entries) { $cand = $nameBase + $e.NameOffset + $e.NameSize; if ($cand -gt $nameEnd) { $nameEnd = $cand } }
    if ($Offset -lt $nameEnd) { return 'NAMENSBEREICH: ASCII-Dateinamen der Einträge' }
    foreach ($e in $Entries) {
        if ($Offset -ge $e.DataOffset -and $Offset -lt ($e.DataOffset + $e.DataSize)) {
            return ('DATENBEREICH von Eintrag #{0} (ID {1} / {2}) - lokaler Offset +0x{3:X}' -f $e.Index, $e.IdHex, $e.Name, ($Offset - $e.DataOffset))
        }
    }
    return 'Bereich außerhalb der bekannten Struktur (Padding, Signatur oder Restdaten)'
}

function Get-StructureMap {
    param([Parameter(Mandatory)][string]$Path)
    $h = Read-PupHeader -Path $Path
    $entries = Read-PupEntries -Path $Path
    $rows = New-Object System.Collections.Generic.List[object]
    for ($o = 0; $o -lt 0x20; $o++) { $rows.Add([pscustomobject]@{ Offset=('0x{0:X8}' -f $o); Meaning=(Get-OffsetMeaning -Offset $o -Header $h -Entries $entries) }) }
    $tableEnd = 0x20 + ($entries.Count * 0x20)
    for ($o = 0x20; $o -lt $tableEnd; $o++) { $rows.Add([pscustomobject]@{ Offset=('0x{0:X8}' -f $o); Meaning=(Get-OffsetMeaning -Offset $o -Header $h -Entries $entries) }) }
    foreach ($e in $entries) { $rows.Add([pscustomobject]@{ Offset=('0x{0:X8}' -f $e.DataOffset); Meaning=(Get-OffsetMeaning -Offset $e.DataOffset -Header $h -Entries $entries) }) }
    return $rows
}

Export-ModuleMember -Function *
'@

# =====================================================================================
# 2) GUI
# =====================================================================================
Write-Text 'app\Main.ps1' @'
<#
  PS4 PUP Studio - GUI
  Start über PS4-PUP-Studio.cmd (STA erforderlich) oder:
  powershell -NoProfile -STA -ExecutionPolicy Bypass -File app\Main.ps1
#>
param([string]$StartPath)
$ErrorActionPreference = 'Stop'
Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing
[Windows.Forms.Application]::EnableVisualStyles()

$script:Root = Split-Path -Parent $PSScriptRoot
Import-Module (Join-Path $script:Root 'lib\PS4Pup.psm1') -Force

$script:KeysPath = Join-Path $script:Root 'keys\keys.json'
$script:LogPath  = Join-Path $script:Root ('logs\session_{0}.log' -f (Get-Date -Format 'yyyyMMdd_HHmmss'))
$script:PupPath  = $null
$script:PupEntries = $null
$script:CompareRows = $null
$script:HexFile = $null

function Write-Log {
    param([string]$Msg,[string]$Level = 'INFO')
    $line = '[{0}] {1,-5} {2}' -f (Get-Date -Format 'HH:mm:ss'), $Level, $Msg
    if ($script:LogBox) { $script:LogBox.AppendText($line + "`r`n"); $script:LogBox.SelectionStart = $script:LogBox.TextLength; $script:LogBox.ScrollToCaret() }
    $null = [IO.File]::AppendAllText($script:LogPath, $line + "`r`n", (New-Object Text.UTF8Encoding($true)))
    [Windows.Forms.Application]::DoEvents()
}
function Set-Status {
    param([string]$Msg,[string]$Level = 'INFO')
    if ($script:StatusLabel) { $script:StatusLabel.Text = $Msg }
    Write-Log $Msg $Level
}
function Show-Error {
    param([string]$Msg,[string]$Context = '')
    Set-Status ($Context + ': ' + $Msg) 'FEHLER'
    $null = [Windows.Forms.MessageBox]::Show(($Context + "`r`n`r`n" + $Msg), 'PS4 PUP Studio', 'OK', 'Error')
}

# ------------------------------------------------------------------ Formular
$form = New-Object Windows.Forms.Form
$form.Text = 'PS4 PUP Studio - Firmware-Container: Analyse, Krypto, Vergleich'
$form.Size = New-Object Drawing.Size(1240, 880)
$form.StartPosition = 'CenterScreen'
$form.MinimumSize = New-Object Drawing.Size(1000, 700)
$form.Font = New-Object Drawing.Font('Segoe UI', 9)

$menu = New-Object Windows.Forms.MenuStrip
$mDatei = New-Object Windows.Forms.ToolStripMenuItem 'Datei'
$miOpen = New-Object Windows.Forms.ToolStripMenuItem 'PUP öffnen...'
$miExit = New-Object Windows.Forms.ToolStripMenuItem 'Beenden'
$mDatei.DropDownItems.AddRange(@($miOpen, (New-Object Windows.Forms.ToolStripSeparator), $miExit))
$mTools = New-Object Windows.Forms.ToolStripMenuItem 'Werkzeuge'
$miKeys = New-Object Windows.Forms.ToolStripMenuItem 'Schlüsseltresor neu laden'
$miHash = New-Object Windows.Forms.ToolStripMenuItem 'Hash-Manifest exportieren'
$mTools.DropDownItems.AddRange(@($miKeys, $miHash))
$mHelp = New-Object Windows.Forms.ToolStripMenuItem 'Hilfe'
$miDocs = New-Object Windows.Forms.ToolStripMenuItem 'Offset-/Segment-Doku'
$mHelp.DropDownItems.Add($miDocs)
$menu.Items.AddRange(@($mDatei, $mTools, $mHelp))
$form.MainMenuStrip = $menu
$form.Controls.Add($menu)

$status = New-Object Windows.Forms.StatusStrip
$script:StatusLabel = New-Object Windows.Forms.ToolStripStatusLabel
$script:StatusLabel.Text = 'Bereit.'
$status.Items.Add($script:StatusLabel)
$form.Controls.Add($status)

$tabs = New-Object Windows.Forms.TabControl
$tabs.Dock = 'Fill'
$form.Controls.Add($tabs)

# ------------------------------------------------------------------ Tab: Entschlüsseln / Extrahieren
$tabExtract = New-Object Windows.Forms.TabPage 'Entschlüsseln / Extrahieren'
$tabs.TabPages.Add($tabExtract)

$pnlTop = New-Object Windows.Forms.Panel; $pnlTop.Dock = 'Top'; $pnlTop.Height = 76
$tabExtract.Controls.Add($pnlTop)
$lblPup = New-Object Windows.Forms.Label 'PUP-Datei:'; $lblPup.Location = New-Object Drawing.Point(8, 10); $lblPup.AutoSize = $true
$txtPup = New-Object Windows.Forms.TextBox; $txtPup.Location = New-Object Drawing.Point(80, 8); $txtPup.Width = 780; $txtPup.ReadOnly = $true
$btnPup = New-Object Windows.Forms.Button; $btnPup.Text = 'Durchsuchen...'; $btnPup.Location = New-Object Drawing.Point(870, 6); $btnPup.Width = 120
$btnParse = New-Object Windows.Forms.Button; $btnParse.Text = 'Parsen'; $btnParse.Location = New-Object Drawing.Point(1000, 6); $btnParse.Width = 120
$btnAll = New-Object Windows.Forms.Button; $btnAll.Text = 'Alles extrahieren'; $btnAll.Location = New-Object Drawing.Point(80, 38); $btnAll.Width = 150
$btnSel = New-Object Windows.Forms.Button; $btnSel.Text = 'Auswahl extrahieren'; $btnSel.Location = New-Object Drawing.Point(238, 38); $btnSel.Width = 150
$btnDec = New-Object Windows.Forms.Button; $btnDec.Text = 'Auswahl entschlüsseln'; $btnDec.Location = New-Object Drawing.Point(396, 38); $btnDec.Width = 160
$btnManifest = New-Object Windows.Forms.Button; $btnManifest.Text = 'Manifest (JSON)'; $btnManifest.Location = New-Object Drawing.Point(564, 38); $btnManifest.Width = 150
$pnlTop.Controls.AddRange(@($lblPup,$txtPup,$btnPup,$btnParse,$btnAll,$btnSel,$btnDec,$btnManifest))

$gridPup = New-Object Windows.Forms.DataGridView
$gridPup.Dock = 'Fill'; $gridPup.ReadOnly = $true; $gridPup.AllowUserToAddRows = $false
$gridPup.SelectionMode = 'FullRowSelect'; $gridPup.RowHeadersVisible = $false
$gridPup.AutoSizeColumnsMode = 'DisplayedCells'
$null = $gridPup.Columns.Add('Index','#')
$null = $gridPup.Columns.Add('IdHex','ID')
$null = $gridPup.Columns.Add('Name','Dateiname')
$null = $gridPup.Columns.Add('DataOffset','Daten-Offset')
$null = $gridPup.Columns.Add('DataSize','Größe')
$null = $gridPup.Columns.Add('RangeValid','Bereich OK')
$null = $gridPup.Columns.Add('Entropy','Entropie')
$null = $gridPup.Columns.Add('Meaning','Bedeutung')
$gridPup.Columns['DataOffset'].DefaultCellStyle.Format = 'X8'
$tabExtract.Controls.Add($gridPup)

# ------------------------------------------------------------------ Tab: Verschlüsseln / Packen
$tabPack = New-Object Windows.Forms.TabPage 'Verschlüsseln / Packen'
$tabs.TabPages.Add($tabPack)
$lblSrc = New-Object Windows.Forms.Label 'Quellordner:'; $lblSrc.Location = New-Object Drawing.Point(12, 14); $lblSrc.AutoSize = $true
$txtSrc = New-Object Windows.Forms.TextBox; $txtSrc.Location = New-Object Drawing.Point(110, 12); $txtSrc.Width = 720
$btnSrc = New-Object Windows.Forms.Button; $btnSrc.Text = 'Wählen...'; $btnSrc.Location = New-Object Drawing.Point(840, 10); $btnSrc.Width = 110
$lblOut = New-Object Windows.Forms.Label 'Ziel-PUP:'; $lblOut.Location = New-Object Drawing.Point(12, 46); $lblOut.AutoSize = $true
$txtOut = New-Object Windows.Forms.TextBox; $txtOut.Location = New-Object Drawing.Point(110, 44); $txtOut.Width = 720
$btnOut = New-Object Windows.Forms.Button; $btnOut.Text = 'Speichern unter...'; $btnOut.Location = New-Object Drawing.Point(840, 42); $btnOut.Width = 110
$chkEnc = New-Object Windows.Forms.CheckBox 'Segmente mit Tresor-Keys verschlüsseln (AES-128-CBC)'
$chkEnc.Location = New-Object Drawing.Point(110, 74); $chkEnc.AutoSize = $true
$btnPack = New-Object Windows.Forms.Button; $btnPack.Text = 'PUP bauen'; $btnPack.Location = New-Object Drawing.Point(110, 104); $btnPack.Width = 180; $btnPack.Height = 30
$lblPackHint = New-Object Windows.Forms.Label
$lblPackHint.Location = New-Object Drawing.Point(12, 148); $lblPackHint.Size = New-Object Drawing.Size(1140, 260)
$lblPackHint.Text = @'
Aufbau des Quellordners (Namensschema wird ausgewertet):

    0001_eap_kbl.bin      -> Entry-ID 0x0001, Dateiname "eap_kbl"
    0008_coreos.crypt     -> Entry-ID 0x0008, Dateiname "coreos.crypt"

Fehlt das ID-Präfix, wird eine laufende ID vergeben.
Liegt im Ordner eine manifest.json (aus der Extraktion), werden exakte ID, Name und
Reihenfolge daraus übernommen - ideal für Round-Trips und gepatchte Firmwares.

Der Packer schreibt Header, Eintragstabelle, Namensbereich und Daten neu,
berechnet alle Offsets und die Gesamtgröße neu und richtet Daten auf 16 Bytes aus.
'@
$tabPack.Controls.AddRange(@($lblSrc,$txtSrc,$btnSrc,$lblOut,$txtOut,$btnOut,$chkEnc,$btnPack,$lblPackHint))

# ------------------------------------------------------------------ Tab: Vergleich
$tabDiff = New-Object Windows.Forms.TabPage 'Firmware-Vergleich'
$tabs.TabPages.Add($tabDiff)
$pnlDiff = New-Object Windows.Forms.Panel; $pnlDiff.Dock = 'Top'; $pnlDiff.Height = 110
$tabDiff.Controls.Add($pnlDiff)
$lblOld = New-Object Windows.Forms.Label 'Alte Firmware:'; $lblOld.Location = New-Object Drawing.Point(8, 12); $lblOld.AutoSize = $true
$txtOld = New-Object Windows.Forms.TextBox; $txtOld.Location = New-Object Drawing.Point(110, 10); $txtOld.Width = 700
$btnOld = New-Object Windows.Forms.Button; $btnOld.Text = 'Durchsuchen...'; $btnOld.Location = New-Object Drawing.Point(818, 8); $btnOld.Width = 110
$lblNew = New-Object Windows.Forms.Label 'Neue Firmware:'; $lblNew.Location = New-Object Drawing.Point(8, 42); $lblNew.AutoSize = $true
$txtNew = New-Object Windows.Forms.TextBox; $txtNew.Location = New-Object Drawing.Point(110, 40); $txtNew.Width = 700
$btnNew = New-Object Windows.Forms.Button; $btnNew.Text = 'Durchsuchen...'; $btnNew.Location = New-Object Drawing.Point(818, 38); $btnNew.Width = 110
$btnCompare = New-Object Windows.Forms.Button; $btnCompare.Text = 'Vergleichen'; $btnCompare.Location = New-Object Drawing.Point(110, 70); $btnCompare.Width = 150; $btnCompare.Height = 30
$btnDiffExport = New-Object Windows.Forms.Button; $btnDiffExport.Text = 'Report exportieren (HTML/CSV)'; $btnDiffExport.Location = New-Object Drawing.Point(268, 70); $btnDiffExport.Width = 230; $btnDiffExport.Height = 30
$lblDiffSummary = New-Object Windows.Forms.Label; $lblDiffSummary.Location = New-Object Drawing.Point(510, 76); $lblDiffSummary.AutoSize = $true; $lblDiffSummary.Font = New-Object Drawing.Font('Segoe UI', 9, [Drawing.FontStyle]::Bold)
$pnlDiff.Controls.AddRange(@($lblOld,$txtOld,$btnOld,$lblNew,$txtNew,$btnNew,$btnCompare,$btnDiffExport,$lblDiffSummary))

$gridDiff = New-Object Windows.Forms.DataGridView
$gridDiff.Dock = 'Fill'; $gridDiff.ReadOnly = $true; $gridDiff.AllowUserToAddRows = $false
$gridDiff.SelectionMode = 'FullRowSelect'; $gridDiff.RowHeadersVisible = $false
$gridDiff.AutoSizeColumnsMode = 'DisplayedCells'
$null = $gridDiff.Columns.Add('Status','Status')
$null = $gridDiff.Columns.Add('IdHex','ID')
$null = $gridDiff.Columns.Add('Name','Dateiname')
$null = $gridDiff.Columns.Add('SizeOld','Größe alt')
$null = $gridDiff.Columns.Add('SizeNew','Größe neu')
$null = $gridDiff.Columns.Add('Delta','Delta')
$null = $gridDiff.Columns.Add('ShaOld','SHA-256 alt')
$null = $gridDiff.Columns.Add('ShaNew','SHA-256 neu')
$null = $gridDiff.Columns.Add('Meaning','Bedeutung')
$tabDiff.Controls.Add($gridDiff)

# ------------------------------------------------------------------ Tab: Hex-Inspektor
$tabHex = New-Object Windows.Forms.TabPage 'Hex-Inspektor / Offsets'
$tabs.TabPages.Add($tabHex)
$pnlHex = New-Object Windows.Forms.Panel; $pnlHex.Dock = 'Top'; $pnlHex.Height = 76
$tabHex.Controls.Add($pnlHex)
$lblHexFile = New-Object Windows.Forms.Label 'Datei:'; $lblHexFile.Location = New-Object Drawing.Point(8, 12); $lblHexFile.AutoSize = $true
$txtHexFile = New-Object Windows.Forms.TextBox; $txtHexFile.Location = New-Object Drawing.Point(60, 10); $txtHexFile.Width = 760
$btnHexFile = New-Object Windows.Forms.Button; $btnHexFile.Text = 'Öffnen...'; $btnHexFile.Location = New-Object Drawing.Point(828, 8); $btnHexFile.Width = 110
$lblHexOff = New-Object Windows.Forms.Label 'Offset:'; $lblHexOff.Location = New-Object Drawing.Point(8, 44); $lblHexOff.AutoSize = $true
$txtHexOff = New-Object Windows.Forms.TextBox; $txtHexOff.Location = New-Object Drawing.Point(60, 42); $txtHexOff.Width = 120; $txtHexOff.Text = '0'
$btnHexGo = New-Object Windows.Forms.Button; $btnHexGo.Text = 'Anzeigen'; $btnHexGo.Location = New-Object Drawing.Point(190, 40); $btnHexGo.Width = 100
$btnHexPrev = New-Object Windows.Forms.Button; $btnHexPrev.Text = '-512'; $btnHexPrev.Location = New-Object Drawing.Point(298, 40); $btnHexPrev.Width = 70
$btnHexNext = New-Object Windows.Forms.Button; $btnHexNext.Text = '+512'; $btnHexNext.Location = New-Object Drawing.Point(374, 40); $btnHexPrev.Width = 70; $btnHexNext.Width = 70
$btnHexScan = New-Object Windows.Forms.Button; $btnHexScan.Text = 'Struktur scannen'; $btnHexScan.Location = New-Object Drawing.Point(450, 40); $btnHexScan.Width = 160
$pnlHex.Controls.AddRange(@($lblHexFile,$txtHexFile,$btnHexFile,$lblHexOff,$txtHexOff,$btnHexGo,$btnHexPrev,$btnHexNext,$btnHexScan))

$split = New-Object Windows.Forms.SplitContainer
$split.Dock = 'Fill'; $split.SplitterDistance = 780
$tabHex.Controls.Add($split)
$txtHex = New-Object Windows.Forms.TextBox
$txtHex.Multiline = $true; $txtHex.ScrollBars = 'Both'; $txtHex.WordWrap = $false
$txtHex.Font = New-Object Drawing.Font('Consolas', 9); $txtHex.ReadOnly = $true; $txtHex.Dock = 'Fill'
$split.Panel1.Controls.Add($txtHex)
$gridAnn = New-Object Windows.Forms.DataGridView
$gridAnn.Dock = 'Fill'; $gridAnn.ReadOnly = $true; $gridAnn.AllowUserToAddRows = $false
$gridAnn.RowHeadersVisible = $false; $gridAnn.AutoSizeColumnsMode = 'DisplayedCells'
$null = $gridAnn.Columns.Add('Offset','Offset')
$null = $gridAnn.Columns.Add('Meaning','Bedeutung / Feld')
$split.Panel2.Controls.Add($gridAnn)

# ------------------------------------------------------------------ Tab: Schlüsseltresor
$tabKeys = New-Object Windows.Forms.TabPage 'Schlüsseltresor'
$tabs.TabPages.Add($tabKeys)
$pnlKeys = New-Object Windows.Forms.Panel; $pnlKeys.Dock = 'Top'; $pnlKeys.Height = 110
$tabKeys.Controls.Add($pnlKeys)
$btnKeyLoad = New-Object Windows.Forms.Button; $btnKeyLoad.Text = 'Laden'; $btnKeyLoad.Location = New-Object Drawing.Point(8, 8); $btnKeyLoad.Width = 110
$btnKeySave = New-Object Windows.Forms.Button; $btnKeySave.Text = 'Speichern'; $btnKeySave.Location = New-Object Drawing.Point(124, 8); $btnKeySave.Width = 110
$btnKeySeed = New-Object Windows.Forms.Button; $btnKeySeed.Text = 'ID-Legende übernehmen'; $btnKeySeed.Location = New-Object Drawing.Point(240, 8); $btnKeySeed.Width = 190
$lblKeyHint = New-Object Windows.Forms.Label
$lblKeyHint.Location = New-Object Drawing.Point(8, 40); $lblKeyHint.Size = New-Object Drawing.Size(1150, 60)
$lblKeyHint.Text = 'Key = 32 Hex-Zeichen (AES-128). IV = 32 Hex-Zeichen. Beides ohne Leerzeichen, 0x wird ignoriert.' + "`r`n" + 'Ohne Padding: Nutzlast muss ein Vielfaches von 16 Bytes sein. Der Packer padded automatisch mit Nullbytes.'
$pnlKeys.Controls.AddRange(@($btnKeyLoad,$btnKeySave,$btnKeySeed,$lblKeyHint))

$gridKeys = New-Object Windows.Forms.DataGridView
$gridKeys.Dock = 'Fill'; $gridKeys.AllowUserToAddRows = $true; $gridKeys.RowHeadersVisible = $false
$gridKeys.AutoSizeColumnsMode = 'DisplayedCells'
$null = $gridKeys.Columns.Add('id','ID (z.B. 0x0001)')
$null = $gridKeys.Columns.Add('key','Key (Hex)')
$null = $gridKeys.Columns.Add('iv','IV (Hex)')
$null = $gridKeys.Columns.Add('note','Notiz / Segment')
$tabKeys.Controls.Add($gridKeys)

$grpAes = New-Object Windows.Forms.GroupBox
$grpAes.Text = 'AES-Rohwerkzeug (freie Datei, Key/IV manuell)'
$grpAes.Dock = 'Bottom'; $grpAes.Height = 150
$tabKeys.Controls.Add($grpAes)
$lblAesIn = New-Object Windows.Forms.Label 'Datei:'; $lblAesIn.Location = New-Object Drawing.Point(10, 24); $lblAesIn.AutoSize = $true
$txtAesIn = New-Object Windows.Forms.TextBox; $txtAesIn.Location = New-Object Drawing.Point(70, 22); $txtAesIn.Width = 640
$btnAesIn = New-Object Windows.Forms.Button; $btnAesIn.Text = '...'; $btnAesIn.Location = New-Object Drawing.Point(716, 20); $btnAesIn.Width = 40
$lblAesKey = New-Object Windows.Forms.Label 'Key:'; $lblAesKey.Location = New-Object Drawing.Point(10, 54); $lblAesKey.AutoSize = $true
$txtAesKey = New-Object Windows.Forms.TextBox; $txtAesKey.Location = New-Object Drawing.Point(70, 52); $txtAesKey.Width = 300
$lblAesIv = New-Object Windows.Forms.Label 'IV:'; $lblAesIv.Location = New-Object Drawing.Point(384, 54); $lblAesIv.AutoSize = $true
$txtAesIv = New-Object Windows.Forms.TextBox; $txtAesIv.Location = New-Object Drawing.Point(412, 52); $txtAesIv.Width = 300
$chkAesPad = New-Object Windows.Forms.CheckBox 'PKCS7-Padding'; $chkAesPad.Location = New-Object Drawing.Point(70, 82); $chkAesPad.AutoSize = $true
$btnAesDec = New-Object Windows.Forms.Button; $btnAesDec.Text = 'Entschlüsseln -> Datei'; $btnAesDec.Location = New-Object Drawing.Point(230, 78); $btnAesDec.Width = 180
$btnAesEnc = New-Object Windows.Forms.Button; $btnAesEnc.Text = 'Verschlüsseln -> Datei'; $btnAesEnc.Location = New-Object Drawing.Point(418, 78); $btnAesEnc.Width = 180
$grpAes.Controls.AddRange(@($lblAesIn,$txtAesIn,$btnAesIn,$lblAesKey,$txtAesKey,$lblAesIv,$txtAesIv,$chkAesPad,$btnAesDec,$btnAesEnc))

# ------------------------------------------------------------------ Tab: Entwickler
$tabDev = New-Object Windows.Forms.TabPage 'Entwickler'
$tabs.TabPages.Add($tabDev)
$pnlDev = New-Object Windows.Forms.Panel; $pnlDev.Dock = 'Top'; $pnlDev.Height = 90
$tabDev.Controls.Add($pnlDev)
$btnDevHash = New-Object Windows.Forms.Button; $btnDevHash.Text = 'Hash-Manifest der geladenen PUP'; $btnDevHash.Location = New-Object Drawing.Point(8, 8); $btnDevHash.Width = 260
$btnDevEntropy = New-Object Windows.Forms.Button; $btnDevEntropy.Text = 'Entropie-Scan'; $btnDevEntropy.Location = New-Object Drawing.Point(276, 8); $btnDevEntropy.Width = 150
$btnDevStruct = New-Object Windows.Forms.Button; $btnDevStruct.Text = 'Struktur-Map exportieren'; $btnDevStruct.Location = New-Object Drawing.Point(434, 8); $btnDevStruct.Width = 200
$btnDevVerify = New-Object Windows.Forms.Button; $btnDevVerify.Text = 'Container-Integrität prüfen'; $btnDevVerify.Location = New-Object Drawing.Point(642, 8); $btnDevVerify.Width = 220
$lblDevCmd = New-Object Windows.Forms.Label 'Freier Ausdruck (Modul-Kontext):'; $lblDevCmd.Location = New-Object Drawing.Point(8, 44); $lblDevCmd.AutoSize = $true
$txtDevCmd = New-Object Windows.Forms.TextBox; $txtDevCmd.Location = New-Object Drawing.Point(230, 42); $txtDevCmd.Width = 620
$btnDevRun = New-Object Windows.Forms.Button; $btnDevRun.Text = 'Ausführen'; $btnDevRun.Location = New-Object Drawing.Point(858, 40); $btnDevRun.Width = 110
$pnlDev.Controls.AddRange(@($btnDevHash,$btnDevEntropy,$btnDevStruct,$btnDevVerify,$lblDevCmd,$txtDevCmd,$btnDevRun))

$script:LogBox = New-Object Windows.Forms.TextBox
$script:LogBox.Multiline = $true; $script:LogBox.ScrollBars = 'Vertical'; $script:LogBox.Dock = 'Fill'
$script:LogBox.Font = New-Object Drawing.Font('Consolas', 9); $script:LogBox.ReadOnly = $true
$tabDev.Controls.Add($script:LogBox)

# ------------------------------------------------------------------ Tab: Doku
$tabDocs = New-Object Windows.Forms.TabPage 'Doku / Offset-Legende'
$tabs.TabPages.Add($tabDocs)
$txtDocs = New-Object Windows.Forms.RichTextBox
$txtDocs.Dock = 'Fill'; $txtDocs.ReadOnly = $true; $txtDocs.Font = New-Object Drawing.Font('Consolas', 9)
$tabDocs.Controls.Add($txtDocs)

# =====================================================================================
# Logik
# =====================================================================================
function Load-Pup {
    param([string]$Path)
    try {
        $script:PupPath = $Path
        $txtPup.Text = $Path
        $sum = Get-PupSummary -Path $Path
        $script:PupEntries = $sum.Entries
        $gridPup.Rows.Clear()
        foreach ($e in $sum.Entries) {
            $idx = $gridPup.Rows.Add($e.Index, $e.IdHex, $e.Name, $e.DataOffset, $e.DataSize, $e.RangeValid, '', $e.Meaning)
            if (-not $e.RangeValid) { $gridPup.Rows[$idx].DefaultCellStyle.BackColor = [Drawing.Color]::MistyRose }
        }
        $txtHexFile.Text = $Path
        $script:HexFile = $Path
        Set-Status ("Geladen: {0} Segmente, Nutzlast {1:N0} Bytes, Magic OK={2}, Header-Version=0x{3:X}" -f $sum.SegmentCount, $sum.PayloadBytes, $sum.Header.MagicOk, $sum.Header.Version)
        if (-not $sum.Header.MagicOk) { Write-Log 'Warnung: Magic ist nicht "SCEUF". Datei ist evtl. kein PUP-Container.' 'WARN' }
        if ($sum.InvalidRanges -gt 0) { Write-Log ("{0} Einträge zeigen auf Bereiche außerhalb der Datei." -f $sum.InvalidRanges) 'WARN' }
    } catch { Show-Error $_.Exception.Message 'PUP laden' }
}

function Get-SelectedEntries {
    $sel = @()
    foreach ($r in $gridPup.SelectedRows) {
        $i = [int]$r.Cells['Index'].Value
        $sel += $script:PupEntries | Where-Object Index -eq $i
    }
    return $sel
}

$btnPup.Add_Click({
    $dlg = New-Object Windows.Forms.OpenFileDialog
    $dlg.Filter = 'PUP-Dateien (*.pup)|*.pup|Alle Dateien (*.*)|*.*'
    if ($dlg.ShowDialog() -eq 'OK') { Load-Pup $dlg.FileName }
})
$miOpen.Add_Click({ $btnPup.PerformClick() })

$btnParse.Add_Click({ if ($script:PupPath) { Load-Pup $script:PupPath } else { Write-Log 'Keine Datei geladen.' 'WARN' } })

$btnAll.Add_Click({
    if (-not $script:PupPath) { Write-Log 'Keine Datei geladen.' 'WARN'; return }
    $dlg = New-Object Windows.Forms.FolderBrowserDialog
    if ($dlg.ShowDialog() -ne 'OK') { return }
    try {
        Set-Status 'Extrahiere alle Segmente...'
        $m = Expand-Pup -Path $script:PupPath -OutDir $dlg.SelectedPath -Hash -Entropy
        Set-Status ("{0} Segmente extrahiert nach {1}" -f $m.Count, $dlg.SelectedPath)
    } catch { Show-Error $_.Exception.Message 'Extrahieren' }
})

$btnSel.Add_Click({
    $sel = Get-SelectedEntries
    if (-not $sel) { Write-Log 'Keine Auswahl.' 'WARN'; return }
    $dlg = New-Object Windows.Forms.FolderBrowserDialog
    if ($dlg.ShowDialog() -ne 'OK') { return }
    $tmp = Join-Path $script:Root 'work\tmp_sel'
    try {
        Set-Status 'Extrahiere Auswahl...'
        foreach ($e in $sel) {
            $bytes = New-Object byte[] $e.DataSize
            $fs = [IO.File]::OpenRead($script:PupPath)
            try { $null = $fs.Seek([long]$e.DataOffset,'Begin'); $null = $fs.Read($bytes,0,[int]$e.DataSize) } finally { $fs.Dispose() }
            $target = Join-Path $dlg.SelectedPath (('{0:X4}_{1}' -f $e.Id, ($e.Name -replace '[\\/]','_')))
            [IO.File]::WriteAllBytes($target, $bytes)
        }
        Set-Status ("{0} Segmente extrahiert." -f $sel.Count)
    } catch { Show-Error $_.Exception.Message 'Auswahl extrahieren' }
})

$btnDec.Add_Click({
    $sel = Get-SelectedEntries
    if (-not $sel) { Write-Log 'Keine Auswahl.' 'WARN'; return }
    $keys = Get-KeyTable $script:KeysPath
    $dlg = New-Object Windows.Forms.FolderBrowserDialog
    if ($dlg.ShowDialog() -ne 'OK') { return }
    foreach ($e in $sel) {
        $k = $keys[$e.IdHex.ToUpper()]
        if (-not $k) { Write-Log ("Kein Key für ID {0} im Tresor." -f $e.IdHex) 'WARN'; continue }
        $tmp = Join-Path $script:Root ('work\enc_{0:X4}.bin' -f $e.Id)
        try {
            $bytes = New-Object byte[] $e.DataSize
            $fs = [IO.File]::OpenRead($script:PupPath)
            try { $null = $fs.Seek([long]$e.DataOffset,'Begin'); $null = $fs.Read($bytes,0,[int]$e.DataSize) } finally { $fs.Dispose() }
            [IO.File]::WriteAllBytes($tmp, $bytes)
            $out = Join-Path $dlg.SelectedPath (('{0:X4}_{1}.dec' -f $e.Id, ($e.Name -replace '[\\/]','_')))
            Invoke-AesCbc -InPath $tmp -OutPath $out -KeyHex $k.Key -IvHex $k.Iv -Padding None
            Set-Status ("Entschlüsselt: {0}" -f $e.Name)
        } catch { Show-Error $_.Exception.Message ("Entschlüsseln ID {0}" -f $e.IdHex) }
    }
})

$btnManifest.Add_Click({
    if (-not $script:PupEntries) { Write-Log 'Keine PUP geladen.' 'WARN'; return }
    $dlg = New-Object Windows.Forms.SaveFileDialog
    $dlg.Filter = 'JSON (*.json)|*.json'; $dlg.FileName = 'manifest.json'
    if ($dlg.ShowDialog() -ne 'OK') { return }
    $rows = foreach ($e in $script:PupEntries) {
        [pscustomobject]@{ index=$e.Index; id=$e.IdHex; name=$e.Name; dataOffset=$e.DataOffset; dataSize=$e.DataSize }
    }
    [IO.File]::WriteAllText($dlg.FileName, ($rows | ConvertTo-Json -Depth 4), (New-Object Text.UTF8Encoding($true)))
    Set-Status ('Manifest geschrieben: ' + $dlg.FileName)
})
$miHash.Add_Click({ $btnDevHash.PerformClick() })

$btnSrc.Add_Click({ $d = New-Object Windows.Forms.FolderBrowserDialog; if ($d.ShowDialog() -eq 'OK') { $txtSrc.Text = $d.SelectedPath } })
$btnOut.Add_Click({ $d = New-Object Windows.Forms.SaveFileDialog; $d.Filter = 'PUP (*.pup)|*.pup'; if ($d.ShowDialog() -eq 'OK') { $txtOut.Text = $d.FileName } })
$btnPack.Add_Click({
    if (-not $txtSrc.Text -or -not $txtOut.Text) { Write-Log 'Quellordner und Ziel angeben.' 'WARN'; return }
    try {
        Set-Status 'Baue Container...'
        $kt = if ($chkEnc.Checked) { Get-KeyTable $script:KeysPath } else { $null }
        $mp = Join-Path $txtSrc.Text 'manifest.json'
        $size = New-Pup -SourceDir $txtSrc.Text -OutFile $txtOut.Text -Encrypt:$chkEnc.Checked -KeyTable $kt -ManifestPath $mp
        Set-Status ("Container gebaut: {0} Bytes -> {1}" -f $size, $txtOut.Text)
        Load-Pup $txtOut.Text
    } catch { Show-Error $_.Exception.Message 'Packen' }
})

$btnOld.Add_Click({ $d = New-Object Windows.Forms.OpenFileDialog; $d.Filter='PUP (*.pup)|*.pup|Alle Dateien (*.*)|*.*'; if ($d.ShowDialog() -eq 'OK') { $txtOld.Text = $d.FileName } })
$btnNew.Add_Click({ $d = New-Object Windows.Forms.OpenFileDialog; $d.Filter='PUP (*.pup)|*.pup|Alle Dateien (*.*)|*.*'; if ($d.ShowDialog() -eq 'OK') { $txtNew.Text = $d.FileName } })

$btnCompare.Add_Click({
    if (-not $txtOld.Text -or -not $txtNew.Text) { Write-Log 'Beide Firmware-Pfade angeben.' 'WARN'; return }
    try {
        Set-Status 'Vergleiche Container...'
        $res = Compare-Pup -OldPath $txtOld.Text -NewPath $txtNew.Text
        $script:CompareRows = $res.Rows
        $gridDiff.Rows.Clear()
        foreach ($r in $res.Rows) {
            $idx = $gridDiff.Rows.Add($r.Status,$r.IdHex,$r.Name,$r.SizeOld,$r.SizeNew,$r.Delta,$r.ShaOld,$r.ShaNew,$r.Meaning)
            switch ($r.Status) {
                'NEU'       { $gridDiff.Rows[$idx].DefaultCellStyle.BackColor = [Drawing.Color]::Honeydew }
                'ENTFERNT'  { $gridDiff.Rows[$idx].DefaultCellStyle.BackColor = [Drawing.Color]::MistyRose }
                'GEÄNDERT'  { $gridDiff.Rows[$idx].DefaultCellStyle.BackColor = [Drawing.Color]::NavajoWhite }
            }
        }
        $lblDiffSummary.Text = ("Neu: {0}   Entfernt: {1}   Geändert: {2}   Identisch: {3}" -f $res.Added,$res.Removed,$res.Changed,$res.Same)
        Set-Status ("Vergleich fertig. {0} Unterschiede, {1} identische Segmente." -f ($res.Added+$res.Removed+$res.Changed), $res.Same)
    } catch { Show-Error $_.Exception.Message 'Vergleich' }
})

$gridDiff.Add_CellDoubleClick({
    param($sender,$ev)
    if ($ev.RowIndex -lt 0 -or -not $script:CompareRows) { return }
    $row = $script:CompareRows[$ev.RowIndex]
    if ($row.Status -ne 'GEÄNDERT') { return }
    try {
        $res = Get-ByteDiff -PathA $txtOld.Text -PathB $txtNew.Text
        $f = New-Object Windows.Forms.Form
        $f.Text = ('Byte-Diff: {0} ({1}) - {2} Bereiche' -f $row.Name, $row.IdHex, $res.Ranges.Count)
        $f.Size = New-Object Drawing.Size(900, 600); $f.StartPosition = 'CenterParent'
        $g = New-Object Windows.Forms.DataGridView
        $g.Dock = 'Fill'; $g.ReadOnly = $true; $g.AllowUserToAddRows = $false; $g.RowHeadersVisible = $false
        $null = $g.Columns.Add('Start','Start (hex)'); $null = $g.Columns.Add('End','Ende (hex)'); $null = $g.Columns.Add('Length','Länge')
        foreach ($r in $res.Ranges) { $null = $g.Rows.Add(('0x{0:X8}' -f $r.Start), ('0x{0:X8}' -f $r.End), $r.Length) }
        $f.Controls.Add($g)
        $lbl = New-Object Windows.Forms.Label
        $lbl.Dock = 'Bottom'; $lbl.Height = 46
        $lbl.Text = ("Abweichende Bytes: {0:N0} | Größe alt: {1:N0} | Größe neu: {2:N0} | Identisch: {3}" -f $res.DiffBytes,$res.SizeA,$res.SizeB,$res.Identical)
        $f.Controls.Add($lbl)
        $f.ShowDialog($form) | Out-Null
    } catch { Show-Error $_.Exception.Message 'Byte-Diff' }
})

$btnDiffExport.Add_Click({
    if (-not $script:CompareRows) { Write-Log 'Noch kein Vergleich durchgeführt.' 'WARN'; return }
    $d = New-Object Windows.Forms.SaveFileDialog
    $d.Filter = 'HTML (*.html)|*.html|CSV (*.csv)|*.csv'
    if ($d.ShowDialog() -ne 'OK') { return }
    try {
        if ($d.FileName -like '*.csv') {
            $script:CompareRows | Select-Object Status,IdHex,Name,SizeOld,SizeNew,Delta,ShaOld,ShaNew,Meaning |
                Export-Csv -Path $d.FileName -NoTypeInformation -Encoding UTF8 -Delimiter ';'
        } else {
            $sb = New-Object Text.StringBuilder
            $null = $sb.AppendLine('<html><head><meta charset="utf-8"><title>PUP-Vergleich</title><style>body{font-family:Segoe UI,sans-serif;font-size:12px}table{border-collapse:collapse}td,th{border:1px solid #999;padding:4px;vertical-align:top}th{background:#eee}.NEU{background:#e8ffe8}.ENTFERNT{background:#ffe8e8}.GEÄNDERT{background:#fff0d8}</style></head><body>')
            $null = $sb.AppendLine(('<h2>PUP-Vergleich</h2><p>Alt: {0}<br>Neu: {1}<br>Stand: {2}</p>' -f [Net.WebUtility]::HtmlEncode($txtOld.Text), [Net.WebUtility]::HtmlEncode($txtNew.Text), (Get-Date)))
            $null = $sb.AppendLine('<table><tr><th>Status</th><th>ID</th><th>Name</th><th>Größe alt</th><th>Größe neu</th><th>Delta</th><th>SHA alt</th><th>SHA neu</th><th>Bedeutung</th></tr>')
            foreach ($r in $script:CompareRows) {
                $null = $sb.AppendLine(('<tr class="{0}"><td>{0}</td><td>{1}</td><td>{2}</td><td>{3}</td><td>{4}</td><td>{5}</td><td>{6}</td><td>{7}</td><td>{8}</td></tr>' -f $r.Status,$r.IdHex,[Net.WebUtility]::HtmlEncode($r.Name),$r.SizeOld,$r.SizeNew,$r.Delta,$r.ShaOld,$r.ShaNew,[Net.WebUtility]::HtmlEncode($r.Meaning)))
            }
            $null = $sb.AppendLine('</table></body></html>')
            [IO.File]::WriteAllText($d.FileName, $sb.ToString(), (New-Object Text.UTF8Encoding($true)))
        }
        Set-Status ('Report geschrieben: ' + $d.FileName)
    } catch { Show-Error $_.Exception.Message 'Report' }
})

# ---- Hex-Inspektor
function Show-Hex {
    param([string]$Path,[long]$Offset,[int]$Lines = 32)
    if (-not $Path -or -not (Test-Path -LiteralPath $Path)) { return }
    $start = [long]([Math]::Floor($Offset / 16) * 16)
    $fs = [IO.File]::OpenRead($Path)
    try {
        $fs.Position = $start
        $buf = New-Object byte[] ($Lines * 16)
        $n = $fs.Read($buf, 0, $buf.Length)
        $sb = New-Object Text.StringBuilder
        $h = $null; $entries = $null
        try { $h = Read-PupHeader -Path $Path; if ($h.MagicOk) { $entries = Read-PupEntries -Path $Path } } catch { }
        for ($i = 0; $i -lt $n; $i += 16) {
            $null = $sb.Append(('{0:X8}  ' -f ($start + $i)))
            for ($j = 0; $j -lt 16; $j++) {
                if ($i + $j -lt $n) { $null = $sb.Append(('{0:X2} ' -f $buf[$i+$j])) } else { $null = $sb.Append('   ') }
                if ($j -eq 7) { $null = $sb.Append(' ') }
            }
            $null = $sb.Append(' |')
            for ($j = 0; $j -lt 16; $j++) {
                if ($i + $j -lt $n) { $c = $buf[$i+$j]; $null = $sb.Append($(if ($c -ge 32 -and $c -lt 127) { [char]$c } else { '.' })) }
            }
            $null = $sb.AppendLine('|')
        }
        $txtHex.Text = $sb.ToString()
        $txtHexOff.Text = ('0x{0:X}' -f $start)
        $gridAnn.Rows.Clear()
        if ($h -and $h.MagicOk -and $entries) {
            for ($i = 0; $i -lt $n; $i += 16) {
                $abs = $start + $i
                $null = $gridAnn.Rows.Add(('0x{0:X8}' -f $abs), (Get-OffsetMeaning -Offset $abs -Header $h -Entries $entries))
            }
        } else {
            $null = $gridAnn.Rows.Add('', 'Kein PUP-Container (nur Rohansicht)')
        }
    } finally { $fs.Dispose() }
}

$btnHexFile.Add_Click({ $d = New-Object Windows.Forms.OpenFileDialog; $d.Filter='Alle Dateien (*.*)|*.*'; if ($d.ShowDialog() -eq 'OK') { $script:HexFile = $d.FileName; $txtHexFile.Text = $d.FileName; Show-Hex $d.FileName 0 } })
$btnHexGo.Add_Click({ try { $o = [Convert]::ToInt64(($txtHexOff.Text -replace '0x',''),16); Show-Hex $script:HexFile $o } catch { Write-Log 'Ungültiger Offset.' 'WARN' } })
$btnHexNext.Add_Click({ try { $o = [Convert]::ToInt64(($txtHexOff.Text -replace '0x',''),16) + 512; Show-Hex $script:HexFile $o } catch { } })
$btnHexPrev.Add_Click({ try { $o = [Math]::Max(0, [Convert]::ToInt64(($txtHexOff.Text -replace '0x',''),16) - 512); Show-Hex $script:HexFile $o } catch { } })
$btnHexScan.Add_Click({
    if (-not $script:HexFile) { Write-Log 'Keine Datei geladen.' 'WARN'; return }
    try {
        $map = Get-StructureMap -Path $script:HexFile
        $gridAnn.Rows.Clear()
        foreach ($m in $map) { $null = $gridAnn.Rows.Add($m.Offset, $m.Meaning) }
        Set-Status ("Struktur gescannt: {0} Strukturelemente." -f $map.Count)
    } catch { Show-Error $_.Exception.Message 'Struktur-Scan' }
})

# ---- Keys
function Load-Keys {
    try {
        if (-not (Test-Path -LiteralPath $script:KeysPath)) { return }
        $gridKeys.Rows.Clear()
        $t = Get-Content -LiteralPath $script:KeysPath -Raw | ConvertFrom-Json
        foreach ($k in $t.keys) { $null = $gridKeys.Rows.Add($k.id, $k.key, $k.iv, $k.note) }
        Set-Status ('Tresor geladen: ' + $gridKeys.Rows.Count + ' Einträge.')
    } catch { Show-Error $_.Exception.Message 'Tresor laden' }
}
function Save-Keys {
    try {
        $rows = foreach ($r in $gridKeys.Rows) {
            if ($r.IsNewRow) { continue }
            [pscustomobject]@{ id = [string]$r.Cells['id'].Value; key = [string]$r.Cells['key'].Value; iv = [string]$r.Cells['iv'].Value; note = [string]$r.Cells['note'].Value }
        }
        Save-KeyTable -Path $script:KeysPath -Rows $rows
        Set-Status 'Tresor gespeichert.'
    } catch { Show-Error $_.Exception.Message 'Tresor speichern' }
}
$btnKeyLoad.Add_Click({ Load-Keys })
$btnKeySave.Add_Click({ Save-Keys })
$btnKeySeed.Add_Click({
    foreach ($kv in (Get-SegmentMap).GetEnumerator() | Sort-Object Key) {
        $id = ('0x{0:X4}' -f $kv.Key)
        $exists = $false
        foreach ($r in $gridKeys.Rows) { if (-not $r.IsNewRow -and $r.Cells['id'].Value -eq $id) { $exists = $true } }
        if (-not $exists) { $null = $gridKeys.Rows.Add($id, '', '', $kv.Value) }
    }
    Set-Status 'ID-Legende in den Tresor übernommen (Keys noch leer).'
})

$btnAesIn.Add_Click({ $d = New-Object Windows.Forms.OpenFileDialog; $d.Filter='Alle Dateien (*.*)|*.*'; if ($d.ShowDialog() -eq 'OK') { $txtAesIn.Text = $d.FileName } })
$btnAesDec.Add_Click({ Invoke-AesUi $true })
$btnAesEnc.Add_Click({ Invoke-AesUi $false })
function Invoke-AesUi {
    param([bool]$Decrypt)
    if (-not $txtAesIn.Text -or -not $txtAesKey.Text -or -not $txtAesIv.Text) { Write-Log 'Datei, Key und IV angeben.' 'WARN'; return }
    $d = New-Object Windows.Forms.SaveFileDialog
    if ($d.ShowDialog() -ne 'OK') { return }
    try {
        $pad = if ($chkAesPad.Checked) { 'PKCS7' } else { 'None' }
        Invoke-AesCbc -InPath $txtAesIn.Text -OutPath $d.FileName -KeyHex $txtAesKey.Text -IvHex $txtAesIv.Text -Encrypt:(-not $Decrypt) -Padding $pad
        Set-Status ('AES fertig: ' + $d.FileName)
    } catch { Show-Error $_.Exception.Message 'AES' }
}

# ---- Entwickler
$btnDevHash.Add_Click({
    if (-not $script:PupEntries) { Write-Log 'Keine PUP geladen.' 'WARN'; return }
    $d = New-Object Windows.Forms.SaveFileDialog; $d.Filter='CSV (*.csv)|*.csv'; $d.FileName='hashes.csv'
    if ($d.ShowDialog() -ne 'OK') { return }
    try {
        $rows = foreach ($e in $script:PupEntries) {
            [pscustomobject]@{ id=$e.IdHex; name=$e.Name; size=$e.DataSize; offset=('0x{0:X}' -f $e.DataOffset); sha256=(Get-RangeHash -Path $script:PupPath -Offset $e.DataOffset -Length $e.DataSize) }
        }
        $rows | Export-Csv -Path $d.FileName -NoTypeInformation -Encoding UTF8 -Delimiter ';'
        Set-Status ('Hash-Manifest: ' + $d.FileName)
    } catch { Show-Error $_.Exception.Message 'Hash-Manifest' }
})
$btnDevEntropy.Add_Click({
    if (-not $script:PupEntries) { Write-Log 'Keine PUP geladen.' 'WARN'; return }
    Set-Status 'Berechne Entropie...'
    foreach ($e in $script:PupEntries) {
        $v = Get-RangeEntropy -Path $script:PupPath -Offset $e.DataOffset -Length $e.DataSize
        foreach ($r in $gridPup.Rows) { if ([int]$r.Cells['Index'].Value -eq $e.Index) { $r.Cells['Entropy'].Value = $v } }
    }
    Set-Status 'Entropie-Scan fertig (hohe Werte ~7.9-8.0 deuten auf komprimierte oder verschlüsselte Daten).'
})
$btnDevStruct.Add_Click({
    if (-not $script:PupPath) { Write-Log 'Keine PUP geladen.' 'WARN'; return }
    $d = New-Object Windows.Forms.SaveFileDialog; $d.Filter='CSV (*.csv)|*.csv'; $d.FileName='struktur.csv'
    if ($d.ShowDialog() -ne 'OK') { return }
    try { Get-StructureMap -Path $script:PupPath | Export-Csv -Path $d.FileName -NoTypeInformation -Encoding UTF8 -Delimiter ';'; Set-Status 'Struktur-Map exportiert.' } catch { Show-Error $_.Exception.Message 'Struktur-Map' }
})
$btnDevVerify.Add_Click({
    if (-not $script:PupPath) { Write-Log 'Keine PUP geladen.' 'WARN'; return }
    try {
        $h = Read-PupHeader -Path $script:PupPath
        $entries = Read-PupEntries -Path $script:PupPath
        $bad = @($entries | Where-Object { -not $_.RangeValid })
        $overlap = 0
        $sorted = $entries | Sort-Object DataOffset
        for ($i = 1; $i -lt $sorted.Count; $i++) { if ($sorted[$i].DataOffset -lt ($sorted[$i-1].DataOffset + $sorted[$i-1].DataSize)) { $overlap++ } }
        Write-Log ('Magic OK: {0} | EntryCount: {1} | deklarierte Größe: {2} | echte Größe: {3} | ungültige Bereiche: {4} | Überlappungen: {5}' -f $h.MagicOk,$h.EntryCount,$h.DeclaredFileSize,$h.ActualFileSize,$bad.Count,$overlap) $(if ($h.MagicOk -and $bad.Count -eq 0 -and $overlap -eq 0) { 'INFO' } else { 'WARN' })
        Set-Status 'Integritätsprüfung abgeschlossen (Details im Log).'
    } catch { Show-Error $_.Exception.Message 'Integrität' }
})
$btnDevRun.Add_Click({
    try {
        $res = & ([scriptblock]::Create($txtDevCmd.Text)) | Out-String -Width 300
        Write-Log ('Ausdruck: ' + $txtDevCmd.Text)
        Write-Log ($res.TrimEnd())
        Set-Status 'Ausdruck ausgeführt.'
    } catch { Show-Error $_.Exception.Message 'Ausdruck' }
})

# ---- Doku
function Load-Docs {
    $sb = New-Object Text.StringBuilder
    foreach ($f in @('OFFSETS.md','SEGMENTS.md','README.md')) {
        $p = Join-Path $script:Root ('docs\' + $f)
        if (Test-Path -LiteralPath $p) { $null = $sb.AppendLine((Get-Content -LiteralPath $p -Raw)); $null = $sb.AppendLine("`r`n" + ('=' * 100) + "`r`n") }
    }
    $txtDocs.Text = $sb.ToString()
}
$miDocs.Add_Click({ $tabs.SelectedTab = $tabDocs })
$miKeys.Add_Click({ Load-Keys })
$miExit.Add_Click({ $form.Close() })

$form.Add_Shown({
    Load-Docs
    Load-Keys
    Write-Log 'PS4 PUP Studio gestartet.'
    Write-Log ('Projektwurzel: ' + $script:Root)
    if ($StartPath) { Load-Pup $StartPath }
})

[void]$form.ShowDialog()
'@

# =====================================================================================
# 3) SCHLÜSSELTRESOR
# =====================================================================================
Write-Text 'keys\keys.json' @'
{
  "version": 1,
  "note": "key/iv = Hex. AES-128 = 32 Hex-Zeichen. Platzhalter durch echte Werte der jeweiligen Firmware ersetzen.",
  "keys": [
    { "id": "0x0001", "key": "00000000000000000000000000000000", "iv": "00000000000000000000000000000000", "note": "eap_kbl - Early-Access-Partition Key Blob" },
    { "id": "0x0002", "key": "00000000000000000000000000000000", "iv": "00000000000000000000000000000000", "note": "wlan_firmware - Marvell WLAN" },
    { "id": "0x0003", "key": "00000000000000000000000000000000", "iv": "00000000000000000000000000000000", "note": "mt7697_firmware - MediaTek BT/WLAN" },
    { "id": "0x0008", "key": "00000000000000000000000000000000", "iv": "00000000000000000000000000000000", "note": "coreos" },
    { "id": "0x0009", "key": "00000000000000000000000000000000", "iv": "00000000000000000000000000000000", "note": "coreos.crypt" }
  ]
}
'@

Write-Text 'keys\idmap.json' @'
{
  "note": "Eigene Segment-IDs ergänzen: Schlüssel = Dezimal-ID, Wert = Beschreibung. Wird von der GUI als Legende genutzt, wenn die ID dort fehlt.",
  "map": {}
}
'@

# =====================================================================================
# 4) DOKU
# =====================================================================================
Write-Text 'docs\README.md' @'
# PS4 PUP Studio

Werkzeugkasten für PS4-Firmware-Container (PUP): parsen, extrahieren, entschlüsseln,
verschlüsseln, neu bauen, vergleichen, inspizieren.

## Start

    PS4-PUP-Studio.cmd

(oder `powershell -NoProfile -STA -ExecutionPolicy Bypass -File app\Main.ps1`)

## Arbeitsablauf Vergleich

1. Tab "Entschlüsseln / Extrahieren": alte und neue PUP parsen, Segmente extrahieren.
2. Tab "Firmware-Vergleich": alte Datei links, neue Datei rechts, "Vergleichen".
3. Ergebnis: NEU / ENTFERNT / GEÄNDERT / IDENTISCH je Segment, Größen-Delta, SHA-256.
4. Doppelklick auf eine GEÄNDERTE Zeile öffnet den Byte-Diff mit exakten Offset-Bereichen.
5. "Report exportieren" schreibt HTML oder CSV.

## Krypto

- Segment entschlüsseln: Tresor-Eintrag für die Entry-ID anlegen (Key + IV), dann
  "Auswahl entschlüsseln". AES-128-CBC, Padding None.
- Packen mit Verschlüsselung: Häkchen "Segmente mit Tresor-Keys verschlüsseln".
- AES-Rohwerkzeug: freie Datei, Key/IV manuell, optional PKCS7.

## Round-Trip

Extraktion schreibt `manifest.json` mit ID, Name, Offset und Größe je Segment.
Der Packer liest diese Datei und stellt ID, Name und Reihenfolge exakt wieder her.

## Grenzen

- PUP-Segmente sind AES-verschlüsselt; ohne passenden Key bleibt die Nutzlast opak.
  Der Container selbst (Header, Tabelle, Namen, Offsets) ist immer lesbar.
- Signaturen werden beim Neubau nicht erzeugt. Ein selbstgebauter Container ist ein
  Analyse-/Recherche-Container, kein von der Konsole akzeptiertes Update.
- Dateien werden nur gelesen, Originale bleiben unverändert.
'@

Write-Text 'docs\OFFSETS.md' @'
# Offset- und Feld-Legende

## Header (0x00 - 0x1F)

| Offset | Größe | Feld | Bedeutung |
|--------|-------|------|-----------|
| 0x00 | 8 | Magic | `53 43 45 55 46 00 00 00` = "SCEUF" + 3 Nullbytes. Container-Signatur. Fehlt sie, ist es kein PUP. |
| 0x08 | 4 | Version | uint32, Typ/Format-Version des Containers |
| 0x0C | 4 | DeclaredFileSize | uint32, vom Ersteller deklarierte Gesamtgröße |
| 0x10 | 4 | EntryCount | uint32, Anzahl der Einträge in der Tabelle |
| 0x14 | 4 | Flags | uint32, Attribut-Bits |
| 0x18 | 8 | Reserved | unbekannt/reserviert |

## Eintragstabelle (ab 0x20, je Eintrag 0x20 Bytes)

| Rel. Offset | Größe | Feld | Bedeutung |
|-------------|-------|------|-----------|
| +0x00 | 4 | Entry-ID | uint32, Segmenttyp; bestimmt Bedeutung und Krypto-Key |
| +0x04 | 4 | NameOffset | uint32, relativ zur Namensbasis |
| +0x08 | 4 | NameSize | uint32, Länge des Dateinamens |
| +0x0C | 8 | DataOffset | uint64, absoluter Datei-Offset der Nutzlast |
| +0x14 | 8 | DataSize | uint64, Länge der Nutzlast |
| +0x1C | 4 | Reserved | uint32, reserviert |

Namensbasis = 0x20 + (EntryCount * 0x20). Die Namen sind ASCII und liegen direkt hinter
der Tabelle, danach folgen die Nutzdaten, üblicherweise 16-Byte-ausgerichtet.

## Ableitung

- Tabellenende: `0x20 + EntryCount * 0x20`
- Namensbasis: identisch mit dem Tabellenende
- Nutzlast eines Eintrags: `DataOffset` bis `DataOffset + DataSize - 1`
- Ungültig, wenn `DataOffset + DataSize` die echte Dateigröße überschreitet

## Plausibilitätsprüfungen im Tool

- Magic-Prüfung beim Öffnen
- Bereichsprüfung je Eintrag (rote Markierung bei Überlauf)
- Überlappungs- und Größenprüfung über "Container-Integrität prüfen"
- Entropie-Scan: ~7.9-8.0 bit/Byte deutet auf verschlüsselte oder komprimierte Nutzlast
'@

Write-Text 'docs\SEGMENTS.md' @'
# Segment-IDs

Die Bedeutung einer ID ergibt sich aus der Entry-Tabelle. Der Dateiname im Container
hat Vorrang; die Tabelle hier dient der Einordnung, wenn kein Name vorhanden ist.

| ID | Bezeichnung | Bedeutung |
|----|-------------|-----------|
| 0x0001 | eap_kbl | Early-Access-Partition Key Blob, Schlüsselbund für den Bootloader |
| 0x0002 | wlan_firmware | WLAN-Firmware (Marvell-WLAN-Modul) |
| 0x0003 | mt7697_firmware | MediaTek MT7697, Bluetooth/WLAN-Koprozessor |
| 0x0004 | usb_stor | USB-Massenspeicher / Speicher-Stack |
| 0x0005 | sflash0 | Serial-Flash 0, Secure-Boot-/Bootloader-Bereich |
| 0x0006 | sflash0s1 | Serial-Flash Sub-Partition 0/1 |
| 0x0007 | sflash0s1.crypt | verschlüsselte Variante von sflash0s1 |
| 0x0008 | coreos | CoreOS-Image (Kernel + Basissystem) |
| 0x0009 | coreos.crypt | verschlüsselte Variante von coreos |
| 0x000A | emmc | eMMC-Image, System-/Daten-Partitionen |
| 0x000B | bd_firmware | Blu-ray-Laufwerk-Firmware |
| 0x000C | southbridge | Southbridge-Firmware |
| 0x000D | syscon | Systemcontroller-Firmware |
| 0x000E | icc | Integrated Circuit Controller / Sensorik |
| 0x000F | av_control | Audio/Video-Control-Block |
| 0x0010 | kernel | Kernel-Image |
| 0x0011 | kernel_modules | Kernelmodule |
| 0x0012 | secure_modules | signierte Systemmodule |
| 0x0013 | fs_image | Dateisystem-Image |
| 0x0014 | vsh | Visual Shell, System-Oberfläche |
| 0x0015 | vsh_data | UI-Ressourcen |
| 0x0016 | app_data | Anwendungsdaten |
| 0x0017 | drivers | Treiber |
| 0x0018 | firmware_extra | zusätzliche Firmware-Blobs |
| 0x0019 | license | Lizenz-/Rechte-Daten |
| 0x001A | toc | Inhaltsverzeichnis / Manifest |
| 0x001B | keys | Schlüsselmaterial |
| 0x001C | boot | Boot-Konfiguration |
| 0x001D | recovery | Recovery-Image |
| 0x001E | debug | Debug-/Entwickler-Build |
| 0x001F | meta | Metadaten |

## Bereiche ohne Einzeldokumentation

- 0x0004 - 0x000F: System-/Boot-Segmente
- 0x0010 - 0x001F: Kernel-/Modul-Segmente
- 0x0020 - 0x00FF: Userspace-/System-Segmente
- ab 0x0100: erweiterte Segmente

Eigene Ergänzungen in `keys\idmap.json` eintragen. Die GUI färbt unbekannte IDs nicht
gesondert, zeigt aber den Dateinamen aus dem Container.
'@

Write-Text 'docs\CHANGELOG.md' @'
# Changelog

## 1.0
- Erstaufbau: Parser, Extraktor, Vergleich, Krypto, Packer, Hex-Inspektor, Tresor, Doku
'@

# =====================================================================================
# 5) LAUNCHER
# =====================================================================================
Write-Text 'PS4-PUP-Studio.cmd' @'
@echo off
setlocal
cd /d "%~dp0"
title PS4 PUP Studio
powershell.exe -NoProfile -STA -ExecutionPolicy Bypass -File "%~dp0app\Main.ps1"
if errorlevel 1 pause
'@

Write-Text 'build\Launcher.cs' @'
using System;
using System.Diagnostics;
using System.IO;

class Launcher
{
    static int Main(string[] args)
    {
        string dir = AppDomain.CurrentDomain.BaseDirectory;
        string script = Path.Combine(dir, @"app\Main.ps1");
        if (!File.Exists(script))
        {
            Console.WriteLine("app\\Main.ps1 fehlt.");
            return 1;
        }
        ProcessStartInfo psi = new ProcessStartInfo("powershell.exe");
        psi.Arguments = "-NoProfile -STA -ExecutionPolicy Bypass -File \"" + script + "\"";
        psi.UseShellExecute = false;
        psi.WorkingDirectory = dir;
        try
        {
            Process p = Process.Start(psi);
            p.WaitForExit();
            return p.ExitCode;
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return 1;
        }
    }
}
'@

# =====================================================================================
# 6) BAUEN
# =====================================================================================
Write-Host ''
Write-Host '  Syntaxprüfung...' -ForegroundColor Cyan
$parseErrors = 0
foreach ($f in @('lib\PS4Pup.psm1','app\Main.ps1')) {
    $full = Join-Path $Root $f
    $errs = $null
    $null = [System.Management.Automation.Language.Parser]::ParseFile($full, [ref]$null, [ref]$errs)
    if ($errs -and $errs.Count -gt 0) {
        $parseErrors += $errs.Count
        Write-Host ('  ! ' + $f) -ForegroundColor Yellow
        foreach ($e in $errs) { Write-Host ('    Zeile ' + $e.Extent.StartLineNumber + ': ' + $e.Message) -ForegroundColor Yellow }
    } else {
        Write-Host ('  ok ' + $f) -ForegroundColor DarkGreen
    }
}

Write-Host '  Modul-Import-Test...' -ForegroundColor Cyan
try {
    Import-Module (Join-Path $Root 'lib\PS4Pup.psm1') -Force -ErrorAction Stop
    $fnCount = (Get-Command -Module PS4Pup).Count
    Write-Host ('  ok, {0} Funktionen exportiert' -f $fnCount) -ForegroundColor DarkGreen
} catch {
    Write-Host ('  ! Import fehlgeschlagen: ' + $_.Exception.Message) -ForegroundColor Yellow
}

Write-Host '  Launcher-EXE...' -ForegroundColor Cyan
$exe = Join-Path $Root 'PS4-PUP-Studio.exe'
$csc = Join-Path $env:WINDIR 'Microsoft.NET\Framework64\v4.0.30319\csc.exe'
if (-not (Test-Path -LiteralPath $csc)) { $csc = Join-Path $env:WINDIR 'Microsoft.NET\Framework\v4.0.30319\csc.exe' }
if (Test-Path -LiteralPath $csc) {
    & $csc /nologo /target:winexe /out:$exe (Join-Path $Root 'build\Launcher.cs') 2>&1 | Out-Null
    if (Test-Path -LiteralPath $exe) { Write-Host '  ok, EXE erstellt' -ForegroundColor DarkGreen }
    else { Write-Host '  ! csc fehlgeschlagen, .cmd-Launcher wird genutzt' -ForegroundColor Yellow }
} else {
    Write-Host '  - csc nicht gefunden, .cmd-Launcher wird genutzt' -ForegroundColor DarkGray
}

Write-Host ''
Write-Host '  Fertig.' -ForegroundColor Green
Write-Host ('  Struktur: ' + $Root) -ForegroundColor DarkGray
Get-ChildItem -LiteralPath $Root -Recurse -File | ForEach-Object {
    Write-Host ('    ' + $_.FullName.Substring($Root.Length + 1) + '  (' + $_.Length + ' B)') -ForegroundColor DarkGray
}
Write-Host ''

if (-not $NoLaunch) {
    Write-Host '  Starte Tool...' -ForegroundColor Cyan
    if (Test-Path -LiteralPath $exe) { Start-Process -FilePath $exe -WorkingDirectory $Root }
    else { Start-Process -FilePath (Join-Path $Root 'PS4-PUP-Studio.cmd') -WorkingDirectory $Root }
    Write-Host '  Gestartet.' -ForegroundColor Green
} else {
    Write-Host '  Start übersprungen (-NoLaunch).' -ForegroundColor DarkGray
}
```

**Was du bekommst**

- `lib/PS4Pup.psm1` — Parser für Header und Eintragstabelle, Extraktor mit Manifest, Vergleichs-Engine mit SHA-256 je Segment, Byte-Diff in Offset-Bereichen, AES-128/192/256-CBC in beide Richtungen, PUP-Packer mit Offset-Neuberechnung und optionaler Verschlüsselung, Entropie-Scan, Integritätsprüfung (Bereichsüberlauf, Überlappung, Magic), Offset-Annotation.
- GUI mit sieben Tabs: Entschlüsseln/Extrahieren, Verschlüsseln/Packen, Firmware-Vergleich (farbcodiert, Doppelklick auf geänderte Segmente öffnet den Byte-Diff, HTML/CSV-Report), Hex-Inspektor mit Feld-Kommentar je Offset, Schlüsseltresor plus AES-Rohwerkzeug, Entwickler-Tab mit freiem Ausdrucksfeld und Log, Doku-Tab.
- `docs/OFFSETS.md` und `docs/SEGMENTS.md` erklären Header-Felder, Tabellenlayout, Offset-Ableitung und Segment-IDs — direkt im Tool unter „Doku“ lesbar.
- Round-Trip über `manifest.json`: extrahierte Segmente lassen sich patchen und mit identischen IDs, Namen und Reihenfolge wieder einpacken.

**Zwei Dinge zur Ehrlichkeit:** Die AES-Keys der Segmente sind pro Firmware unterschiedlich und in `keys/keys.json` als Platzhalter hinterlegt — ohne echte Werte bleibt die Nutzlast opak, der Container selbst ist immer lesbar. Und selbstgebaute PUP-Container tragen keine gültige Sony-Signatur, taugen also für Analyse und Vergleich, nicht als konsolenakzeptiertes Update.