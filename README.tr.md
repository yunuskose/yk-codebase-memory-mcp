# yk-codebase-memory-mcp

`codebase-memory-mcp` projesinin YK Yazılım odaklı Türkçe sürümüdür.

## Hızlı Erişim

- 🌐 Web sitesi: [ykyazilim.com.tr](https://ykyazilim.com.tr)
- 📬 İletişim: [ykyazilim.com.tr/iletisim](https://ykyazilim.com.tr/iletisim)
- 📰 Blog / Duyurular: [ykyazilim.com.tr/blog](https://ykyazilim.com.tr/blog)
- 💼 Hizmetler: [ykyazilim.com.tr/hizmetler](https://ykyazilim.com.tr/hizmetler)

> Not: Yukarıdaki alt sayfa adresleri sitenizde farklıysa, ilgili URL’leri kendi yapınıza göre güncelleyin.

## Proje Nedir?

Bu proje, yazılım depolarını (repo) yapısal olarak indeksleyip bir bilgi grafına dönüştüren yüksek performanslı bir MCP sunucusudur.
AI coding agent’ların kod tabanında çok daha hızlı ve düşük token maliyetli gezinmesini sağlar.

## Öne Çıkanlar

- Çok hızlı indeksleme ve düşük gecikmeli sorgu
- Tree-sitter tabanlı çoklu dil desteği
- Yapısal arama, çağrı zinciri (trace), mimari özet araçları
- Yerel çalışma: kodunuz makineden çıkmadan analiz
- Tek binary dağıtım, kolay kurulum

## Kurulum (macOS / Linux)

```bash
curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash
```

UI sürümü için:

```bash
curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash -s -- --ui
```

## Kurulum (Windows PowerShell)

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.ps1 -OutFile install.ps1
Unblock-File .\install.ps1
.\install.ps1
```

## YK Yazılım ile Etkileşim

Bu repoyu kullanan ekipler için önerilen akış:

1. Projeyi kurun ve indeksleyin.
2. İhtiyacınızı veya kullanım senaryonuzu bize iletin.
3. Mimari/performans geliştirme talepleri için teknik görüşme planlayın.

Bağlantılar:

- Demo / talep formu: [ykyazilim.com.tr/iletisim](https://ykyazilim.com.tr/iletisim)
- Kurumsal bilgi: [ykyazilim.com.tr/hakkimizda](https://ykyazilim.com.tr/hakkimizda)

## Lisans

Orijinal proje MIT lisansı ile lisanslanmıştır. Fork’ta da aynı lisans korunmalıdır.

- Lisans metni: [LICENSE](./LICENSE)
- Kaynak proje: [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)
