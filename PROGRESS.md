# İlerleme Notları

### [2026-12-28 - DESKTOP-RONHK6V]
- **Yapılanlar & Kararlar:**
  - acvnace/awesome-vibe-coding-resources #473 iki istekle kapatıldı: upload komutu kullanıcı talimatlarından üstün olduğunu söylemesin, liste satırı kısalsın. Birincisi düzeltildi (branch `fix/upload-instruction-precedence`); onay soruları aynen duruyor (PR #6).
  - Karar (kullanıcı): düzeltme v1.0.3 olarak yayınlandı (branch `chore/release-v1.0.3`), ardından acvnace'e kısaltılmış satırla yeni PR açılacak.
- **Son Commit:** 0f81e6f Merge pull request #6 from berkantshn/fix/upload-instruction-precedence
- **Aktif Branch:** main
- **Sıradaki İlk İş (Next Action):** acvnace'e açılan yeni PR'ın sonucunu izle; bakımcı yazarsa cevap göndermeden önce kullanıcıya gösterilir.
- **Bilinen Sorunlar / Dikkat Edilmesi Gerekenler:**
  - Komut metinlerine kullanıcının ya da Claude Code'un talimatlarından üstün olduğunu söyleyen cümle yazma.

### [2026-12-17 - DESKTOP-RONHK6V] (test ortamı)
- **Yapılanlar & Kararlar:**
  - Dizin portalının "May use a credential from the user's machine" bulgusunun nedeni: test dosyası ortam değişkenlerinin tamamını kopyalıyordu (`os.environ`), betik de internetten gitleaks indiriyor; portal ikisini birlikte "kimlik bilgisi dışarı çıkabilir" sayıyor. Test artık yalnızca PATH ve (Windows'ta) SYSTEMROOT veriyor (branch `test/minimal-env`). Sürüm artırılmadı: eklentinin davranışı değişmedi.
- **Son Commit:** 7184c8e Merge pull request #4 from berkantshn/docs/icon-path-mentions
- **Aktif Branch:** main
- **Sıradaki İlk İş (Next Action):** Portalda Re-validate: kimlik bilgisi bulgusu kalkmalı. Doğrulanmış kuruluş için hangi alan adı ve kimlikle başvurulacağına kullanıcı karar verecek (portal "yasal ad ve web sitesi alan adıyla eşleşmeli" diyor).
- **Bilinen Sorunlar / Dikkat Edilmesi Gerekenler:**
  - Testlerde `os.environ`'u bütün olarak kopyalama; gereken değişkenleri tek tek ver.

### [2026-12-17 - DESKTOP-RONHK6V] (ikon yolu)
- **Yapılanlar & Kararlar:**
  - Dizin portalı "Image or font file that the plugin's code could run" bulgusu verdi: CHANGELOG ve PROGRESS ikonun tam dosya yolunu yazıyordu, portal metinde adı geçen resmi "kod olarak çalıştırılabilir" sayıyor. Notlardaki yol kaldırıldı (branch `docs/icon-path-mentions`). Karar: yalnızca not değişikliği olduğu için sürüm artırılmadı.
- **Son Commit:** 5292346 Merge pull request #3 from berkantshn/feat/plugin-icon
- **Aktif Branch:** main
- **Sıradaki İlk İş (Next Action):** Portalda Re-validate: bu bulgu kalkmalı. Doğrulanmış kuruluş talebi (falcreb.com; DNS cPanel'de, GüzelHosting).
- **Bilinen Sorunlar / Dikkat Edilmesi Gerekenler:**
  - Repo metinlerinde ikonun tam dosya yolunu yazma (yalnızca `plugin.json`'da durmalı).

### [2026-12-17 - DESKTOP-RONHK6V] (v1.0.2)
- **Yapılanlar & Kararlar:**
  - Anthropic dizini portalının doğrulaması üç bulgu verdi: (1) ENGEL: betik içeren eklentiler yalnızca doğrulanmış kuruluşlardan kabul ediliyor (`scripts/secret_scan.py`); (2) "kullanıcının bilgisayarındaki bir kimlik bilgisini kullanabilir" → reddedilecek (muhtemelen `gh` girişi); (3) UYARI: ikon yok.
  - Karar (kullanıcı): falcreb.com alan adıyla "Request verified" istenecek, (2) için itiraz edilecek, betiksiz yeniden yazım yapılmayacak. İkon: üç taslaktan B (kalkan + git dalı, FALCREB sitesinin mor/camgöbeği renkleri) seçildi; ikon dosyası (1024×1024, `.claude-plugin` klasöründe) ve `plugin.json` `icon` alanı eklendi, sürüm 1.0.2 (branch `feat/plugin-icon`).
- **Son Commit:** aee704d Merge pull request #2 from berkantshn/docs/claude-code-only
- **Aktif Branch:** main
- **Sıradaki İlk İş (Next Action):** Kullanıcı portalda Re-validate yapıp ikon uyarısının kalktığını görecek, sonra Submissions → Help and appeals → Request verified (falcreb.com). Doğrulama gelince gönder ve kimlik bilgisi bulgusuna itiraz et.
- **Bilinen Sorunlar / Dikkat Edilmesi Gerekenler:**
  - Yerel `claude plugin validate` (2.1.247) `icon` alanını tanımıyor, "zararsız" diye uyarıyor; asıl kontrol dizin portalında.
  - Dizin ikonu yalnızca ilk kayıtta alıyor: eklenti taslağı ikon olmadan kaydedilmemeli.

### [2026-12-17 - DESKTOP-RONHK6V] (v1.0.1)
- **Yapılanlar & Kararlar:**
  - v1.0.0 etiketlendi ve acvnace/awesome-vibe-coding-resources'a başvuruldu (PR #473; listenin otomatik kontrolü ilk katkı olduğu için bakımcı onayı bekliyor).
  - Anthropic eklenti dizini başvurusu öncesi: README'nin başına (EN + TR) ve `plugin.json` açıklamasına "yalnızca Claude Code içindir" notu eklendi; sürüm 1.0.1 (branch `docs/claude-code-only`). Sebep: dizin claude.ai web, mobil ve Cowork ile ortak, ama eklenti bilgisayardaki git/gh/Python'a ihtiyaç duyuyor.
- **Son Commit:** ea01e31 Merge pull request #1 from berkantshn/docs/release-v1.0.0
- **Aktif Branch:** main
- **Sıradaki İlk İş (Next Action):** Kullanıcı Anthropic dizinine claude.ai/directory/manage üzerinden başvuracak (kaynak `berkantshn/safe-vibe`, etiket v1.0.1). Python betiğinin gitleaks indirmesi otomatik taramada "held for a reviewer" çıkarabilir; README'de açıkça yazıyor. acvnace PR #473'ü takip et.
- **Bilinen Sorunlar / Dikkat Edilmesi Gerekenler:**
  - Önceki bölümlerdeki ertelenen küçük konular hâlâ geçerli.
  - Dizin her yeni sürümde `plugin.json` `version` artırılmasını istiyor.

### [2026-12-17 - DESKTOP-RONHK6V]
- **Yapılanlar & Kararlar:**
  - CHANGELOG'daki `[Unreleased]` içeriği `[1.0.0] - 2026-12-17` başlığı altına taşındı; `[Unreleased]` bilerek boş bırakıldı (bu commit'in kendisi sürüm hazırlığı, yeni bir özellik değil).
  - Bu PR, upload komutunun merge sorusunu gerçek bir repoda görmek için de bir deneme: `/safe-vibe:upload` main'e doğrudan commit atmadı, `docs/release-v1.0.0` branch'i açıp PR üzerinden ilerledi.
  - 48 test `python -m unittest` ile çalıştırıldı, hepsi geçti. Projede lint/format aracı yok.
- **Son Commit:** 04d850c docs: add progress notes
- **Aktif Branch:** docs/release-v1.0.0
- **Sıradaki İlk İş (Next Action):** PR merge edildikten sonra `v1.0.0` etiketini at ve push et. Sonra acvnace başvuru metni (göndermeden önce kullanıcıya gösterilir) ve Anthropic dizini başvurusu.
- **Bilinen Sorunlar / Dikkat Edilmesi Gerekenler:**
  - Bir önceki bölümdeki ertelenen küçük konular hâlâ geçerli.

### [2026-12-17 - DESKTOP-RONHK6V]
- **Yapılanlar & Kararlar:**
  - Neden: acvnace/awesome-vibe-coding-resources #465 kiti reddetti (genel CLAUDE.md'ye yazıyor, otomatik merge/silme izni veriyor, yerel kimliği siliyor). Karar: kit "tam sürüm" olarak kalır, safe-vibe onun "hafif sürümü" olan bir Claude Code eklentisi olur. Tasarım ve plan GithubProfileAch reposunda (`docs/superpowers/specs|plans/2026-12-17-safe-vibe-eklenti*`).
  - Üç komut (`/safe-vibe:upload`, `continue`, `check`), hepsi `disable-model-invocation: true` ile yalnızca kullanıcı yazınca çalışır. Upload merge ve GitHub'daki branch'i silmeden önce sorar, git kimliğine dokunmaz; komutlar genel kurallardan yalnızca daha sıkı olduğu yerde öncelikli.
  - Dil kararı: eklentinin gösterdiği her şey İngilizce, Claude kullanıcının dilinde cevap verir. Repo'nun README'si iki dilli, kod yorumları ve bu notlar Türkçe.
  - Tarama betiği kitin v1.3.0 betiğinden türetildi. Hook, betiği projenin hook klasörüne kopyalar (eklenti güncellense/kaldırılsa da çalışır). Kitin ve claude-config'in hook'larını tanır, bozuk olanı yalnızca `--replace-broken` ile değiştirir; `--uninstall-hook` sadece kendi dosyalarını siler.
  - Doğrulama: 48 test; `claude plugin validate`; yerel katalogla kurulum denemesi (check/continue salt-okunur, sahte token'lı commit durdu, eklenti kaldırılınca hook çalışmaya devam etti); bağımsız inceleme ("with fixes", kritik yok, önemli bulgular düzeltildi).
- **Son Commit:** 8a6b5de docs: state exactly what the scan covers and what the plugin changes
- **Aktif Branch:** main
- **Sıradaki İlk İş (Next Action):** GitHub'dan kurulum denemesi, upload'un merge sorusunu gerçek repoda görmek (v1.0.0 CHANGELOG PR'ı), v1.0.0 etiketi. Sonra acvnace başvuru metni (göndermeden önce kullanıcıya gösterilir) ve Anthropic dizini başvurusu.
- **Bilinen Sorunlar / Dikkat Edilmesi Gerekenler:**
  - Ertelenen küçük konular: core.hooksPath varken `--uninstall-hook` "kaldırılacak bir şey yok" diyor ama .git/hooks'taki kopya kalıyor; `--replace-broken` sonrası mesaj "updated" diyor; README'deki kaldırma komutu worktree/alt modül içinde çalışmaz; sadece merge için upload'u tekrar çalıştırmak ek PROGRESS commit'i ekler; `git init` master oluşturabilir; işaret satırı dosyanın herhangi bir yerinde aranıyor.
  - `scripts/secret_scan.py` kitteki betikle büyük ölçüde aynı; bir düzeltme iki repoda da yapılmalı (ileride kitin bu eklentinin üstüne kurulması değerlendirilecek).
  - Repo public: bu dosyaya secret veya kişisel bilgi yazma.
