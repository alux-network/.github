# Translating the organization profile

The organization page at [github.com/alux-network](https://github.com/alux-network) shows `profile/README.md`. Translations live next to it.

## Files

The languages and their order follow the language menu on [alux.network](https://alux.network).

| Language | File | Website path |
|---|---|---|
| English (source) | `profile/README.md` | `/` |
| Simplified Chinese | `profile/README.zh-Hans.md` | `/zh` |
| Traditional Chinese | `profile/README.zh-Hant.md` | `/zh-hant` |
| Korean | `profile/README.ko.md` | `/ko` |
| Japanese | `profile/README.ja.md` | `/ja` |
| Spanish | `profile/README.es.md` | `/es` |
| Arabic | `profile/README.ar.md` | `/ar` |
| Russian | `profile/README.ru.md` | `/ru` |
| German | `profile/README.de.md` | `/de` |
| French | `profile/README.fr.md` | `/fr` |
| Ukrainian | `profile/README.uk.md` | `/uk` |
| Vietnamese | `profile/README.vi.md` | `/vi` |

File names use BCP 47 language tags. When alux.network adds a language, add a file with the same structure and a link in every language switcher, in the website's order.

## Rules

1. English is the source. Change English first, then update every translation in the same pull request.
2. Every file starts with the same language switcher, in the same order. The current language is bold and not linked.
3. Switcher links are absolute (`https://github.com/alux-network/.github/blob/main/profile/...`). Relative links do not resolve on the organization page. English links back to the organization page.
4. Keep the same sections and links, in the same order, in every file. Website and roadmap links point to the matching language path on alux.network.
5. Link text shows the address without `https://`; the link itself keeps `https://`.
6. ALUX, Tolang, TVM and repository names stay in English. GLVM and long transactions use the names on the matching language version of alux.network; Merge uses the name in the ALUX block explorer.
7. The community links follow the official resources listed in the pinned post of the ALUX Telegram channel.
8. The Arabic file is wrapped in `<div dir="rtl">` so it reads right to left.

## Terms

| | GLVM | Long transactions | Merge |
|---|---|---|---|
| zh-Hans | 全局逻辑虚拟机 | 长交易 | 合并 |
| zh-Hant | 全域邏輯虛擬機 | 長交易 | 合併 |
| ko | 전역 논리 가상 머신 | 장기 트랜잭션 | 병합 |
| ja | グローバル論理仮想マシン | 長期トランザクション | マージ |
| es | máquina virtual lógica global | transacciones de larga duración | fusión |
| ar | الآلة الافتراضية المنطقية العالمية | المعاملات طويلة الأمد | دمج |
| ru | Глобальная логическая виртуальная машина | длинные транзакции | слияние |
| de | globale logische virtuelle Maschine | Langtransaktionen | Zusammenführung |
| fr | machine virtuelle logique globale | transactions longues | fusion |
| uk | Глобальна логічна віртуальна машина | довгі транзакції | злиття |
| vi | Máy ảo logic toàn cục | giao dịch dài | hợp nhất |
