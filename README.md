# Codex-Antigravity-CLI

`antigravity-delegation`, Codex CLI içinden Google Antigravity CLI’ye (`agy`) analiz görevi vermek için kullanılan bir Codex becerisidir. Bir kod değişikliğini inceletebilir, bir tasarım kararı için ikinci görüş alabilir veya aynı Antigravity sohbetine bir takip sorusu gönderebilirsiniz. Codex, dönen bulguları kaynakta doğrular ve sonucu size aktarır. [Beceri talimatları](.agents/skills/antigravity-delegation/SKILL.md)

## Kurulum

1. Codex CLI’yi kurun ve `codex login` komutuyla ChatGPT hesabınıza giriş yapın. [Codex CLI](https://learn.chatgpt.com/docs/cli)
2. Resmî Antigravity CLI’yi kurun. Terminalde `agy` komutunu açıp Google hesabınızla giriş yapın. macOS’ta komut bulunamazsa `~/.local/bin/agy` yolunu kontrol edin. [Antigravity CLI](https://antigravity.google/docs/cli)
3. Depoyu klonlayıp kök dizininden Codex’i açın. Beceri deponun `.agents/skills/` dizininden yüklenir. [Codex beceri dizinleri](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```sh
git clone https://github.com/PPala10/Codex-Antigravity-CLI.git
cd Codex-Antigravity-CLI
codex
```

### Başka projelerde kullanım

Beceriyi diğer projelerinizde kullanmak için klonun kökünde aşağıdaki komutları çalıştırın. Ardından çalışmak istediğiniz proje dizininde yeni bir Codex oturumu açın. Bağlantı klonun dizinine işaret ettiği için klonu taşırsanız bağlantıyı da güncelleyin.

```sh
skill_source="$(pwd -P)/.agents/skills/antigravity-delegation"
skill_target="$HOME/.agents/skills/antigravity-delegation"

if [ ! -f "$skill_source/SKILL.md" ]; then
  printf '%s\n' 'Komutu klonun kök dizininde çalıştırın.' >&2
elif [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
  printf 'Beceri yolu zaten var. %s\n' "$skill_target" >&2
else
  mkdir -p "$HOME/.agents/skills" && ln -s "$skill_source" "$skill_target"
fi
```

## Kullanım

Aşağıdaki istemlerden birini Codex’in mesaj alanına yazın. İnceletmek istediğiniz dosyaları veya diff’i açıkça belirtin.

```text
$antigravity-delegation Yalnızca src/cache.ts dosyasındaki son değişiklikleri Antigravity’ye incelet. Davranış gerilemelerine odaklan ve bulguları dosya ve satır numarasıyla getir.
```

```text
$antigravity-delegation Kataloğumda Claude Sonnet varsa o modeli kullan. Yalnızca docs/queue-design.md dosyasını gönder ve yeniden deneme stratejisini değerlendirmesini iste.
```

```text
$antigravity-delegation Önceki Antigravity incelemesine aynı sohbetten devam et. İlk bulguyu doğrulamak için hangi testi eklememiz gerektiğini sor.
```

## Model seçimi ve kota

- `agy models` hesabınıza açık modelleri listeler. Gemini ve Claude seçenekleri hesabın kataloğuna göre değişir. Belirli bir model isterseniz Codex katalogdaki tam model kimliğini `--model` ile geçirir. Seçimi açık bırakırsanız Antigravity CLI kendi varsayılan modelini kullanır.
- `agy usage` Google hesabınızın Antigravity kullanımını gösterir. Codex ve Antigravity kotaları ayrı hesaplanır. Tek çağrının raporlanan token kullanımı JSON çıktısındaki `usage` alanındadır. [Antigravity planları](https://antigravity.google/docs/plans)

## Bir inceleme nasıl çalışır?

1. Codex, istediğiniz incelemeyi ve izin verdiğiniz girdileri belirler. Yalnızca ilgili dosyaları veya diff’i ayrı bir geçici dizine kopyalar. Kimlik bilgileri ve ilgisiz dosyalar paylaşım kapsamı dışında kalır.
2. Codex, değiştirilmemiş `agy` CLI’ını `--mode plan --sandbox --output-format json` seçenekleriyle ve görev için belirlenen bir zaman aşımıyla çağırır. Çıkış kodunu ve JSON durumunu kontrol eder. Başarılı çağrıda `response` alanını okur ve bulguları doğrular. [Headless mod](https://antigravity.google/docs/cli/headless/) · [Google’ın alt ajan kullanımı hakkında açıklaması](https://antigravity.google/docs/faq#can-i-use-antigravity-cli-headless-mode-from-another-harness-or-share-accounts)
3. Takip isteği geldiğinde Codex aynı görevin `conversation_id` değerini `--conversation` ile kullanır. Önceki çağrıda açıkça bir model seçtiyseniz aynı kimliği korur.

## Sorun giderme

- **Beceri görünmüyor.** Yeni bir Codex oturumu açın. Kullanıcı düzeyinde kurduysanız `~/.agents/skills/antigravity-delegation` bağlantısının `SKILL.md` içeren klasöre işaret ettiğini kontrol edin.
- **Oturum açma, model veya kota hatası.** `agy` ile Google oturumunuzu, `agy models` ile model erişimini, `agy usage` ile kotanızı kontrol edin.
- **`127.0.0.1` bağlantı noktası açılamıyor.** Antigravity CLI yerel bir sunucu başlatır. Kullandığınız Codex oturumunun izinleri bu adımı engelliyorsa `agy` komutunu kendi terminalinizde açıp giriş ve katalog erişimini doğrulayın.
