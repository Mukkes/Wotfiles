Use scoop for neovim:

Install scoop with powershell(https://scoop.sh/):
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

Install mingw with scoop:
```
scoop install mingw
```

If it doesn't work because failed installation of 7zip. Install 7zip manual and make sure its inside PATH.
```
scoop config 7ZIPEXTRACT_USE_EXTERNAL true
```
