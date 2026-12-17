# safe-vibe

A [Claude Code](https://claude.com/claude-code) plugin for people who build real projects without being software developers. Three commands put your project on GitHub the safe way: after the first upload every change goes through a pull request, `/safe-vibe:upload` installs a [gitleaks](https://github.com/gitleaks/gitleaks) secret scan as a git pre-commit hook so git scans every commit in that project, and Claude asks before it merges anything.

**For Claude Code only.** safe-vibe runs git, the GitHub CLI and Python on your own computer, so it does not work in claude.ai on the web, in the mobile apps or in Cowork.

**Türkçe açıklama aşağıda.** Made By FALCREB.

## Install

In Claude Code:

```text
/plugin marketplace add berkantshn/safe-vibe
/plugin install safe-vibe@falcreb
```

Then run `/safe-vibe:check` once to see whether your computer is ready.

## Commands

All three run only when you type them; Claude never starts them on its own.

| Command | What it does |
|---|---|
| `/safe-vibe:upload <repo-name>` | First upload or update of the project in the current folder. Creates a private GitHub repository on the first run, then puts every later change on a branch and opens a pull request. Asks before merging it and before deleting the branch on GitHub. |
| `/safe-vibe:continue` | Read-only summary of where you left off: progress notes, git state, open pull requests, security alerts, and whether the secret scan hook is installed. |
| `/safe-vibe:check` | Read-only check that git, the GitHub CLI, Python and your git identity are ready. Installs nothing. |

Claude answers in the language you write in.

## How the secret scan is enforced

- Before every commit, `/safe-vibe:upload` installs (or updates) a git **pre-commit hook** in the project. After the first `/safe-vibe:upload` in a project, git itself runs the gitleaks scan before every commit there, whoever makes it: Claude, your editor's commit button, or you. A finding, or a scan that cannot run, stops the commit.
- The hook uses a copy of the scan script inside the project's `.git/hooks` folder, so it keeps working when the plugin is updated, disabled or removed.
- gitleaks is downloaded once at a pinned version (8.30.1) and checked against its official checksum. Findings are masked; secret values are never printed.
- If the project already has another pre-commit hook or its own hook folder (husky, for example), nothing is changed: `/safe-vibe:upload` then scans by hand before its own commits, and commits you make elsewhere are not scanned.
- Hooks are not pushed to GitHub. On another computer or a fresh clone, the next `/safe-vibe:upload` installs the hook again.
- Confirmed false positives go in the project's `.gitleaksignore` file.

## What it changes

- **In the project:** `.git/hooks/pre-commit` and `.git/hooks/safe-vibe-secret-scan.py` (the hook), plus `README.md`, `PROGRESS.md`, `CHANGELOG.md`, `.gitignore` and `.gitattributes` when missing (existing files are kept and only extended).
- **On GitHub, on the first upload:** creates a private repository, adds a short description and topics, turns on Dependabot security alerts, and adds a "Protect default branch" ruleset. The ruleset blocks direct pushes, force pushes and deletion of the default branch for every tool, so changes enter through pull requests; zero approvals are required, so you can merge your own.
- **On your computer:** downloads gitleaks once into `~/.claude/tools/gitleaks-8.30.1` (shared with safe-vibe-coding-kit).

## What it does not do

- It does not change your global `~/.claude/CLAUDE.md` or settings. A plugin cannot load always-on rules, and this one does not try: the rules live inside the commands.
- It does not merge pull requests or delete branches on GitHub without asking, and it never changes or removes your git identity.
- It does not install other plugins.

These are instructions for an AI assistant, not a guarantee. Review what it does, especially before publishing anything. The pre-commit hook is the one part that git enforces by itself.

## Requirements

- Claude Code
- [git](https://git-scm.com/downloads), the [GitHub CLI](https://cli.github.com) (`gh auth login`)
- [Python 3.9+](https://www.python.org/downloads/) for the secret scan (on Windows, tick "Add python.exe to PATH")

## Updating

Plugins from community catalogs do not update automatically by default. Update with:

```text
/plugin marketplace update falcreb
/plugin update safe-vibe@falcreb
```

then `/reload-plugins`. To turn on automatic updates, open `/plugin`, go to Marketplaces, select `falcreb` and enable auto-update.

## Removing

Uninstalling the plugin (`/plugin uninstall safe-vibe@falcreb`) leaves the pre-commit hook in your projects on purpose, so they stay protected. To remove the hook from one project, run this in that project's folder (`python3` on macOS/Linux); the copy in the hook folder removes itself:

```text
python .git/hooks/safe-vibe-secret-scan.py --uninstall-hook .
```

or delete `.git/hooks/pre-commit` and `.git/hooks/safe-vibe-secret-scan.py`. Only safe-vibe's own hook is removed; other hooks are left alone.

## Want always-on rules?

[safe-vibe-coding-kit](https://github.com/berkantshn/safe-vibe-coding-kit) is the full version: the same commands plus global rules that apply in every conversation (secrets, approvals, plain explanations), and an installer for a hand-picked set of plugins. It writes to your global `CLAUDE.md`, so it suits people who want that. If both are installed, safe-vibe recognizes the kit's hook and leaves it alone.

## Plugins that work well with it

Not installed by safe-vibe; add them yourself if you like (all from Anthropic's official catalog, `claude-plugins-official`):

| Plugin | What it does |
|---|---|
| superpowers | Asks what you really want, shows a design, writes a plan, then builds it test-first |
| context7 | Current documentation for the libraries you use |
| playwright | Lets Claude open your site in a real browser and test it |
| security-guidance | Warns about dangerous code while Claude edits |

## License

MIT. Made By FALCREB.

---

## Türkçe

[Claude Code](https://claude.com/claude-code) ile yazılımcı olmadan gerçek projeler geliştirenler için bir eklenti. Üç komut projeni GitHub'a güvenli şekilde taşır: ilk yüklemeden sonra her değişiklik bir pull request (PR: değişikliğin ana projeye eklenmeden önce incelenen hali) üzerinden girer, `/safe-vibe:upload` projeye [gitleaks](https://github.com/gitleaks/gitleaks) secret taramasını git pre-commit hook'u olarak kurar ve git o projedeki her commit'i tarar; Claude bir şeyi merge etmeden (ana projeye işlemeden) önce sorar.

**Yalnızca Claude Code içindir.** safe-vibe senin bilgisayarındaki git, GitHub CLI ve Python'u kullanır; bu yüzden claude.ai web sürümünde, mobil uygulamalarda ve Cowork'te çalışmaz.

### Kurulum

Claude Code içinde:

```text
/plugin marketplace add berkantshn/safe-vibe
/plugin install safe-vibe@falcreb
```

Sonra bilgisayarının hazır olup olmadığını görmek için bir kez `/safe-vibe:check` çalıştır.

### Komutlar

Üçü de yalnızca sen yazınca çalışır; Claude kendiliğinden başlatmaz. Claude, senin yazdığın dilde cevap verir.

| Komut | Ne yapar |
|---|---|
| `/safe-vibe:upload <repo-adı>` | Bulunduğun klasördeki projenin ilk yüklemesi veya güncellemesi. İlk seferde private bir GitHub reposu açar; sonraki her değişikliği bir branch'e koyup PR açar. Merge etmeden ve GitHub'daki branch'i silmeden önce sorar. |
| `/safe-vibe:continue` | Kaldığın yerin salt-okunur özeti: ilerleme notları, git durumu, açık PR'lar, güvenlik uyarıları ve tarama hook'unun kurulu olup olmadığı. |
| `/safe-vibe:check` | git, GitHub CLI, Python ve git kimliğinin hazır olup olmadığını kontrol eder. Hiçbir şey kurmaz. |

### Secret taraması nasıl zorlanıyor

- `/safe-vibe:upload` her commit'ten önce projeye bir git **pre-commit hook'u** kurar ya da günceller. Bir projede ilk `/safe-vibe:upload`'dan sonra, commit'i kim atarsa atsın (Claude, editörün commit düğmesi ya da sen) git taramayı kendisi çalıştırır. Bulgu varsa veya tarama yapılamazsa commit durur.
- Hook, projenin `.git/hooks` klasöründeki bir betik kopyasını kullanır; eklenti güncellense, kapatılsa ya da kaldırılsa da çalışmaya devam eder.
- gitleaks bir kez, sabit sürümle (8.30.1) indirilir ve resmi checksum ile doğrulanır. Bulgular maskelenir, secret değeri asla ekrana yazılmaz.
- Projede başka bir pre-commit hook'u ya da kendi hook klasörü (ör. husky) varsa hiçbir şey değiştirilmez: `/safe-vibe:upload` kendi commit'lerinden önce elle tarar, başka yerden atılan commit'ler taranmaz.

### Neleri değiştirir

- **Projede:** `.git/hooks/pre-commit` ve `.git/hooks/safe-vibe-secret-scan.py` (hook); eksikse `README.md`, `PROGRESS.md`, `CHANGELOG.md`, `.gitignore`, `.gitattributes` (var olanlar korunur, sadece eklenir).
- **GitHub'da, ilk yüklemede:** private repo açar, kısa açıklama ve konu etiketleri ekler, Dependabot güvenlik uyarılarını açar ve "Protect default branch" kuralını ekler. Bu kural ana branch'e doğrudan push'u, force push'u ve silmeyi her araç için engeller; değişiklikler PR ile girer, onay şartı yok, kendi PR'ını merge edebilirsin.
- **Bilgisayarında:** gitleaks bir kez `~/.claude/tools/gitleaks-8.30.1` içine indirilir (safe-vibe-coding-kit ile ortak).
- Hook'lar GitHub'a gitmez. Başka bilgisayarda ya da yeni bir klonda, ilk `/safe-vibe:upload` hook'u tekrar kurar.

### Yapmadıkları

- Genel `~/.claude/CLAUDE.md` dosyana ve ayarlarına dokunmaz; kurallar komutların içinde durur.
- PR'ları sormadan merge etmez, GitHub'daki branch'leri sormadan silmez, git kimliğini değiştirmez ya da silmez.
- Başka eklenti kurmaz.

Bunlar bir yapay zekâ asistanına verilen talimatlar, garanti değil. Özellikle bir şeyi yayınlamadan önce ne yaptığını gözden geçir. Git'in kendisinin zorladığı tek kısım pre-commit hook'udur.

### Gereksinimler, güncelleme, kaldırma

- Gereksinimler: git, GitHub CLI (`gh auth login`), tarama için Python 3.9+ (Windows'ta kurulumda "Add python.exe to PATH" işaretlenmeli).
- Güncelleme: `/plugin marketplace update falcreb`, `/plugin update safe-vibe@falcreb`, sonra `/reload-plugins`. Otomatik güncelleme `/plugin` > Marketplaces > `falcreb` altından açılır.
- Kaldırma: eklentiyi kaldırmak projelerdeki hook'u bilerek bırakır. Bir projeden hook'u silmek için o projenin klasöründe `python .git/hooks/safe-vibe-secret-scan.py --uninstall-hook .` çalıştır ya da `.git/hooks/pre-commit` ve `.git/hooks/safe-vibe-secret-scan.py` dosyalarını sil.

### Her an açık kurallar mı istiyorsun?

[safe-vibe-coding-kit](https://github.com/berkantshn/safe-vibe-coding-kit) tam sürümdür: aynı komutlara ek olarak her konuşmada geçerli genel kurallar ve seçilmiş eklentileri kuran bir yükleyici içerir. Genel `CLAUDE.md` dosyana yazar. İkisi birlikte kuruluysa safe-vibe kitin hook'unu tanır ve ona dokunmaz.

Lisans: MIT. Made By FALCREB.
