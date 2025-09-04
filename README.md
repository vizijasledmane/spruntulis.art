# Art Studio — statiska galerijas lapa ar CMS

Šis projekts ir gatavs lai **izvietotu Netlify**. Tas dod:
- Ātru statisku lapu (`index.html`) ar **palielināmām bildēm**.
- **Paroles aizsargātu** satura redaktoru (Decap/Netlify CMS) `/admin/`, lai **bez koda** pievienotu/rediģētu bildes.
- Attēli glabājas `assets/uploads/`, galerijas dati — `gallery.json`.

## Ātrā uzstādīšana (Netlify)
1. Izveido bezmaksas kontu Netlify.
2. **New site → Deploy manually** un **ievelc visu šo mapi** (vai `site.zip`).
3. Kad lapa darbojas, Netlify panelī atver **Identity** → **Enable Identity**.
4. Identity sadaļā **Enable Git Gateway** (poga apakšā).
5. Identity → Users → **Invite user** (savu e‑pastu). Apstiprini e‑pastā.
6. Atver `https://tavsdomens.netlify.app/admin/` → **Log in** → pievieno bildes. Saglabājot, lapa automātiski atjauninās.

> Ja lietosi savu domēnu (piem., no nic.lv), pievieno to Netlify sadaļā **Domains**.

## Kā pievienot bildes
- Adminā atver “Galerija” → “Attēli” → **Add item** → izvēlies “Attēls” un pievieno virsrakstu/aprakstu. **Publish**.
- Bildes tiks ielādētas `assets/uploads/`, un pārlūks tās automātiski parādīs sākumlapas režģī.

## Vietējā testēšana (neobligāti)
Var atvērt `index.html` ar pārlūku. Pilnai CMS darbībai lokāli vajadzētu Git repo un Netlify CLI, bet izvietošanai tas nav nepieciešams.

## Failu struktūra
```
index.html
gallery.json
admin/
  index.html
  config.yml
assets/
  uploads/        ← šeit glabāsies bildes
```

## Saziņas info
- E‑pasts lapā jau iestatīts: **janis_spruntulis@inbox.lv** (rediģē `index.html`, ja vajag mainīt).
