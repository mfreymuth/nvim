# Aide-mémoire Neovim (`<leader>?` pour ouvrir, `:q` pour fermer)

`<leader>` = Espace. `<leader>sk` cherche parmi tous les raccourcis.

## Mises à jour

| Commande               | Effet                                                         |
| ---------------------- | ------------------------------------------------------------- |
| `:packupdate`          | Met à jour les plugins : lire, puis `:w` appliquer, `:q` annuler |
| `:packupdate ++offline`| Liste les plugins installés sans rien télécharger             |
| `:packdel nom`         | Supprime un plugin (après avoir retiré son `vim.pack.add`)     |
| `:Mason`               | Outils LSP : `U` tout mettre à jour, `i` installer, `X` désinstaller, `g?` aide |
| `:MasonToolsUpdate`    | Met à jour tous les outils de la config d'un coup             |
| `:TSUpdate`            | Met à jour les parsers treesitter                             |
| `:restart`             | Relance Neovim en gardant les fichiers ouverts                |
| `:checkhealth`         | Diagnostic complet (`:checkhealth vim.pack`, `vim.lsp`...)    |
| `:lsp restart`         | Redémarre le serveur LSP du fichier                           |

Après un `:packupdate`, commiter `nvim-pack-lock.json`.
Revenir en arrière : `git checkout HEAD -- nvim-pack-lock.json`, `:restart`, `:packupdate ++offline ++lockfile`.

## Se déplacer

| Touches              | Effet                                          |
| -------------------- | ---------------------------------------------- |
| `h j k l`            | gauche, bas, haut, droite                      |
| `w` / `b` / `e`      | mot suivant / précédent / fin du mot           |
| `0` / `^` / `$`      | début de ligne / premier caractère / fin       |
| `gg` / `G` / `42G`   | début / fin du fichier / ligne 42              |
| `{` / `}`            | paragraphe précédent / suivant                 |
| `%`                  | parenthèse ou accolade correspondante          |
| `Ctrl-d` / `Ctrl-u`  | demi-page en bas / en haut                     |
| `f x` / `t x`        | sur / avant le prochain `x` (`;` répète)       |
| `/texte` `n` `N`     | chercher, suivant, précédent (`Esc` efface)    |
| `*`                  | chercher le mot sous le curseur                |
| `Ctrl-o` / `Ctrl-i`  | position précédente / suivante                 |
| `Ctrl-^`             | fichier précédent                              |

## Éditer

| Touches             | Effet                                            |
| ------------------- | ------------------------------------------------ |
| `i` `a` `o` `O`     | insérer avant / après / ligne dessous / dessus   |
| `v` `V` `Ctrl-v`    | sélection caractère / ligne / bloc               |
| `dd` `yy` `p`       | couper / copier la ligne, coller                 |
| `ciw` `ci"` `ca)`   | changer le mot / dans les guillemets / parenthèses |
| `u` / `Ctrl-r`      | annuler / refaire                                |
| `.`                 | répéter la dernière modification                 |
| `>>` / `<<`         | indenter / désindenter                           |
| `gcc` / `gc`        | commenter la ligne / la sélection                |
| `sa` `sd` `sr`      | entourer : ajouter / supprimer / remplacer (`saiw)`) |

## Fichiers et recherche (Telescope)

| Touches            | Effet                                  |
| ------------------ | -------------------------------------- |
| `<leader>sf`       | chercher un fichier                    |
| `<leader>sg`       | chercher du texte dans le projet       |
| `<leader>sw`       | chercher le mot sous le curseur        |
| `<leader><leader>` | buffers ouverts                        |
| `<leader>s.`       | fichiers récents                       |
| `<leader>/`        | chercher dans le fichier               |
| `<leader>sr`       | reprendre la dernière recherche        |
| `<leader>sn`       | fichiers de config Neovim              |
| `<leader>sh`       | chercher dans l'aide                   |
| `:Ex`              | explorateur de fichiers                |

## Fenêtres

| Touches                   | Effet                                |
| ------------------------- | ------------------------------------ |
| `:vs` / `:sp`             | couper verticalement / horizontalement |
| `Ctrl-h j k l`            | aller dans la fenêtre voisine        |
| `Ctrl-w q` / `Ctrl-w o`   | fermer / garder seulement celle-ci   |
| `Esc Esc`                 | sortir du mode terminal              |

## Harpoon

| Touches                 | Effet                                  |
| ----------------------- | -------------------------------------- |
| `<leader>a`             | épingler le fichier                    |
| `<leader>e`             | liste des fichiers épinglés            |
| `<leader>p` / `<leader>n` | fichier épinglé précédent / suivant  |

## LSP

| Touches         | Effet                                   |
| --------------- | --------------------------------------- |
| `K`             | documentation                           |
| `grd` / `grD`   | définition / déclaration                |
| `grr`           | références                              |
| `gri` / `grt`   | implémentation / définition du type     |
| `grn`           | renommer                                |
| `gra`           | actions (corrections, imports...)       |
| `gO` / `gW`     | symboles du fichier / du projet         |
| `[d` / `]d`     | diagnostic précédent / suivant          |
| `Ctrl-w d`      | détail du diagnostic                    |
| `<leader>sd`    | tous les diagnostics                    |
| `<leader>f`     | formater (automatique à la sauvegarde)  |
| `<leader>th`    | afficher / masquer les inlay hints      |

Complétion : `Ctrl-Space` ouvrir, `Ctrl-n` / `Ctrl-p` naviguer, `Ctrl-y` valider, `Ctrl-e` fermer.

## Git (gitsigns)

| Touches                     | Effet                           |
| --------------------------- | ------------------------------- |
| `]c` / `[c`                 | modification suivante / précédente |
| `<leader>hp`                | voir la modification            |
| `<leader>hs` / `<leader>hr` | stager / annuler la modification |
| `<leader>hb`                | blame de la ligne               |
| `<leader>hd`                | diff du fichier                 |

## Debug

| Touches                   | Effet                                     |
| ------------------------- | ----------------------------------------- |
| `<leader>b`               | point d'arrêt                             |
| `F5`                      | lancer / continuer                        |
| `F1` / `F2` / `F3`        | entrer / passer / sortir                  |
| `F7`                      | afficher l'interface de debug             |
