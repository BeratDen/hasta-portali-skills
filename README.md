# hasta-portali-skills

Hasta portalı geliştirmek için Claude Code skill'leri. İçerik Türkçe ve KVKK odaklıdır.

| Skill | Ne yapar |
|---|---|
| `hasta-portali` | Orkestratör. İşin türüne göre (yeni özellik, hata, inceleme) doğru skill zincirini sırayla yürütür. UI işlerinde kod yazmadan önce mockup gösterir ve onay bekler. |
| `kvkk-saglik-verisi` | Sağlık verisi kuralları: veri sınıflandırması, IDOR / rol matrisi, audit log, şifreleme, maskeleme, rıza ve hasta hakları, kontrol listesi. |

## Kurulum

```bash
git clone https://github.com/BeratDen/hasta-portali-skills
cp -r hasta-portali-skills/skills/* ~/.claude/skills/
```

Proje bazlı kurulum için `skills/*` klasörlerini projenin `.claude/skills/` dizinine kopyalayın.

## Kullanım

```
/hasta-portali randevu iptal özelliği ekle
/kvkk-saglik-verisi   # sadece KVKK kontrol listesi / inceleme
```

## Bağımlılıklar

`hasta-portali` şu skill'leri çağırır. Kurulu olmaları önerilir:

- [superpowers](https://github.com/obra/superpowers): brainstorming, writing-plans, subagent-driven-development, test-driven-development, systematic-debugging, verification-before-completion, finishing-a-development-branch, using-git-worktrees
- Claude Code yerleşik: `security-review`, `code-review`
- İsteğe bağlı: `frontend-design`, `dataviz`, `archify`, `caveman:migration`, playwright MCP

## Uyarı

Bu skill'ler hukuki danışmanlık değildir. Aydınlatma metni, VERBİS kaydı ve yurt dışı aktarım gibi konularda hukuk/uyum ekibinize danışın.
