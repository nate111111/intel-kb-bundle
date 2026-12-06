# intel-kb offline bundle

Code commit 628f05ebccce5e195b4e7b71ad857a609cfb5546, bundle built 2026-12-06T15:28:32. 2935 files, 3.63 GB.
Written by scripts/bundle_to_git.ps1. Do not edit or re-save files here: every file is checked by SHA-256.

## On the KB PC inside (Windows PowerShell)

1. Clone this repo from the inside Git server into a short path (or `git pull` an existing clone):

       git clone -b main -c core.longpaths=true -c core.autocrlf=false <inside URL of this repo> C:\kb-bundle

   No Git on the KB PC yet? Clone on any inside PC with Git and copy the C:\kb-bundle folder over.

2. Check and unpack (needs about 9 GB free; only built-in Windows tools):

       powershell -ExecutionPolicy Bypass -File C:\kb-bundle\bundle_from_git.ps1 -Target C:\intel-kb-offline

   It verifies every part and every rejoined file against bundle-manifest.json and stops on any mismatch.

3. Install:

       cd C:\intel-kb-offline
       powershell -ExecutionPolicy Bypass -File scripts\install.ps1

Then follow docs\INSIDE_CHECKLIST.md (part B). Self-test result from the build PC: (not given).
