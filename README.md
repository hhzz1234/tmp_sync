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
