# HelloWorld iOS — buildé sans Mac, installé via SideStore

App SwiftUI minimale dont le seul but est de valider la chaîne :
**build cloud (sans Mac) → `.ipa` non signé → SideStore → iPhone → refresh on-device.**

## Comment ça marche

- Le projet Xcode n'est pas commité : il est généré à la volée par [XcodeGen](https://github.com/yonaskolb/XcodeGen) à partir de `project.yml`.
- Un workflow GitHub Actions (`.github/workflows/build.yml`) compile l'app sur un runner macOS **sans signature** et produit un `.ipa` non signé en artifact.
- SideStore signe ce `.ipa` sur l'iPhone avec un Apple ID gratuit et le rafraîchit tout seul tous les 7 jours.

## Récupérer l'IPA

1. Onglet **Actions** du repo → run le plus récent → section **Artifacts** → `HelloWorld-ipa`.
2. Décompresse le zip → tu obtiens `HelloWorld.ipa`.
3. Installe-le via SideStore.
