# TRACE — Federated Department Agents

Hakaton prototipi (Sənaye 4.0 Hakatonu 2026). Bir sual bütün departamentlərə gedir, məlumat yerindən tərpənmir, cavab sübutla qayıdır.

## İşə salmaq
```
python -m http.server 8765 --directory trace-app
```
Sonra brauzerdə http://localhost:8765 açın. Server lazımdır, çünki data `fetch()` ilə yüklənir.

## Sintetik data harada?
Bütün data uydurmadır və `data/` qovluğundadır. Hər departament ayrıca fayldır, yəni ayrıca bazadır:

| İş sahəsi | Fayl | Baza | Məxfi sütunlar |
|---|---|---|---|
| Zavod | data/factory/production.json | prod_db | operator_ids |
| Zavod | data/factory/energy.json | energy_db | — |
| Zavod | data/factory/maintenance.json | maint_db | technician |
| Zavod | data/factory/procurement.json | supply_db | unit_price_azn |
| Zavod | data/factory/quality.json | quality_db | — |
| Zavod | data/factory/finance.json | fin_db | payroll_total_azn |
| Zavod | data/factory/legal.json | legal_db | lawyer_fee_azn |
| Nazirlik | data/ministry/investment.json | invest_db | contact_person |
| Nazirlik | data/ministry/tax.json | tax_db | tin, revenue_azn |
| Nazirlik | data/ministry/monitoring.json | monitor_db | inspector |
| Nazirlik | data/ministry/legal.json | legal_db | internal_comment |
| Nazirlik | data/ministry/finance.json | fin_db | bank_account |
| Nazirlik | data/ministry/digital.json | digital_db | contractor_rate_azn |

`projects.json` hər iş sahəsində layihə kartlarını (departament üzrə status və iş axışı) saxlayır.

Həcm (sətir): Zavod — prod_db 58, energy_db 133, maint_db 46 (o cümlədən 23 sərbəst mətnli növbə qeydi `shift_notes`), supply_db 18, quality_db 8, fin_db 4, legal_db 3. Nazirlik — invest_db 20 şirkət, tax_db 21, monitor_db 35 (o cümlədən 16 müfəttiş qeydi `act_notes`), fin_db 3, legal_db 2, digital_db 2. Noyabr tarixçəsi generatorla (sabit toxum, `_gen: true` işarəli sətirlər) yaradılıb; əsas ssenari sətirləri dəyişməyib.

## Necə işləyir
- **Agent gateway** (`agentRead`): hər departamentin bazasını yalnız oxuyur, məxfi sütunları `MƏXFİ` ilə əvəz edir.
- **Mühərrik**: zavod hadisəsi (eyni anda dayanan xətlər → ortaq hava mənbəyi → şeh nöqtəsi → gecikən təmir → gecikən sifariş), xərc düsturu, nazirlik öhdəlik yoxlaması (reyestr × vergi × monitorinq), layihə statusu, son tarixlər, risklər, açar söz axtarışı.
- **Rəqəmləri LLM yox, kod hesablayır.** Hər cavab sətir səviyyəsində mənbəyə bağlıdır.
- **OCR**: Tesseract.js (aze + eng) brauzerdə işləyir, API açarı tələb etmir. Sahələr çıxarılır, insan təsdiqləyir, sənəd departament bazasına yazılır (brauzerin localStorage-ində).
- **Vektor axtarışı (hibrid RAG)**: agent gateway-in çıxışı (məxfi sahələr artıq gizlədilib) və OCR sənədləri indekslənir. Lokal TF-IDF (söz + simvol 3-qramı, kosinus oxşarlığı), açar söz uyğunluğu ilə birləşdirilir (0,65 vektor + 0,35 söz). OpenAI açarı varsa `text-embedding-3-small` embedding-ləri istifadə olunur və yaddaşda keşlənir; xəta olsa TF-IDF-ə qayıdır.
- **Cavab keşi**: açar = iş sahəsi + data versiyası + AI rejimi + normallaşdırılmış sual. Skan sənəd təsdiqlənəndə və ya silinəndə data versiyası artır, keş avtomatik silinir. Ekranda "keşdən · 0 ms" və ya "hesablandı · N ms" görünür; "Keşi təmizlə" düyməsi var. OpenAI izahı da keşlənir.
- **Keyfiyyət yoxlaması** (naviqasiyada "Keyfiyyət"): hər iş sahəsi üçün 10 qızıl sual, gözlənilən mənbə sətirləri ilə. Test mənbə dəqiqliyini (məs. 10/10), rəqəmin dəyişmədiyini, "tapılmadı" davranışını və cavab müddətini göstərir.
- **AI (könüllü): OpenAI.** Yuxarı paneldəki "AI" düyməsindən açar, cavab modeli və embedding modeli daxil edilir. Açar yalnız istifadəçinin brauzerində (localStorage) saxlanır, kodda yoxdur. "Bağlantını yoxla" düyməsi 1 sətirlik test sorğusu göndərir.
  - **Modellər:** cavab üçün `gpt-5-mini` (sürətli, ucuz, Azərbaycan dilində yaxşı), embedding üçün `text-embedding-3-small`. Ehtiyat: `gpt-4.1-mini`. Sorğu: `/v1/chat/completions` (`max_completion_tokens`, temperatur göndərilmir; köhnə modellər üçün avtomatik `max_tokens`-ə keçir) və `/v1/embeddings` (100-lük paketlərlə, yaddaşda keşlənir).
  - Model yalnız tapılan mənbələr və deterministik faktlar əsasında 3–5 cümləlik izah yazır, hər iddiaya `[db#sətir]` istinadı qoyur. Xəta, 20 s vaxt aşımı və ya boş cavab olsa, lokal cavab qalır və səbəb göstərilir. Embedding xətası olsa, vektor axtarışı TF-IDF-ə qayıdır.

## İnterfeys
NemoAqua tətbiqinin forması: yapışqan üst panel (loqo, Zavod/Nazirlik keçidi, AI statusu), altında xətli bölmə naviqasiyası (Layihə 360 · Sual ver · Kağız sənəd · Bazalar · Keyfiyyət, nişanlarla), mərkəzləşmiş məzmun, sərhədli kartlar və sıralı siyahılar. Rənglər və şriftlər TRACE-in öz dilidir. Avtomatik demo yazısı üçün `window.TRACE = {switchTab, ask, setWS, openFlow, selectProject}` və `data-nav` / `data-ws` / `data-lane` atributları var.

Demo tarixi sabitdir: 02.12.2026.
