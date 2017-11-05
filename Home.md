# Purpose
NumberDisplayer just displays a number in the system tray.

It was built to show a full-screen remote desktop client's battery percentage on the remote host's display, but it could be modified to suit more scenarios.

# Usage

1) Execute [NumberDisplayer.exe](https://github.com/lancehilliard/NumberDisplayer/releases)
2) Browse to **http://<span></span>localhost:8468/NumberDisplayer/37** (for example)
3) Observe the number 37 shown in the system tray.

# Example

Use the following Powershell script to regularly send battery percentage to NumberDisplayer.

    $serviceBaseUri = "http://remotehost:8468/NumberDisplayer/"
    $webClient = New-Object System.Net.WebClient
    while ($true) {
    	$ipAddress = (Test-Connection -ComputerName $env:computername -count 1 | Select-Object IPV4Address).IPV4Address
    	$perc = (Get-WmiObject -Class Win32_Battery -ea 0).EstimatedChargeRemaining
    	Write-Host "$ipAddress @ $($(get-date).ToString("hh:mm:ss")) : $perc%"
    	$tempFile = [System.IO.Path]::GetTempFileName()
    	$webClient.DownloadFile($serviceBaseUri + $perc, $tempFile)
    	Remove-Item $tempFile
    	start-sleep -seconds 20
    }