# Exemples d'utilisation

## 1. Température selon la valeur

```js
function getTempClass(temp) {
  if (temp <= 5)  return 'cold';
  if (temp <= 15) return 'cool';
  if (temp <= 22) return 'mild';
  if (temp <= 28) return 'warm';
  if (temp <= 35) return 'hot';
  return 'extreme';
}

// Usage
const el = document.querySelector('.temperature');
el.classList.add(getTempClass(currentTemp));
```

## 2. Changer le background selon la météo + heure

```js
function updateBackground(condition, isDay) {
  document.body.className = ''; // reset

  if (condition.includes('rain') || condition.includes('drizzle')) {
    document.body.classList.add('rainy');
  } else if (condition.includes('thunder') || condition.includes('storm')) {
    document.body.classList.add('stormy');
  } else if (!isDay) {
    document.body.classList.add('clear-night');
  } else if (condition.includes('clear') || condition.includes('sun')) {
    document.body.classList.add('sunny-day');
  } else if (/* heure entre 18h et 20h */) {
    document.body.classList.add('sunset');
  }
}
```

## 3. Carte météo basique

```html
<div class="card">
  <div class="temperature warm">24°</div>
  <div class="text-secondary">Feels like 26°</div>
  <div class="sun">UV 7 · SPF recommandé</div>
</div>
```

## Conseils

- Garde toujours la majorité de l'interface en neutre.
- N'utilise les couleurs vives que pour l'information (température, alerte, UV).
- Les transitions (0.6s - 0.8s) rendent le changement de background très agréable.