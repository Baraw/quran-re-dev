# Exemples de code

Courts, sans dépendance, à adapter. Ils valident la référence (sourate 1-114, verset ≥ 1, fin ≥ début) et renvoient `null`
si elle est invalide. Pour refuser aussi un verset au-delà de la fin de la sourate, utilisez le nombre de versets de chaque
sourate (index 1 = Al-Fâtiha) :

```js
const NB_VERSETS = [0, 7, 286, 200, 176, 120, 165, 206, 75, 129, 109, 123, 111, 43, 52, 99, 128, 111, 110, 98, 135, 112, 78, 118, 64, 77, 227, 93, 88, 69, 60, 34, 30, 73, 54, 45, 83, 182, 88, 75, 85, 54, 53, 89, 59, 37, 35, 38, 29, 18, 45, 60, 49, 62, 55, 78, 96, 29, 22, 24, 13, 14, 11, 11, 18, 12, 12, 30, 52, 52, 44, 28, 28, 20, 56, 40, 31, 50, 40, 46, 42, 29, 19, 36, 25, 22, 17, 19, 26, 30, 20, 15, 21, 11, 8, 8, 19, 5, 8, 8, 11, 11, 8, 3, 9, 5, 4, 7, 3, 6, 3, 5, 4, 5, 6];
```

## JavaScript (navigateur ou Node)

```js
// Quran.re : verset, ou plage (fin) ; options d'écoute facultatives.
function lienQuranRe({ sourate, verset, fin, moushaf, audio, rv, rs, sp, rec } = {}) {
  if (!Number.isInteger(sourate) || sourate < 1 || sourate > 114) return null;
  if (verset != null && (!Number.isInteger(verset) || verset < 1)) return null;
  const q = new URLSearchParams();
  if (moushaf) q.set('m', moushaf);
  if (fin != null) {
    if (verset == null || !Number.isInteger(fin) || fin < verset) return null;
    q.set('plage', `${sourate}:${verset}-${fin}`);
  } else {
    q.set('sourate', String(sourate));
    if (verset != null) q.set('verset', String(verset));
  }
  if (audio) q.set('audio', '1');
  if (Number.isInteger(rv) && rv >= 0 && rv <= 10) q.set('rv', String(rv));
  if (rs === 'infinity' || (Number.isInteger(rs) && rs >= 0 && rs <= 10)) q.set('rs', String(rs));
  if (typeof sp === 'number' && sp >= 0.5 && sp <= 2) q.set('sp', String(sp));
  if (rec && /^[A-Za-z][A-Za-z0-9._@:-]{0,79}$/.test(rec)) q.set('rec', rec);
  return 'https://quran.re/?' + q.toString();
}

// Quran.re Tadabbur : tout dans le fragment.
function lienTadabbur({ sourate, verset = 1, fin } = {}) {
  if (!Number.isInteger(sourate) || sourate < 1 || sourate > 114 || !Number.isInteger(verset) || verset < 1) return null;
  if (fin != null && (!Number.isInteger(fin) || fin < verset)) return null;
  return `https://tadabbur.re/#s${sourate}v${verset}` + (fin != null ? `-${fin}` : '');
}

lienQuranRe({ sourate: 2, verset: 255 });                          // https://quran.re/?sourate=2&verset=255
lienQuranRe({ sourate: 78, verset: 1, fin: 16, audio: true, rv: 3 }); // https://quran.re/?plage=78%3A1-16&audio=1&rv=3
lienTadabbur({ sourate: 2, verset: 255 });                         // https://tadabbur.re/#s2v255
```

`URLSearchParams` encode `:` en `%3A` : les deux formes sont lues.

## Lire un lien collé (JavaScript)

Retrouve le passage d'un lien Quran.re, Tadabbur ou `quran.re/ouvrir` collé par quelqu'un (premier bloc d'une plage).

```js
function lireLien(texte) {
  let u;
  try { u = new URL(String(texte).trim()); } catch { return null; }
  const hote = u.hostname.replace(/^www\./, '');
  const ok = (s, v, fin) => (s >= 1 && s <= 114 && v >= 1 && (fin == null || fin >= v))
    ? { sourate: s, verset: v, fin: fin == null ? null : fin } : null;
  if (hote === 'tadabbur.re') {
    const m = /^#s(\d+)(?:v(\d+)(?:-(\d+)|w\d+)?)?(?:&|$)/i.exec(u.hash);
    return m ? ok(+m[1], m[2] ? +m[2] : 1, m[3] ? +m[3] : null) : null;
  }
  if (hote !== 'quran.re') return null;
  const q = u.searchParams;
  const lire = (...noms) => { for (const n of noms) if (q.get(n) != null) return q.get(n); return null; };
  if (u.pathname.startsWith('/ouvrir')) {
    const s = lire('s');
    return s == null ? null : ok(+s, +(lire('v') ?? 1), lire('fin') == null ? null : +lire('fin'));
  }
  const plage = lire('plage', 'range', 'intervalle');
  if (plage) {
    const m = /^(\d+):(\d+)(?:@\d+)?(?:-(?:(\d+):)?(\d+))?/.exec(plage);
    if (m) {
      const s = +m[1], v = +m[2], memeSourate = !m[3] || +m[3] === s;
      return ok(s, v, memeSourate && m[4] ? +m[4] : null);
    }
  }
  const s = lire('sourate', 's', 'surah', 'sourat');
  return s == null ? null : ok(+s, +(lire('verset', 'v', 'ayah', 'aya') ?? 1), null);
}

lireLien('https://quran.re/?plage=2:255-257');   // { sourate: 2, verset: 255, fin: 257 }
lireLien('https://tadabbur.re/#s36v1&rv=3');     // { sourate: 36, verset: 1, fin: null }
```

## Kotlin (Android)

```kotlin
import android.content.Intent
import android.net.Uri

fun lienQuranRe(sourate: Int, verset: Int? = null, fin: Int? = null): Uri? {
    if (sourate !in 1..114 || (verset != null && verset < 1)) return null
    val b = Uri.parse("https://quran.re/").buildUpon()
    if (fin != null) {
        if (verset == null || fin < verset) return null
        b.appendQueryParameter("plage", "$sourate:$verset-$fin")
    } else {
        b.appendQueryParameter("sourate", sourate.toString())
        verset?.let { b.appendQueryParameter("verset", it.toString()) }
    }
    return b.build()
}

fun lienTadabbur(sourate: Int, verset: Int = 1): Uri? =
    if (sourate in 1..114 && verset >= 1) Uri.parse("https://tadabbur.re/#s${sourate}v$verset") else null

// Dans une Activity : le système ouvre l'application Quran.re si elle est installée, sinon le navigateur.
lienQuranRe(2, 255)?.let { startActivity(Intent(Intent.ACTION_VIEW, it)) }
```

## Swift (iOS)

```swift
import UIKit

func lienQuranRe(sourate: Int, verset: Int? = nil, fin: Int? = nil) -> URL? {
    guard (1...114).contains(sourate), verset.map({ $0 >= 1 }) ?? true else { return nil }
    var c = URLComponents(string: "https://quran.re/")!
    if let f = fin {
        guard let v = verset, f >= v else { return nil }
        c.queryItems = [URLQueryItem(name: "plage", value: "\(sourate):\(v)-\(f)")]
    } else {
        c.queryItems = [URLQueryItem(name: "sourate", value: String(sourate))]
            + (verset.map { [URLQueryItem(name: "verset", value: String($0))] } ?? [])
    }
    return c.url
}

func lienTadabbur(sourate: Int, verset: Int = 1) -> URL? {
    guard (1...114).contains(sourate), verset >= 1 else { return nil }
    return URL(string: "https://tadabbur.re/#s\(sourate)v\(verset)")
}

// Ouvre l'application Quran.re si elle est installée (lien universel), sinon Safari.
if let url = lienQuranRe(sourate: 2, verset: 255) { UIApplication.shared.open(url) }
```

## HTML

```html
<a href="https://quran.re/?sourate=2&amp;verset=255" target="_blank" rel="noopener">Âyat al-Koursî</a>
<a href="https://tadabbur.re/#s2v255&amp;d=dialogVerset&amp;t=dialogTafsir" target="_blank" rel="noopener">Tafsir</a>
```
