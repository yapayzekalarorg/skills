---
name: codex-cli
description: OpenAI Codex CLI'ı (codex) çalıştırarak GPT modellerine soru sormak, onlara iş yaptırmak veya GPT ile görsel/resim üretmek. Kullanıcı "Codex", "Codex CLI", "GPT'ye sor", "GPT-6-Astra/Sol/Terra/Luna", "OpenAI modeli", "GPT ile resim/görsel üret" dediğinde veya ikinci bir görüş için GPT kullanılmasını istediğinde kullan.
---

# Codex CLI kullanımı

Codex CLI npm ile global kurulur (`@openai/codex`). Codex masaüstü uygulaması da varsa ikisi aynı `~/.codex` klasörünü ve aynı oturum açmış hesabı kullanır. ChatGPT hesabıyla oturum açıldıysa API anahtarı gerekmez.

Örnekler Windows PowerShell içindir. `codex` komutları macOS ve Linux'ta da aynıdır, yalnız dosya okuma ve PATH satırlarını kendi kabuğuna göre yaz.

## 1. Kurulumu doğrula

```powershell
codex --version
```

`codex` bulunamazsa önce PATH'i yenile (kurulumdan önce açılmış kabuklarda gerekir), sonra tekrar dene:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User'); codex --version
```

Hâlâ yoksa kullanıcıya kurulum komutunu öner: `npm install -g @openai/codex`. Oturum açık değilse `codex login` komutunu kullanıcı kendisi çalıştırsın.

## 2. Modeller

Güncel model listesi `~/.codex/models_cache.json` içinde. Model adını kullanıcıdan duyduğun şekliyle tahmin etme, buradan slug'ı bul:

```powershell
(Get-Content "$env:USERPROFILE\.codex\models_cache.json" -Raw | ConvertFrom-Json).models | Select-Object slug,display_name,visibility | Format-Table -AutoSize
```

Örnek eşleme: "GPT Astra" → `gpt-6-astra`, "Sol" → `gpt-6.1-sol` (varsayılan model `~/.codex/config.toml` içindeki `model =` satırında). Kullanıcı model belirtmezse `-m` verme, varsayılan kullanılsın.

## 3. Tek seferlik soru sormak / iş yaptırmak

Etkileşimsiz mod `codex exec` kullan:

```powershell
codex exec --skip-git-repo-check -m gpt-6-astra --sandbox read-only "Merhaba, nasılsın?"
```

- `--skip-git-repo-check`: Git deposu dışındaki klasörlerde zorunlu.
- `--sandbox`: Sadece soru/cevap için `read-only`. Codex'in dosya yazması gerekiyorsa `workspace-write` (yalnızca çalışma klasörüne yazar). `danger-full-access` ve `--dangerously-bypass-*` bayraklarını kullanıcı açıkça istemedikçe kullanma.
- `-C <klasör>` ile çalışma klasörünü ver; `--add-dir <klasör>` ile ek yazılabilir klasör ekle.
- Sadece son cevabı temiz almak için `-o <dosya>` (`--output-last-message`) kullan; çıktıdaki oturum başlığı ve araç adımlarını kullanıcıya dökme.
- `-i <resim>` ile prompt'a görsel ekleyebilirsin.
- Kalıcı oturum dosyası istemiyorsan `--ephemeral`.
- Uzun sürebilir: komutu çalıştırdığın aracın zaman aşımını yüksek tut (görsel üretimi için ~400000 ms).

### Reasoning effort ve uzun brief

- Effort'u çağrı başına ayarla: `-c model_reasoning_effort="medium"` (seviyeler: low, medium, high, xhigh, max, ultra).
- Uzun brief'i UTF-8 dosyaya yaz ve stdin'den ver (sondaki `-` önemli):

```powershell
$OutputEncoding = [System.Text.UTF8Encoding]::new($false); Get-Content "<brief.md>" -Raw -Encoding utf8 | codex exec --skip-git-repo-check -m gpt-6.1-sol -c model_reasoning_effort="medium" --sandbox workspace-write -C "<klasör>" -o "<sonuc.md>" -
```

### PowerShell tuzakları

- `< $null` gibi stdin yönlendirmesi PowerShell'de hata verir; kullanma. "Reading additional input from stdin..." mesajı zararsız, komut yine çalışır.
- Prompt'u çift tırnak içinde ver; içinde `$` varsa tek tırnak kullan.
- Windows PowerShell 5.1, borudan geçen Türkçe karakterleri varsayılan ayarda bozar. Yukarıdaki `$OutputEncoding` ve `-Encoding utf8` bunun için var.

## 4. GPT ile görsel üretmek

Codex'in yerleşik `image_gen` aracı (feature: `image_generation`) kullanılır, API anahtarı gerekmez. Codex üretilen görseli `~/.codex/generated_images/<oturum-id>/...png` içine kaydeder, sonra hedefe kopyalar.

```powershell
codex exec --skip-git-repo-check --sandbox workspace-write -C "<HEDEF_KLASÖR_MUTLAK_YOL>" "Image generation aracını kullanarak <görsel tarifi> üret. Üretilen görseli <HEDEF_KLASÖR_MUTLAK_YOL>\<dosya>.png olarak kaydet (mutlak yol kullan)."
```

- Prompt'ta hedefi **mutlak yol** olarak ver: göreli `.\dosya.png` ile kopyalama denemesi Codex sandbox'ında `C:\` köküne düşüp "erişim reddedildi" hatası verdi.
- Komuttan sonra dosyanın oluştuğunu doğrula. Oluşmadıysa `~/.codex/generated_images` altındaki en yeni PNG'yi kendin kopyala.
- Görseli açıp kontrol et, sonra kullanıcıya göster.

## 5. Kullanıcıya rapor

- Hangi modelin kullanıldığını (çıktıdaki `model:` satırı) ve Codex'in cevabını aynen aktar.
- Görsel ürettiysen dosyanın yolunu ve kısaca neyi gösterdiğini söyle.
- Kullanıcı kendisi denemek isterse etkileşimli komutu ver: `codex -m <slug>`.

## 6. Windows'ta yönetici izni (UAC) penceresi

Her Codex işinde yönetici izni penceresi çıkıyorsa olası neden sandbox modudur. Aralık 2026'da bir Windows 11 bilgisayarda görülen durum:

- `elevated` modda `features.network_proxy` her işte boş port seçiyor (3128, 3129...). Port değişince güvenlik duvarı kuralı için yönetici izni isteniyor (hata 1223).
- `~/.codex/config.toml` içinde `[windows]` altına `sandbox = "mxc"` yazınca pencere kesildi ve üç eşzamanlı `workspace-write` işi sorunsuz çalıştı. Bu bir güvenlik ayarıdır: kullanıcıya sormadan değiştirme. Tek iş için geçici yol: `-c windows.sandbox=mxc`.
- Pencere yine çıkarsa bu değerin `elevated`'e dönüp dönmediğine, sonra `~/.codex/.sandbox/sandbox.<tarih>.log` içindeki `sandbox setup required` satırına bak.
- `codex.exe` için çıkan "Windows Güvenliği" (güvenlik duvarı) penceresi ayrı bir şeydir: yönetici izni değildir, işi durdurmaz, "İptal" yeterlidir.
- İzin pencerelerini kullanıcı yerine tıklama; pencere çıkıyorsa nedenini gider.
- Sandbox içinden yalnız `features.network_proxy.domains` listesindeki adreslere çıkılır. `curl.exe` sertifika iptal denetiminde takılabilir (CRYPT_E_REVOCATION_OFFLINE).
- Git Bash'te `cmd.exe /c` yolu bozulur; `codex sandbox -- cmd.exe ...` denemelerini PowerShell'den yap.

## Gizlilik

Codex'e gönderilen her şey OpenAI'ye gider. Kullanıcının istemediği özel dosya içeriklerini, şifreleri veya kişisel bilgileri prompt'a koyma.
