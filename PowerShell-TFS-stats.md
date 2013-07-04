````
# Inspired by http://www.codeproject.com/Articles/438652/Using-PowerShell-to-Generate-TFS-Change-Manifest-f

Function Main ($TfsServerName, $TfsRoot, $Version, $OutFile) {
    Add-PSSnapin Microsoft.TeamFoundation.PowerShell

    $Server = Get-TfsServer $TfsServerName

    $Rows = New-Object System.Collections.ArrayList

    AddRows $Rows @($TfsRoot) $Server $Version

    # $Rows | Out-GridView
    $Rows | Export-Csv $OutFile
}

Function AddRows($Rows, $ParentItems, $Server, $Version) {
    $ParentItem = $ParentItems[-1]
    Get-TfsChildItem $ParentItem -Server $Server | ForEach-Object {
        $Item = $_.ServerItem

        if ($ParentItem -eq $Item) {
            # skip
        } elseif ($_.ItemType -eq "Folder") {
            AddRows $Rows ($ParentItems + $Item) $Server $Version
        } else {
            Write-Host $Item

            Get-TfsItemHistory $Item -Server $Server -Version $Version | ForEach-Object {
                $User = $_.Owner
                AddRow $Rows $Item $User
                $ParentItems | ForEach-Object {
                    AddRow $Rows $_ $User
                }
            }
        }
    }
}

Function AddRow($Rows, $File, $User) {
    $Row = New-Object PSObject -Property @{ File = $File; User = $User }
    $Rows.Add($Row) | Out-Null
}

Main "http://tfs.server.it:8080/tfs" "$/Root" "D2012-01-01 00:00:00Z~" "c:\temp\out.csv"
````