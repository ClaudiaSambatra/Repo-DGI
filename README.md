# MR Tsimba

Le fichier `MR Tsimba.zip` (4,2 Go) dépasse la limite de 100 Mo par fichier de GitHub.
Il est donc découpé en 42 morceaux de 95 Mo dans le dossier `parties/`.

## Reconstituer le zip

Télécharger tout le dépôt (bouton **Code → Download ZIP**, ou `git clone`), puis :

**Linux / macOS**

```bash
cat parties/MR_Tsimba.zip.part* > "MR Tsimba.zip"
sha256sum -c empreinte_originale.txt
```

La dernière commande doit afficher `MR Tsimba.zip: OK`.

**Windows (invite de commandes)**

```bat
copy /b parties\MR_Tsimba.zip.part* "MR Tsimba.zip"
certutil -hashfile "MR Tsimba.zip" SHA256
```

L'empreinte affichée doit être :
`703ced652829069f0be433e04d57e984863c94273457c64a2184ed6b892adc04`
