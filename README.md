# Logomony Skills

Claude için açık kaynak, Türkçe skill'ler. [Logomony](https://logomony.com) (tasarım, reklam ve yazılım stüdyosu, İstanbul) hazırlar; ücretsizdir, MIT lisanslıdır.

Skill, Claude'a belirli bir işi nasıl yapacağını öğreten bir klasördür (`SKILL.md` ve yanındaki dosyalar). Bir kez kurarsınız, Claude gerektiğinde kendisi kullanır.

## Skill'ler

| Skill | Ne yapar |
| --- | --- |
| [dogal-turkce](dogal-turkce/) | Türkçe metindeki yapay zekâ kokusunu temizler: uzun tire, "X değil, Y" kalıbı, şişirme, çeviri Türkçesi, emoji yağmuru. Anlamı ve sizin sesinizi korur, neyi değiştirdiğini listeler. "Bu yapay mı?" derseniz yalnızca tespit eder. |

Yeni skill'ler bu depoya eklenir. Takip etmek için sağ üstteki ⭐ ya da **Watch**.

## Kurulum

### claude.ai (web ve masaüstü uygulaması)

1. Bu sayfada **Code → Download ZIP** ile depoyu indirin, açın.
2. Kullanmak istediğiniz skill klasörünü (ör. `dogal-turkce`) tek başına zip yapın. Zip'in içinde klasörün kendisi olmalı.
3. claude.ai'de **Ayarlar → Özellikler (Capabilities)** bölümünde skill yükleme alanından zip'i yükleyin.

Skill'ler Pro, Max, Team ve Enterprise planlarda, kod çalıştırma açıkken kullanılabilir.

### Claude Code

```bash
git clone https://github.com/logomony/skills.git
cp -r skills/dogal-turkce ~/.claude/skills/
```

Windows'ta hedef klasör `%USERPROFILE%\.claude\skills\`.

## Kullanım

Claude'a metni verip şöyle deyin:

- "Bu metni doğallaştır" ya da "yapay kokmasın"
- "Bu yapay mı?" (yalnızca tespit)

Yeni bir metin yazdırırken de skill kendiliğinden devreye girer.

## Katkı

Bir kalıp gözden kaçtıysa ya da bir düzeltme Türkçeyi bozuyorsa **Issues**'a yazın. Örnek metinle gelirseniz daha hızlı bakarız.

## Lisans

MIT. Ayrıntı: [LICENSE](LICENSE).
