# desktop465 Session History Archive

- **Archive**: `desktop465.tar.gz` (`693,422,874` bytes / `661.30` MB)
- **SHA-256**: `e0528d9aaf5cbacd237d6a8642cf021a5dba259aa005891f91cbc8af7cd9cc6e`
- **Split**: `14` parts (`desktop465.tar.gz.part00` .. `desktop465.tar.gz.part13`, 48 MiB each, to satisfy GitHub's 100 MB per-file limit)

## Reassemble & Verify

### Linux / macOS
```bash
cat desktop465.tar.gz.part* > desktop465.tar.gz
sha256sum -c desktop465.tar.gz.sha256
tar -xzf desktop465.tar.gz
```

### Windows PowerShell
```powershell
cmd /c copy /b desktop465.tar.gz.part* desktop465.tar.gz
(Get-FileHash desktop465.tar.gz -Algorithm SHA256).Hash.ToLower()
```

---

# sxlab Session History Archive

- **Archive**: `sxlab.tar.gz` (`1,021,437,742` bytes / `974.12` MB)
- **SHA-256**: `2877f9d6fb61beb71735ba96dcb1f67dd0d40ff5c7df34f36028e722f48096f7`
- **Split**: `21` parts (`sxlab.tar.gz.part00` .. `sxlab.tar.gz.part20`, 48 MiB each, to satisfy GitHub's 100 MB per-file limit)

## Reassemble & Verify

### Linux / macOS
```bash
cat sxlab.tar.gz.part* > sxlab.tar.gz
sha256sum -c sxlab.tar.gz.sha256
tar -xzf sxlab.tar.gz
```

### Windows PowerShell
```powershell
cmd /c copy /b sxlab.tar.gz.part* sxlab.tar.gz
(Get-FileHash sxlab.tar.gz -Algorithm SHA256).Hash.ToLower()
```
