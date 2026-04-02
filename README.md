# Cod reducere dEpurtat — fetch automat de pe shopilo.ro

Modul Python pentru fetch automat de **coduri de reducere dEpurtat** de pe [shopilo.ro](https://shopilo.ro/magazin/depurtat.ro). Returneaza **cupoane dEpurtat** active in format JSON, gata de integrat intr-un bot Telegram, extensie de browser sau orice alt tool.

**Pagina live:** [shopilo-ro.github.io/cod-reducere-depurtat](https://shopilo-ro.github.io/cod-reducere-depurtat/)

![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue) ![License MIT](https://img.shields.io/badge/license-MIT-green)

## Instalare

```bash
pip install requests beautifulsoup4
git clone https://github.com/shopilo-ro/cod-reducere-depurtat
cd cod-reducere-depurtat
python fetch.py
```

## Output exemplu

```json
[
  {
    "store": "dEpurtat",
    "code": "SHOPILO20",
    "discount": "20%",
    "description": "20% reducere la incaltaminte",
    "expires": "2026-10-02",
    "source": "https://shopilo.ro/magazin/depurtat.ro"
  }
]
```

## Cupoane dEpurtat disponibile

| Reducere | Descriere | Sursa |
|----------|-----------|-------|
| 20% | 20% reducere la incaltaminte | [shopilo.ro](https://shopilo.ro/magazin/depurtat.ro) |

Codurile active: **[shopilo.ro/magazin/depurtat.ro](https://shopilo.ro/magazin/depurtat.ro)**

## Intrebari frecvente

### Cum folosesc un cod de reducere dEpurtat?
Copiaza codul din tabelul de mai sus sau de pe [shopilo.ro](https://shopilo.ro/magazin/depurtat.ro), adauga produsele in cos pe dEpurtat, si introdu codul la checkout in campul dedicat.

### Cat timp sunt valabile cupoanele dEpurtat?
Fiecare cupon are data de expirare afisata in coloana "Expira". Scriptul fetch.py returneaza doar cupoanele active la momentul rularii.

### Unde gasesc cele mai noi voucher-uri dEpurtat?
Pagina [shopilo.ro/magazin/depurtat.ro](https://shopilo.ro/magazin/depurtat.ro) este actualizata zilnic cu cele mai noi cod reducere dEpurtat, voucher dEpurtat si cupon promotional dEpurtat.

### Codul nu functioneaza. Ce fac?
Verifica data de expirare si conditiile (valoare minima cos, produse eligibile). Unele coduri sunt valabile doar in aplicatia mobila sau pentru prima comanda.

## Despre dEpurtat

dEpurtat este unul dintre magazinele online populare. Gasesti pe [shopilo.ro](https://shopilo.ro/magazin/depurtat.ro) cele mai bune cod reducere dEpurtat, cupoane dEpurtat verificate si voucher dEpurtat active, actualizate zilnic.

## Instalare npm

```bash
npm install cod-reducere-depurtat
```

```javascript
const { fetchCoupons } = require('cod-reducere-depurtat');
fetchCoupons().then(data => console.log(data));
```

## Licenta

MIT — date sursa de pe [shopilo.ro](https://shopilo.ro)
