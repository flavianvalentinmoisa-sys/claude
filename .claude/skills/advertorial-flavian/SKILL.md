---
name: advertorial-flavian
description: Folosește ori de câte ori Flavian cere un advertorial, listicle, preland, pagină „X motive” sau pagină de pre-vânzare pentru orice produs. Construiește pagina pe structura fixă „X motive” (bară cu cronometru, hero cu înainte/după, motive cu imagine stânga și text dreapta, cutie cu stoc limitat, bloc mare de produs, footer), mereu în culorile și fontul UtilPerfect.
---

# Advertorial în stilul lui Flavian

Flavian vrea ca **orice** advertorial să arate la fel: structura de mai jos, **mereu în culorile UtilPerfect**, oricare ar fi produsul. Exemplul complet, gata de copiat, e în `assets/exemplu-nightlegs.html`. Pornește mereu de la el, schimbă doar conținutul și păstrează CSS-ul.

## Culori și font (nu le schimba, nu folosi culorile produsului)

| Token | Hex | Unde |
|---|---|---|
| `--green` | `#5E7B4E` | „Util” din logo, stelele de rating, bife |
| `--green-d` | `#3F5636` | footer, eticheta „Înainte” |
| `--clay` | `#C8664A` | „Perfect” din logo, hover pe butoane |
| `--clay-d` | `#A9502F` | bara de sus, toate butoanele, cutia de stoc, cuvintele evidențiate din titlu (contrast bun cu text alb) |
| `--blush` | `#F0D3C7` | gradientul din hero și din blocul de produs, sublinierea logo-ului |
| `--cream` | `#FAF6EF` | fundaluri secundare |
| `--ink` | `#1F2A1B` | titluri, text bold, butonul închis din header |

Font: **Nunito** (900 pentru titluri, 800 pentru subtitluri și butoane, 400 pentru text). Logo: wordmark „Util” verde cu subliniere roz-pal + „Perfect” cărămiziu.

## Structura, de sus în jos

1. **Bara de sus** (`--clay-d`): „Oferta de azi ⚡” + o linie mică (plata la livrare, retur), și cronometru Ore:Min:Sec.
2. **Header alb**: logo UtilPerfect stânga, buton-pastilă închis dreapta „Vezi oferta de azi”.
3. **Hero** pe gradient roz-pal → alb: titlu mare „X motive pentru care…” (Nunito 900, o parte în `--clay-d`), 2–3 rânduri de dek, rând de rating cu stele verzi pătrate. În dreapta: un card alb cu colaj **Înainte / După** (2 imagini sau video-uri) și o etichetă dedesubt. Pe mobil colajul vine sub text.
4. **Motivele** (de preferat 5–7): fiecare are **imagine pătrată în stânga**, **text în dreapta** (pe mobil imaginea sus). Textul: „Motivul N. Titlu”, 2 paragrafe scurte, o **frază bold cu ideea-cheie**, opțional un citat de client, apoi butonul mic-pastilă **„Vezi oferta de azi →”**. Imaginea e mereu în stânga, nu alternează.
5. **Cutia cu stoc limitat** (`--clay-d`): „Stoc limitat · oferta de azi expiră în” + același cronometru, mare. Sub ea: linia de ofertă bold, o linie mică cu prețul și plata la livrare, butonul mare-pastilă, bifa cu returul.
6. **Blocul mare de produs**: gradient crem → roz-pal, titlu UPPERCASE pe două rânduri (al doilea rând în `--clay-d`), poza mare a produsului și o etichetă înclinată cu oferta peste ea.
7. **Footer** verde închis: logo inversat, disclaimer, ©.

## Reguli

- **Cronometrul repornește la fiecare vizită** de la 04:59:59 (fără stocare). Ambele cronometre folosesc clasa `.js-timer`. Când ajunge la 0, repornește.
- Toate butoanele au clasa `js-cta`. Linkul paginii de produs se pune **o singură dată**, în `PRODUCT_URL` din scriptul de la final.
- Textul butoanelor mici: „Vezi oferta de azi →”, dacă Flavian nu cere altceva.
- Copy-ul: scrie-l cu skill-ul `copywriting-cod-romana` sau `copywriting-pagini-produs-ro` dacă există. Nu inventa cifre, studii, premii („#1”, „premiat”) sau recenzii. Folosește doar ce dă Flavian sau ce e pe site-ul produsului. Recenziile traduse se marchează în disclaimer.
- Prețul tăiat se calculează doar din prețuri reale (ex. 2 × 149 = 298 lei).
- Imaginile: folosește URL-urile reale ale produsului (CDN Shopify, video de pe site). Imaginile proprii pot fi încorporate ca `data:` URI.
- Pagina trebuie să meargă la 390px fără derulare pe orizontală. **Atenție**: când pui `.wrap` pe aceeași secțiune cu altă clasă, nu folosi `padding:` prescurtat (strică marginile laterale); folosește `padding-top` / `padding-bottom`.
- Verifică cu Playwright la 390px și 1280px înainte să predai.
- Fișierul final: `preview/advertorial-<produs>.html` în repo.
