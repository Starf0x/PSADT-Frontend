# What's new

Plain-language notes for each version, newest first. The app shows these on the System page.
Every version gets a "## x.y.z" heading; keep the lines short and write for people, not programmers.

## 0.4.33
- Security: a line break in an application name could end up as a line of code in the Intune detection script. The name is now always kept on one line.
- The log folder no longer accepts curly quotes (‘ ’), which PowerShell reads as a normal quote and which broke the package's config file.
- Unfinished uploads and export files left behind by a failed download are now cleaned up automatically after a day, so they no longer fill the disk.

## 0.4.22
- Behind the scenes: the build tools were updated (Vite 8). Nothing changes in how the app works.

## 0.4.11
- When a Run EXE step gets a setup .exe and its arguments are still empty, they are filled in for you. If that file name was used before in another package or template, its arguments are taken over. Otherwise the app looks inside the .exe and recognises Inno Setup, NSIS, InstallShield, WiX Burn, Advanced Installer and Squirrel installers, and fills in their silent install switches. This also works when you upload the file later in a package made from a template. A note at the top of the editor says what was filled in; you can always change it.

## 0.4.0
- Starting from a template now asks for a new version. The same application can't get the same version twice: if the version is the template's own or already exists as a package, the app says so and doesn't create the package. **Use** in the template list picks the template and puts the cursor in the version field.

## 0.3.99
- Uploads no longer ask whether to replace a file. On the server every uploaded file is stored under a random name, and the app links it to the real name; you only ever see the real name, and the download (ZIP or .intunewin) puts every file in Files with its real name again. So no upload can overwrite another file. Uploading a file with a name that is already in the package makes that name use the new file.
- Files you uploaded earlier are moved over automatically the first time the package is opened.

## 0.3.88
- Templates: click a template's name in the list to see what it does: per Install, Uninstall and Repair the steps with their file and full command line (the install and uninstall strings), and the detection rules.
- Choosing another MSI in a Run MSI step reads its ProductCode straight away. The new GUID replaces the old one in uninstall steps that use a ProductCode and in the MSI detection rules, and the app version is taken from the MSI. Handy when you start from a template with a newer MSI.
- Every package keeps its own files. Uploading a file whose name is already in the package now asks first: replace it, or keep both (the new file is saved as for example "setup (2).exe"). Before, it was replaced without asking.
- A new package never sees files that were left behind by a deleted package.

## 0.3.77
- **Check now** on the System page now shows straight away what the newest version brings. Before, it kept showing the notes of the installed version for up to an hour.

## 0.3.66
- Starting from a template no longer asks for a name. Leave the name empty and the package gets the template's application name. **Use** in the template list makes the new package and opens it straight away.

## 0.3.55
- Templates: in a package, click **Save as template** to keep its app info, steps and detection rules. Under *New package*, pick the template to start a new package from it. Files are not part of a template, so upload them in the new package.
- The Packages page lists your templates. You can rename or delete them there; packages made from a template stay.

## 0.3.44
- ↑ on the first step of a phase moves it to the end of the phase above (for example from Main to Pre), and ↓ on the last step moves it to the start of the phase below. The arrows are only grey at the very top of Pre and the very bottom of Post.
- The ☆ ↑ ↓ ✕ buttons on each step are bigger and bolder.

## 0.3.33
- Pre, Main and Post are now each a block of their own, with the "Add step" button inside the block it adds to ("Add step to Main").
- When you move a step with ↑ or ↓, the page scrolls along, so the step stays under your mouse and lights up briefly. You can keep clicking without searching for it.
- Removed a step with ✕ by accident? For 10 seconds an "Undo" button puts it back in the same place.

## 0.3.22
- Large files now upload in 5 MB pieces. Uploads through a reverse proxy or tunnel with a size limit (such as Zoraxy or Cloudflare) no longer get stuck. A piece that fails is retried automatically.

## 0.3.11
- An upload that gets stuck now stops after a minute without progress and says why (often a reverse proxy or tunnel with a size limit, or a full disk), instead of waiting forever.

## 0.3.0
- Only administrators can delete packages now. Editors can still create and change them.

## 0.2.99
- Fixed: the daily usage check-in could be refused by the collector's firewall because it identified itself as a Python script. It now identifies itself as PSADT Frontend.
- The GitHub page has a new README with screenshots, and the wiki now has a full user guide with a page for every screen.

## 0.2.88
- The export counter counts each package once per version. Downloading it again, or as both ZIP and .intunewin, no longer adds to the count. A new version does count. The package goes to whoever downloaded it first.

## 0.2.77
- Buttons and highlighted tabs have softer colours and dark text, so they stay easy to read whatever the colour of the day.

## 0.2.66
- The background now has the same soft glow as My Audiobook Collection, and the colours of the whole app change a little every night.
- Anonymous daily check-in, as in My Audiobook Collection: once a day the app tells its author it is running (version, Docker/LXC, days running, a random id). Nothing about your packages, files or users is sent. It can be turned off with PSADT_USAGE_OPTOUT=1 on the server.

## 0.2.55
- Downloading a package now shows what is happening: first "Building the package…", then a progress bar, and finally the file name when it is done.
- When the download buttons are locked, a line below them tells you to fix the problems in the check first.

## 0.2.44
- The download buttons check the package once more just before downloading. If something is wrong, you stay on the page and see what to fix, instead of a page with a technical error.

## 0.2.33
- The Packages page counts every successful download: in total, by you, and per user.
- New detection rule "MSIX package": finds an app installed for all users, with Get-AppxProvisionedPackage or with DISM. Part of the name is enough.
- Registry keys get one-click buttons for HKLM, HKCU, HKEY_CLASSES_ROOT and HKU.
- Updating from the System page now shows a moving progress bar with a percentage, and the page reloads by itself when it is done.
- Fixed: after an update the old version kept running in the background, so some pages stayed empty and new options (such as winget) were refused. The app is now always restarted.

## 0.2.22
- Detection rule "MSI ProductCode": choose an MSI (already uploaded, or browse your PC) and its ProductCode is filled in for you. The product name and version are shown as a check.
- After an update the browser now always loads the new version straight away, instead of showing the old page from its cache.

## 0.2.11
- Every file field in a step now has a Browse button: pick a file on your PC and it is uploaded and selected in one go.
- Run EXE can now also start programs that are already on every Windows PC, such as winget, msiexec, PowerShell and cmd. No upload needed. winget is found automatically, also when Intune installs as SYSTEM.
- The app now always uses a dark design, with more colour and depth.

## 0.2.0
- Changes to a package are now saved automatically a moment after you make them. Nothing is lost anymore when the page reloads or the app restarts for an update.
- If you try to leave the page while something is still being saved, your browser warns you first.

## 0.1.99
- When a newer version is out, administrators see an orange dot next to System and a message at the top of every page.
- The System page has a "Check now" button, and the app looks for new versions every 15 minutes instead of every hour.

## 0.1.88
- Arguments, paths and code in a step now use the full width, so long commands are easy to read.
- Under the arguments you can click {Files} or one of your uploaded files to insert its full path, so you do not have to type it.

## 0.1.77
- In the arguments of a step you can write {Files} for the package's Files folder on the PC. For example: --msix-path "{Files}\app.msix".

## 0.1.66
- Users now have a full name next to their login name. Add it when you create a user; everyone can change their own name under their account.
- New packages fill in your full name as script author.
- While files upload you see a progress bar for each file.
- The "Check syntax" button works again on Proxmox containers. If the check cannot run, the message now explains that it is a server problem and not a mistake in your package.

## 0.1.55
- When an update is available, the System page now shows what is new before you install it.
- These notes are written in plain language, in English, Dutch and German.

## 0.1.44
- Everyone picks their own language. Your choice is saved with your account, so it follows you to any computer.

## 0.1.33
- The Export tab checks your package before you download it. Red problems must be fixed first; orange ones are tips.
- You can choose how long uploaded installers stay on the server: forever, right after a download, or a number of days.
- You can choose the default folder where the installation log is written on the PC. Each package can use its own folder.
- New icon and a fresh, cleaner look.
- MSIX and APPX files can now be uploaded.

## 0.1.22
- The app speaks English, Dutch and German. Pick your language at the bottom of the menu.
- Containers on Proxmox can update themselves: go to System and click "Install it".

## 0.1.11
- Fixed the Proxmox installation, which could stop before it was finished.

## 0.1.0
- Install on Proxmox with one command, the same way as the community helper scripts.
