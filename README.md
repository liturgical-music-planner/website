# Site de LMP

![LMP, Liturgical Music Planner](social-preview-og.png)

Sources du site https://www.liturgicalmusicplanner.org, qui présente LMP (*Liturgical Music Planner*), application web libre pour organiser la musique liturgique.

Le code de l'application est dans le dépôt [lmp](https://github.com/liturgical-music-planner/lmp), la documentation dans [docs](https://github.com/liturgical-music-planner/docs).

## Consulter en local

Le site est statique (HTML et CSS), sans dépendance ni étape de construction. Depuis la racine du dépôt :

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Ouvrez ensuite http://127.0.0.1:8000. Les icônes utilisent des chemins absolus : elles ne s'affichent pas si `index.html` est ouvert directement.

## Organisation

| Chemin | Contenu |
| --- | --- |
| `index.html`, `style.css` | La page et sa mise en forme |
| `img/` | Captures d'écran de l'application |
| `polices/` | Polices hébergées avec le site, et leurs licences |
| `icones/`, `favicon.*`, `apple-touch-icon.png`, `site.webmanifest` | Icônes |
| `social-preview-og.png` | Image d'aperçu pour le partage de liens |
| `robots.txt`, `robots-ouvert.txt`, `sitemap.xml` | Moteurs de recherche |

## Contribuer

- Modifiez les fichiers, vérifiez le rendu sur ordinateur et sur téléphone, puis proposez une *pull request*.
- Le site ne charge rien depuis un service tiers (polices, scripts, mesure d'audience). Les contributions doivent respecter cette règle.
- Les captures d'écran ne doivent montrer que des données inventées, jamais celles d'une vraie paroisse ou de vraies personnes.
- Donnez à chaque image un texte alternatif (`alt`).

## Licence

Le site est sous licence [GNU AGPL, version 3](LICENSE).

Les polices restent sous leur propre licence, la SIL Open Font License 1.1 :

- [Inter](polices/inter-OFL.txt)
- [EB Garamond](polices/eb-garamond-OFL.txt)
- [JetBrains Mono](polices/jetbrains-mono-OFL.txt)
