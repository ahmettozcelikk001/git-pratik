# Git Pratik Reposu

Bu repo **yalnızca alıştırma içindir**. Burada gerçek bir proje yok. Git Görev Oyunu'ndaki görevleri burada yaparsın. Dal aç, commit at, PR aç, çakışma çöz, hata yap: hepsi serbest.

## Kurallar (oyundaki gerçek akışın aynısı)

| Konu | Kural |
|---|---|
| `main` dalı | Korumalı. Doğrudan push edilemez, her değişiklik PR ile gelir. |
| Dal adı | `feature/CU-<sayı>-<kisa-ad>` (ör. `feature/CU-101-giris-formu`). Sayı için görevdeki sahte kart numarasını kullan. |
| Commit ve PR başlığı | `feat: açıklama` biçimi. Tür İngilizce (`feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `ci`), açıklama Türkçe ve küçük harfle başlar, sonunda nokta olmaz. |
| PR | Bir PR, bir görev. En az 1 onay ve yeşil `kurallar` kontrolü gerekir. |
| Birleştirme | Yalnızca squash merge. |

## Nasıl katılırım?

1. Repo sahibi seni collaborator olarak ekler, daveti kabul et.
2. Repoyu klonla: `git clone <bu reponun adresi>`
3. Oyunun verdiği görevi yap.

## Klasörler

- `oyuncular/`: Seviye 4 görevinde buraya kendi dosyanı eklersin (`oyuncular/<github-kullanici-adin>.md`).
- `senaryolar/`: Çakışma seviyesi için hazır dosyalar ve dallar.
