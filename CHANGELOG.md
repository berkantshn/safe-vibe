# Changelog

Bu proje [Keep a Changelog](https://keepachangelog.com/tr/1.1.0/) formatını takip eder.

## [Unreleased]

## [1.0.3] - 2026-12-28

### Değişenler
- `/safe-vibe:upload` artık kendi adımlarının kullanıcının CLAUDE.md kurallarından üstün olduğunu söylemiyor. Merge ve branch silme öncesi onay soruları aynen duruyor; kullanıcının kuralları farklıysa komut farkı belirtip hangisine uyulacağını soruyor.

## [1.0.2] - 2026-12-17

### Eklenenler
- Eklentiye ikon eklendi (eklenti klasöründeki ikon dosyası: mordan camgöbeğine renk geçişli kalkan içinde git dalı). Anthropic eklenti dizini, ikonu yalnızca eklenti ilk kez kaydedilirken alıyor.

## [1.0.1] - 2026-12-17

### Değişenler
- README'nin başına (İngilizce ve Türkçe) ve eklenti açıklamasına eklentinin yalnızca Claude Code içinde çalıştığı yazıldı: bilgisayardaki git, GitHub CLI ve Python'u kullandığı için claude.ai web, mobil uygulamalar ve Cowork'te çalışmaz. Anthropic eklenti dizinindeki kullanıcıyı ve inceleyiciyi yanıltmaması için.

## [1.0.0] - 2026-12-17

### Eklenenler
- İlk sürüm: `/safe-vibe:upload`, `/safe-vibe:continue` ve `/safe-vibe:check` komutları; üçü de yalnızca kullanıcı yazınca çalışır. Upload, merge etmeden ve GitHub'daki branch'i silmeden önce soruyor, git kimliğine dokunmuyor, genel CLAUDE.md'yi değiştirmiyor.
- gitleaks secret taraması git pre-commit hook'u olarak her commit'te çalışıyor. Betik projenin hook klasörüne kopyalandığı için eklenti güncellense veya kaldırılsa da hook çalışmaya devam ediyor; safe-vibe-coding-kit ve claude-config hook'ları tanınıyor, bozuk olanı yalnızca onayla değiştiriliyor.
