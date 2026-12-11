# AAE

* Automated print- `Get-ChildItem "C:\Users\cpatil\Downloads\k" -Filter *.pdf | ForEach-Object {
    Start-Process -FilePath $_.FullName -Verb Print`
}
