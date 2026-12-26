# TCA PRC-152 : analyse critique d'une réplique radio

Fiche en français sur la réplique TCA de la radio Harris AN/PRC-152 :
caractéristiques, corrections, cadre légal français et usages.

> Information générale arrêtée au 26 décembre 2026. Ce n'est pas un avis
> juridique.

## Sommaire

- [Identification](#identification)
- [Radio d'origine](#radio-dorigine)
- [Puissance d'émission](#puissance-démission)
- [Alimentation](#alimentation)
- [Accessoires](#accessoires)
- [Cadre légal en France](#cadre-légal-en-france)
- [Idées d'utilisation](#idées-dutilisation)
- [Limites de cette fiche](#limites-de-cette-fiche)
- [Sources](#sources)

## Identification

La TCA PRC-152 est une réplique fonctionnelle, destinée notamment à
l'airsoft. Ce n'est pas la radio militaire Harris. Elle émet réellement :
ce n'est pas un jouet.

## Radio d'origine

Valeurs reprises de la documentation L3Harris, non revérifiées.

| Caractéristique | Valeur |
| --- | --- |
| Couverture | 30-512 MHz (option haute bande) |
| Puissance | 250 mW à 5 W, 10 W en SATCOM |
| Chiffrement | Type 1 |

Voir la [fiche technique L3Harris][harris].

## Puissance d'émission

Un [test de 2017][test] indique « 8MW » annoncés et « 5MW » réels. Il faut
très probablement lire **8 W et 5 W** : « MW » désigne des mégawatts, et
« 5 mW » serait mille fois trop faible.

Un utilisateur de la [TCA PRC-152A][forum] annonce 9 W en VHF et 6 W en UHF,
sans préciser sa méthode de mesure. La puissance dépend de la version et de
la batterie.

## Alimentation

- La version testée en 2017 utilise quatre accumulateurs 18650, pour 7,4 V.
- Des versions récentes sont annoncées autour de 12 V.
- Vérifiez la tension de votre version avant tout branchement.

## Accessoires

- Antennes souples ou antenne lame pliante.
- Boîtier de batterie et chargeur.
- Casque, combiné, micro et PTT à 6 broches.
- Clavier-afficheur déporté (KDU) ou GPS, selon la version.

La compatibilité varie d'une version à l'autre.

## Cadre légal en France

### PMR446

- La limite retenue ici est de 500 mW PAR. Le [projet de décision Arcep][arcep]
  de 2026 maintient cette valeur.
- L'[évolution européenne vers 1 W][cept] ne s'applique pas automatiquement
  en France.
- L'[antenne doit être intégrée][ref66]. La PRC-152 n'est donc pas un PMR446,
  même à puissance réduite.

### Service radioamateur

- Un [certificat d'opérateur][anfr] et un indicatif sont nécessaires.
- L'émission est limitée aux bandes attribuées aux amateurs, par exemple
  144-146 MHz et 430-440 MHz.
- La licence ne garantit pas la propreté du signal : mesurez les émissions
  parasites avant tout trafic.

## Idées d'utilisation

- Accessoire de film, reconstitution ou airsoft, radio éteinte.
- Communication sur le terrain avec un vrai PMR446 en complément.
- Essai d'accessoires à 6 broches, sans émettre.
- Avec une licence : trafic FM sur les bandes amateur, après mesure.
- Analyse des harmoniques au SDR, sur charge fictive avec atténuateur, par un
  opérateur licencié.

> **Attention :** ne branchez jamais la sortie de la radio directement sur un
> récepteur SDR.

## Limites de cette fiche

- Aucune mesure n'a été faite par l'auteur de ce dépôt.
- Les prix ne sont pas indiqués, faute de vérification.
- La conformité CE/RED de la réplique n'est pas établie.
- L'adresse du test de 2017 peut renvoyer vers un domaine à vendre.

## Sources

- [Fiche technique L3Harris AN/PRC-152][harris]
- [Test Mundo Airsofter (2017)][test]
- [Discussion RadioReference][forum]
- [Projet de décision Arcep (2026)][arcep]
- [PMR446 et le passage à 1 W][cept]
- [PMR446 et antenne intégrée (REF 66)][ref66]
- [Certificats radioamateurs (ANFR)][anfr]

[harris]: https://tcpremier.l3harris.com/pdf/datasheets/AN-PRC-152.pdf
[test]: https://mundoairsofter.com/en/2017/04/review-tca-prc-152/
[forum]: https://forums.radioreference.com/threads/tca-prc-152a-forums-user-groups.428131/page-7
[arcep]: https://www.arcep.fr/uploads/tx_gspublication/consultation-projdec-condition-utilisation-frequences-dispositifs-courte-portee-sept2026.pdf
[cept]: https://www.radio-collectif.fr/pmr446-a-1-w-leurope-accelere/
[ref66]: https://www.ref66.fr/2026/09/06/radio-a-la-chasse-une-nouvelle-liberte-mais-pas-sans-regles/
[anfr]: https://www.anfr.fr/gerer/radioamateurs/les-certificats

## Licence

Texte de ce dépôt sous licence [CC BY 4.0](LICENSE), par valorisa.
Les contenus des sources citées restent à leurs auteurs.
