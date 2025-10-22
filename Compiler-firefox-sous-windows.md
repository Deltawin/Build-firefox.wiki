Build Instructions [windows](https://firefox-source-docs.mozilla.org/setup/windows_build.html)

pour mettre a jour le code `git pull origin main`

Récupére les source en français `hg clone https://hg.mozilla.org/l10n-central/fr ../l10n-central/fr`

Compiler un language pack `./mach build langpack-fr`

Créer un programme d'installation classique en en-US `./mach package`

Créer un programme d'installation dans un language spécifique `./mach build installers-fr`