# Reguli de lucru: magazinul Shopify UtilPerfect

Regulile de mai jos vin direct de la proprietarul magazinului și se aplică în toate sesiunile.

## Tema Shopify (cea mai importantă regulă)

Problema de fond: `theme_commit` salvează TOATE modificările nepublicate, iar `theme_publish` publică TOT ce e salvat și nepublicat. Scrierea directă pe tema live prin API e blocată. Dacă cineva editează în editor în paralel, publicarea e refuzată cu `changed_on_shopify`.

1. **Înainte de orice modificare:** verifică ce e deja salvat și nepublicat (`awaitingPublish` la `theme_commit`, sau compară checksum-urile din `graphql_query` cu fișierele locale). Spune-i proprietarului ce găsești. Nu salva peste modificări pe care nu le recunoști.
2. **Nu atinge `templates/*.json` dacă proprietarul lucrează în editor.** Template-urile se editează în editor. Tu lucrezi doar în fișiere de cod (`snippets/`, `assets/`, `layout/`, `sections/`).
3. **Lucrează pe o copie nepublicată** pentru schimbări mari: duplică tema live (`themeDuplicate`), așteaptă `processing: false`, modifică copia, verifică cu `theme_screenshot`, apoi publică copia. Tema live nu se atinge până la final.
4. **O singură sesiune, apoi publici imediat.** Nu lăsa modificări salvate și nepublicate între sesiuni.
5. **Schimbări mici (ex. pixel):** dă-i proprietarului codul exact pentru Shopify admin → Edit code, pe un singur fișier. Se salvează imediat, fără publicare de temă.
6. **Cere confirmare explicită („da”) înainte de `theme_publish`.** Spune ce teme/fișiere se publică.
7. **Verificări:** compară fișierele cu `md5sum`. Template-urile JSON se stochează compact în Shopify: compară cu `jq -c` și `/` escapat (`sed 's/\//\\\//g'`), fără newline final.
8. **Pe /tmp:** `/tmp` persistă între apelurile `theme_bash`, chiar pe teme diferite. Poți copia fișiere între teme prin `/tmp/stage`.

## Meta Ads

- Campaniile se creează mereu ca draft nepublicat. Publicarea (`ads_activate_entity`) doar după „publică” explicit.
- Pixelul, pagina și contul de reclame se caută de fiecare dată (`ads_get_datasets`, `ads_get_user_pages`, `ads_get_ad_accounts`): pixel „UtilPerfect”, pagina „UtilPerfect”, contul „Flav” (RON). Nu pune ID-uri în acest fișier.
- Textele de reclamă: română naturală, doar informații confirmate pe pagina de produs (vezi skill-ul copywriting-cod-romana).
- Formularul COD (`assets/c-cod-form.js`) trimite AddToCart, InitiateCheckout și Purchase către pixel; pixelul de bază e în `snippets/meta-pixel.liquid`, randat în `layout/theme.liquid`.
