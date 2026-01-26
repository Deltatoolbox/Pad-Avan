## 2024-05-23 - Insecure Zip Extraction (Zip Slip/Bomb)
**Vulnerability:** Found use of 'ZipFile.ExtractToDirectory' without size limits or path validation in file upload handler, allowing potential arbitrary file overwrite (Zip Slip) and DoS (Zip Bomb).
**Learning:** Even modern frameworks like .NET 8 protect against Zip Slip in built-in methods, but do not prevent resource exhaustion (Zip Bombs). Explicit manual extraction is safer.
**Prevention:** Always use manual ZipArchive iteration with checks for: 1) Path traversal (StartsWith), 2) Extension allowlisting, 3) Total uncompressed size limit.
