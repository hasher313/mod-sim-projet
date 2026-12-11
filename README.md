# Projet de simulation INFO-F305 (2026–2027)

Stratégies de suivi de véhicules sur circuit fermé : débit, sécurité, confort et stabilité.

## Fichiers principaux
- `circuit_template.py` : géométrie du circuit, fonction `gaps`, loi de référence `acceleration` et pas de simulation `step`.
- `Template.ipynb` : implémentation des stratégies, scénarios S1/S2/S3, figures du rapport et animation S3.
- `resultats/` : cache JSON des balayages S2 (20 graines, N ∈ [10, 139]).
- `figures/` : figures générées par `Template.ipynb` et utilisées dans `report.tex`.
- `report.tex` / `report.pdf` : rapport scientifique (4 pages).
- `animation_s3.gif` : animation comparative du scénario S3.

## Exécution
```bash
pip install -r requirements.txt
jupyter notebook Template.ipynb
```
Exécuter toutes les cellules dans l'ordre pour reproduire les tableaux, les figures (`figures/`) et `animation_s3.gif`.
