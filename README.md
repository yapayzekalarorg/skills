# yapayzekalar.org skill'leri

[yapayzekalar.org](https://yapayzekalar.org) olarak kendi işlerimizde kullandığımız ajan skill'leri. Hepsi Türkçe.

| Skill | Ne yapar | Ana model |
|---|---|---|
| [`orchestrate-fable`](skills/orchestrate-fable/SKILL.md) | Büyük bir işi parçalara böler, paralel Claude ve Codex ajanlarına dağıtır, teslimleri bağımsız bir ajana doğrulatır | Fable 5.2 |
| [`opus-orchestration`](skills/opus-orchestration/SKILL.md) | Aynı düzenin Opus ile yönetilen sürümü | Opus 5.6 |

İkisi de aynı çalışma düzenini kurar:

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
```

İkisini birden kurmanız gerekmez, ana modelinize uyanı seçin.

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
- **Codex isteğe bağlıdır.** GPT modelleri ve görsel üretimi, bilgisayarınızda Codex CLI ile onu anlatan `codex-cli` adlı bir skill olmasını bekler. Bu repoda o skill yok. Yoksa Codex işleri beklemeye alınır, Claude tarafı çalışmaya devam eder.
- **Model adları Aralık 2026'ya göredir.** Hesabınızda olmayan bir model varsa `SKILL.md` içindeki tabloyu kendinize göre değiştirin.
- Skill'ler ajanınıza talimat verir. Kurmadan önce `SKILL.md` dosyasını okuyun.
