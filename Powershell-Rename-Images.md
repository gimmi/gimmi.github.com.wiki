````
function Main([System.IO.FileInfo[]]$Files, $Prefix) {
    foreach($File in $Files) {
        $Year, $Month, $Day, $Hour, $Minute, $Second = GetExifDateTimeTaken $File
    
        $NewFileName = "$Prefix $Year-$Month-$Day $Hour-$Minute-$Second$($File.Extension)"
        Write-Host "$($File.FullName) => $NewFileName"
        Rename-Item $File $NewFileName
    }
}

function GetExifDateTimeTaken([System.IO.FileInfo]$File) {
    $Bitmap = New-Object -TypeName System.Drawing.Bitmap -ArgumentList $File.FullName
    $Parts = (MakeExifString $Bitmap.GetPropertyItem(36867)) -split '[^\d]'
    $Bitmap.Dispose()
    return $Parts[0..5]
}

function MakeExifString {
    $Value = $args[0].value
    $s = ""
    for ($i=0 ; $i -le $Value.length; $i ++) {
        $s += [char]$Value[$i]
    }
    Write-Output $s
}

$Files = Get-ChildItem *.jpg
Main $Files "Dubai"
````