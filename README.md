# yapayzekalar.org skill'leri

[yapayzekalar.org](https://yapayzekalar.org) olarak kendi işlerimizde kullandığımız ajan skill'leri. Hepsi Türkçe.

| Skill | Ne yapar | Ana model |
|---|---|---|
| [`orchestrate-fable`](skills/orchestrate-fable/SKILL.md) | Büyük bir işi parçalara böler, paralel Claude ve Codex ajanlarına dağıtır, teslimleri bağımsız bir ajana doğrulatır | Fable 5.2 |
| [`opus-orchestration`](skills/opus-orchestration/SKILL.md) | Aynı düzenin Opus ile yönetilen sürümü | Opus 5.6 |
| [`codex-cli`](skills/codex-cli/SKILL.md) | Claude'un Codex CLI üzerinden GPT modellerine soru sormasını, iş yaptırmasını ve görsel ürettirmesini sağlar | Fark etmez |

İki orkestrasyon skill'i aynı çalışma düzenini kurar:

- Her işi zorluğuna göre uygun modele verir ve modele göre ayrı görev tarifi yazar.
- İşleri tek bir `BACKLOG.md` dosyasında takip eder.
- Ajanın "bitti" demesini yeterli saymaz, teslimi üretmeyen bir ajana kontrol ettirir.
- Claude ve Codex limitlerini izler, işi buna göre dağıtır.
- Sohbet kesilirse ya da sıkıştırılırsa kaldığı yerden devam eder.

## Kurulum

### Claude Code eklentisi olarak

```
/plugin marketplace add yapayzekalarorg/skills
/plugin install orchestrate-fable@yapayzekalar
/plugin install opus-orchestration@yapayzekalar
/plugin install codex-cli@yapayzekalar
```

İki orkestrasyon skill'ini birden kurmanız gerekmez, ana modelinize uyanı seçin. Ajanların GPT modellerini de kullanmasını istiyorsanız yanına `codex-cli` skill'ini ekleyin.

### Elle

```bash
git clone https://github.com/yapayzekalarorg/skills.git yapayzekalar-skills
mkdir -p ~/.claude/skills
cp -r yapayzekalar-skills/skills/opus-orchestration ~/.claude/skills/
```

## Kullanım

Projenizin klasöründe bir sohbet açın, skill'i çağırıp işi anlatın:

```
/opus-orchestration Bu oyuna kayıt sistemi ve ayarlar ekranı ekle, testlerini de yaz.
```

## Bilmeniz gerekenler

- **Limit harcar.** Birden çok ajan aynı anda çalışır. Tek dosyalık küçük işlerde kullanmayın.
- **Codex isteğe bağlıdır.** GPT modelleri ve görsel üretimi için bu repodaki `codex-cli` skill'i, bilgisayarınızda kurulu Codex CLI ve açık bir OpenAI hesabı gerekir. Bunlar yoksa Codex işleri beklemeye alınır, Claude tarafı çalışmaya devam eder.
- **`codex-cli` Windows'ta denendi.** Örnek komutlar PowerShell içindir.
- **Model adları Aralık 2026'ya göredir.** Hesabınızda olmayan bir model varsa `SKILL.md` içindeki tabloyu kendinize göre değiştirin.
- Skill'ler ajanınıza talimat verir. Kurmadan önce `SKILL.md` dosyasını okuyun.

## Lisans

[MIT](LICENSE). Telif satırını koruyarak kullanabilir, değiştirebilir ve paylaşabilirsiniz.
