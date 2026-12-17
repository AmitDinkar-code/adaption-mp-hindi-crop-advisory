# Real-corpus sources

Documents used for the experiment described in [../EVAL_NOTES.md](../EVAL_NOTES.md) as run 5. All are public government or institute publications in Hindi. The experiment failed and nothing from it was released, but the provenance is recorded so the result can be checked or repeated.

14 documents, 79k characters, chunked into 119 rows.

## Madhya Pradesh, Department of Farmer Welfare and Agriculture Development

- Crop capsule, wheat: https://mpkrishi.mp.gov.in/hindisite_new/krishi_capsules_wheat_New.aspx
- Crop capsule, soybean: https://mpkrishi.mp.gov.in/hindisite_New/krishi_capsules_soyabean_New.aspx
- Crop capsule, gram: https://mpkrishi.mp.gov.in/Englishsite_New/krishi_capsules_Chana_New.aspx
- IPM package, wheat (rabi): https://mpkrishi.mp.gov.in/hindisite_New/krishi_pranaliya_rabi_gehu_ipm.aspx
- IPM package, soybean (kharif): https://mpkrishi.mp.gov.in/hindisite_new/krishi_pranaliya_kharif_soyabean_ipm.aspx
- IPM package, mustard (rabi): https://mpkrishi.mp.gov.in/hindisite_new/krishi_pranaliya_rabi_sarso_ipm.aspx
- IPM package, gram (rabi): https://mpkrishi.mp.gov.in/hindisite_New/krishi_pranaliya_rabi_chana_ipm.aspx
- Recommendations, gram: https://mpkrishi.mp.gov.in/hindisite_New/krishi_pranaliya_rabi_chana_sujhav.aspx
- IPM package, irrigated paddy (kharif): https://mpkrishi.mp.gov.in/hindisite_New/krishi_pranaliya_kharif_sinchit_dhan_ipm.aspx
- Nutrient management, rainfed lowland paddy: https://mpkrishi.mp.gov.in/hindisite_new/krishi_pranaliya_kharif_asinchit_loland_dhan_urwarak.aspx
- Seed treatment: https://mpkrishi.mp.gov.in/hindisite_new/beez_upchar.aspx
- Monthly advisory for rabi crops, January: https://mpkrishi.mp.gov.in/hindisite_New/pdfs/Krishi_salah_Jan.pdf
- Climate-zone kharif advisories index: https://mpkrishi.mp.gov.in/Englishsite_New/advisory.aspx

## ICAR institutes

- ICAR-CRRI, Hindi advisory, March 2026: https://icar-crri.in/wp-content/uploads/2026/06/AAS_March_2026_I_Hindi.pdf
- ICAR-ISRI, insect pests extension bulletin (Hindi): https://isri.res.in/iisr/download/publications/extensionbulletin/Insectpests-hindi.pdf
- ICAR-NSRI, Hindi extension bulletins index: https://icar-nsri.res.in/newwebsitehindi/extensionbullet.html

## One source that could not be used

ICAR's Kharif Agro-Advisory 2025 (regional languages edition), https://icar.org.in/sites/default/files/Circulars/ICAR-Kharif-Agro-Advisories-for-Farmers-2025__multi-language.pdf, contains a Hindi edition but sets it in a legacy non-Unicode font. Extracted text comes out as glyph-shifted gibberish, so it was left out rather than seeded into the corpus as noise.
