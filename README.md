# CSE 341 TA Workspace

Concepts of Programming Languages (Gebze Technical University) — TA çalışma klasörü. Her dönemin verisi `<yıl>-<dönem>/` altında, araçlar `tools/` altında (yıl-bağımsız).

## Hızlı başlangıç

Tipik bir quiz işlemek için (10. quiz örneği):

```
/new-quiz Quiz10              # klasörü oluştur
# source.pdf'yi 2026-spring/quizzes/Quiz10/ altına elle koy
# rubric.md'yi düzenle
/split-quiz Quiz10            # OCR + öğrenci başına PDF böl (5-20 dk)
/export-ready Quiz10          # Claude-ready JPEG paketle
# Claude'a 2026-spring/quizzes/Quiz10/ready/ klasörünü yükle, GRADING_PROMPT.md'yi prompt olarak ver
```

Midterm için aynı pattern: `/new-midterm Midterm2` → `source-N.pdf` yerleştir → `/split-midterm Midterm2` (60-70 dk, arka planda).

Proje için: `/new-project` → handout'u yerleştir → submissionları topla.

## Klasör yapısı

```
2026-spring/
├── quizzes/Quiz1/, Quiz2/, ...   # 14 quize kadar
├── midterms/Midterm1/, ...        # 2 midterme kadar
├── project/                       # 1 dönemde 1 proje
├── attendance/                    # öğrenci listesi + sınıf dağıtımı
├── _review/                       # OCR anomalileri (manuel inceleme)
├── _archive/                      # eski zipler, notlar
└── logs/                          # CSV ve log dosyaları
```

Yeni döneme geçince: kök altında `2026-fall/`, `2027-spring/` gibi yeni klasör aç; `tools/` ve `templates/` aynı kalır.

## Slash komut özeti

| Komut | Açıklama |
|-------|----------|
| `/new-quiz QuizN` | Quiz klasörü oluştur |
| `/new-midterm MidtermN` | Midterm klasörü oluştur |
| `/new-project` | Proje klasörü oluştur |
| `/split-quiz QuizN` | Quizi öğrenci başına böl |
| `/split-midterm MidtermN` | Midtermi öğrenci başına böl |
| `/export-ready <X>` | Split PDF'leri Claude-ready JPEG'lere çevir |

Detaylı mimari ve workflow için: [CLAUDE.md](CLAUDE.md).

## Dependencies

`.venv/` Python 3.11 kurulu: pymupdf 1.27, easyocr, numpy, Pillow, torch. Yeniden kurmak gerekirse:

```powershell
& "c:\path\to\.venv\Scripts\python.exe" -m pip install pymupdf easyocr numpy pillow
```
