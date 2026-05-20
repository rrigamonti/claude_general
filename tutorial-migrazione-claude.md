# Tutorial: migrare progetti e chat di Claude Code da `info` a `riccardo` (Windows 11)

> Prerequisito: chiudi Claude Code su entrambi i PC prima di iniziare.

---

## PARTE 1 — Sul vecchio PC (utente `info`)

Apri **PowerShell** (tasto Win, scrivi `powershell`, invio) e incolla:

```powershell
cd $env:USERPROFILE
Compress-Archive -Path .claude, .claude.json -DestinationPath "$env:USERPROFILE\Desktop\claude-backup.zip" -Force
Write-Host "`nBackup creato sul Desktop: claude-backup.zip" -ForegroundColor Green
```

Trovi `claude-backup.zip` sul Desktop. Copialo sul nuovo PC (chiavetta USB, OneDrive, email a te stesso, quello che preferisci). Mettilo sul **Desktop** del nuovo PC.

---

## PARTE 2 — Sul nuovo PC (utente `riccardo`)

Apri **PowerShell** e incolla **uno script alla volta**, aspettando che ciascuno finisca.

### Step 1 — Estrai il backup

```powershell
cd $env:USERPROFILE
if (Test-Path .\claude-migrazione) { Remove-Item .\claude-migrazione -Recurse -Force }
Expand-Archive -Path "$env:USERPROFILE\Desktop\claude-backup.zip" -DestinationPath "$env:USERPROFILE\claude-migrazione" -Force
Write-Host "`nEstratto in: $env:USERPROFILE\claude-migrazione" -ForegroundColor Green
```

### Step 2 — Rinomina le cartelle progetto (da `info` a `riccardo`)

```powershell
$projDir = "$env:USERPROFILE\claude-migrazione\.claude\projects"
if (Test-Path $projDir) {
    Get-ChildItem $projDir -Directory -Filter "*info*" | ForEach-Object {
        $newName = $_.Name -replace 'info','riccardo'
        Rename-Item $_.FullName $newName
        Write-Host "  $($_.Name)  ->  $newName"
    }
    Write-Host "`nCartelle progetto rinominate" -ForegroundColor Green
} else {
    Write-Host "Nessuna cartella projects trovata" -ForegroundColor Yellow
}
```

### Step 3 — Aggiorna i percorsi dentro i file di configurazione e cronologia

```powershell
$root = "$env:USERPROFILE\claude-migrazione"
$files = Get-ChildItem $root -Recurse -File -Include *.json,*.jsonl
$count = 0
foreach ($f in $files) {
    $txt = Get-Content $f.FullName -Raw -Encoding UTF8
    if ($null -eq $txt) { continue }
    $new = $txt `
        -replace 'C:\\\\Users\\\\info\\\\','C:\\Users\\riccardo\\' `
        -replace 'C:/Users/info/','C:/Users/riccardo/' `
        -replace 'C:\\Users\\info\\','C:\Users\riccardo\'
    if ($new -ne $txt) {
        Set-Content -Path $f.FullName -Value $new -NoNewline -Encoding UTF8
        $count++
    }
}
Write-Host "`nAggiornati $count file" -ForegroundColor Green
```

### Step 4 — Backup di sicurezza dell'eventuale Claude Code già installato

```powershell
cd $env:USERPROFILE
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
if (Test-Path .claude)      { Rename-Item .claude      ".claude.bak-$stamp" }
if (Test-Path .claude.json) { Rename-Item .claude.json ".claude.json.bak-$stamp" }
Write-Host "`nEventuali file esistenti rinominati con suffisso .bak-$stamp" -ForegroundColor Green
```

### Step 5 — Sposta la migrazione in posizione definitiva

```powershell
cd $env:USERPROFILE
Move-Item .\claude-migrazione\.claude       .\.claude
Move-Item .\claude-migrazione\.claude.json  .\.claude.json
Remove-Item .\claude-migrazione -Recurse -Force
Write-Host "`nMigrazione completata!" -ForegroundColor Green
```

### Step 6 — Verifica

```powershell
Write-Host "`nProgetti importati:" -ForegroundColor Cyan
Get-ChildItem "$env:USERPROFILE\.claude\projects" -Directory | Select-Object -ExpandProperty Name
```

Dovresti vedere la lista dei tuoi progetti con il nuovo path (`riccardo`).

---

## PARTE 3 — Test finale

1. Apri **Esplora File** e vai in `C:\Users\riccardo\Documents\` — assicurati che le **cartelle dei tuoi progetti** siano lì, con gli **stessi nomi** che avevano sul vecchio PC.
2. Apri il terminale dentro una di quelle cartelle e lancia:
   ```powershell
   claude
   ```
3. Probabilmente ti chiederà di rifare il login — fallo.
4. Dentro Claude Code premi `/resume` (o usa la cronologia) e dovresti rivedere le chat di quel progetto.

---

## Se qualcosa va storto

I backup `.claude.bak-*` e `.claude.json.bak-*` nella tua home permettono di tornare indietro:

```powershell
cd $env:USERPROFILE
Remove-Item .claude -Recurse -Force
Remove-Item .claude.json -Force
# Sostituisci il timestamp con quello del tuo backup:
Rename-Item ".claude.bak-20260520-143000"      .claude
Rename-Item ".claude.json.bak-20260520-143000" .claude.json
```

---

## Note importanti

- **Stesso path dei progetti**: una chat e' legata al path della cartella. Se sul vecchio PC un progetto era in `C:\Users\info\Documents\MioProgetto`, sul nuovo PC deve essere in `C:\Users\riccardo\Documents\MioProgetto` (stesso nome di cartella). Lo step 3 sistema i path da `info` a `riccardo`, ma il **nome della cartella progetto** deve combaciare.
- **OneDrive**: se i tuoi documenti sono dentro OneDrive (path tipo `C:\Users\info\OneDrive\Documenti\...`), lo script funziona comunque — basta che anche sul nuovo PC OneDrive sia sincronizzato nella stessa posizione relativa.
- **Cartella "Documenti" vs "Documents"**: in Windows il path reale e' sempre `Documents`, "Documenti" e' solo l'etichetta italiana mostrata da Esplora File. Non serve fare nulla.

Buona migrazione!
