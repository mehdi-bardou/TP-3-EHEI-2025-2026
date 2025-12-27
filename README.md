- Création d’un `ProductController`
- Définition d’une route pour afficher la page produit
- Gestion de la soumission du formulaire

---

### 2️ Création du Form Type
- Création d’un `ProductType`
- Champs implémentés :
  - `quantity` (NumberType)
  - `color` (ChoiceType)
- Validation des données (min, max, valeurs autorisées)

---

### 3️ Intégration Twig
- Transformation du HTML statique en template Twig
- Utilisation de :
  - `form_start()`
  - `form_widget()`
  - `form_end()`
- Héritage du layout via `base.html.twig`

---

### 4️ Design avec Bootstrap
- Import de Bootstrap 5.3 via CDN
- Mise en page responsive avec `container`, `row`, `col-md-*`
- Stylisation du formulaire et du bouton

---

## 5 Résultat final
- Page produit fonctionnelle
- Formulaire Symfony entièrement dynamique
- Code propre, structuré et réutilisable
- Séparation claire entre logique métier et affichage

