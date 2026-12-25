# Journal des modifications — S-IT-3Kopier

Toutes les modifications notables apportées à S-IT-3Kopier, les plus récentes en premier.

## v3.5.1 — Décembre 2026 · Déplacement sécurisé

Mise à jour recommandée pour tous ceux qui utilisent « Déplacer ».

- **Corrigé :** Lors d'un déplacement, un fichier source n'est plus supprimé que lorsqu'il se trouve entièrement dans la destination. Si la destination contient déjà un fichier du même nom au contenu différent, qui n'est pas écrasé, le fichier source est conservé et le journal en indique la raison.
- **Corrigé :** Si une exécution est interrompue, par exemple faute de place dans la destination, aucun fichier incomplet ne reste dans la destination. Un fichier de destination existant reste inchangé.
- **Corrigé :** Les tâches dont la source et la destination sont le même dossier, ou dont la destination se trouve dans la source, ne sont pas exécutées et sont signalées comme erreurs.
- **Corrigé :** Les noms de fichiers longs raccourcis sont désormais uniques. Les fichiers déjà raccourcis par une version précédente sont enregistrés une fois sous le nouveau nom.
- **Corrigé :** Une nouvelle planification quotidienne ou hebdomadaire ne démarre plus immédiatement si l'heure réglée est déjà passée aujourd'hui, mais à la prochaine exécution affichée.
- Les profils, filtres et réglages existants restent inchangés.

## v3.5 — Décembre 2026 · Affichage sombre et sauvegardes NAS plus rapides

- **Nouveau :** Affichage sombre – une case sous ⚙ fait passer toutes les fenêtres, y compris le planificateur, en fond sombre et texte clair. Plus reposant pour les yeux lors d’un long travail sur écran ; disposition et boutons restent les mêmes.
- **Amélioré :** Les copies vers un NAS ou un lecteur réseau sont nettement plus rapides lorsque la plupart des fichiers se trouvent déjà dans la cible – les fichiers inchangés sont désormais reconnus bien plus vite. La copie elle-même est inchangée.
- **Corrigé :** Un profil ne pouvait pas être supprimé, et « Nouveau » avec un nom déjà utilisé écrasait le profil existant. La suppression fonctionne désormais, et un nom déjà utilisé affiche un avertissement.
- **Corrigé :** Corrections de textes dans plusieurs langues.
- Les profils, filtres et réglages existants restent inchangés.

## v3.3.2.15 — Septembre 2026 · Dix-huit langues et répertoire de programme rangé

- **Nouveau :** Douze langues supplémentaires – **Croate, Slovène, Serbe, Bosniaque, Monténégrin, Bulgare, Macédonien, Albanais, Roumain, Turc, Polonais et Danois**. L'outil parle désormais dix-huit langues. Le nom du programme change également : 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Comme d'habitude, l'interface, les dialogues, les messages, la planification et les journaux sont traduits ; chaque langue dispose de sa propre page d'aide.
- **Nouveau :** Le répertoire du programme est maintenant rangé. Les fichiers de langue, pages d'aide, paramètres et profils résident désormais dans leurs propres dossiers (`Lang`, `Help`, `Config`, `Profile`) ; seuls le programme et `_internal` restent à la racine. Les installations existantes se réorganisent au premier démarrage – les profils, les planifications et les paramètres sont conservés et ne nécessitent aucune intervention.
- **Nouveau :** Le programme d'installation parle également dix-huit langues. Ses fichiers de langue se trouvent désormais à côté du fichier d'installation plutôt qu'à l'intérieur, permettant l'ajout de langues supplémentaires sans nouvelle version du programme.
- **Amélioré :** La sélection de langue sous ⚙ s'adapte au nombre de langues trouvées – deux, trois ou quatre colonnes. Les drapeaux sont alignés à gauche, offrant un affichage calme même avec dix-huit entrées.
- **Amélioré :** Les pages d'aide ne sont plus liées entre elles. L'aide suit désormais la langue définie sous ⚙ – ainsi, aucun lien ne pointe vers le vide si un paquet ne contient pas toutes les langues.
- L'ensemble des fonctionnalités reste inchangé – les profils, filtres et paramètres existants ne sont pas affectés.

## v3.3.2.10 — Septembre 2026 · Néerlandais et Italien

- **Nouveau :** Deux langues supplémentaires – **Néerlandais** et **Italien**. L'outil parle désormais six langues. Le nom du programme change également : 3Kopieer et 3Copia.
- Comme d'habitude, l'interface, les dialogues, les messages, la planification et les journaux sont traduits ; les deux langues disposent de leur propre page d'aide.
- La barre de langue sur toutes les pages d'aide affiche désormais six langues.
- Le programme lui-même reste inchangé – les profils, filtres et paramètres existants ne sont pas affectés.

## v3.3.2.9 — Août 2026 · Version internationale

- **Nouveau :** L'outil parle désormais quatre langues – Allemand, Anglais, Français et Espagnol. La langue est choisie lors de l'installation et peut être modifiée à tout moment sous ⚙ ; la sélection affiche le drapeau correspondant à chaque langue. Le nom du programme change également : 3Kopier, 3Copy, 3Copier, 3Copiar.
- L'interface, tous les dialogues, les messages de copie, la planification et les journaux sont traduits. Chaque langue dispose de sa propre page d'aide ; les pages sont liées entre elles.
- Les noms de fichiers et les paramètres restent identiques dans toutes les langues (`3Kopier.ini`, profils en `.3ko`, dossier `Logs`) – changer de langue n'affecte pas les profils, filtres ou paramètres existants.
- **Amélioré :** Les paramètres (⚙) sont désormais affichés sur deux colonnes – gauche pour la langue et la mise à l'échelle, droite pour la conservation et le détail des journaux. La fenêtre est nettement plus courte et tient entièrement à l'écran même avec un facteur d'échelle élevé.
- **Amélioré :** Les boutons de la barre de profils s'adaptent à la longueur de leur libellé, garantissant une marge suffisante pour le texte dans chaque langue.

## v3.3.2.8 — Août 2026

- **Nouveau :** Tolérance d'horodatage contre la dérive sur les NAS et lecteurs réseau – en mode « seulement si plus récent », les fichiers inchangés ne sont plus reconnus par erreur comme plus récents en raison d'écarts de secondes et recopiés à chaque exécution (tolérance de 2 secondes, comme Robocopy /FFT).
- **Nouveau :** Icône 🛡 par profil (à côté de 🚫) – définit cette tolérance (Automatique / Toujours / Désactivé) ; « Automatique » n'affecte que les chemins réseau `\\` et est le paramètre par défaut, « Toujours » aide pour les lecteurs réseau montés (`X:`, `Y:` …).
- **Amélioré :** Les chemins dans l'aperçu des tâches ne sont plus coupés au bord, mais affichés proprement tronqués (début…fin) ; le chemin complet est affiché dans l'info-bulle.
- **Corrigé :** La fenêtre d'action ne pouvait pas être minimisée au lancement depuis la fenêtre de planification ouverte ; le bouton de fermeture (X) agit désormais comme ⏹ Stop et n'interrompt proprement que cette exécution.

## v3.3.2 — Juillet 2026

- **Nouveau :** Affichage de la vitesse – la barre d'état affiche le débit de transfert actuel pendant la copie (ex. `157.4 MB/s`), également dans la fenêtre de progression de la planification.
- **Nouveau :** Filtres de tâche (🔰) par tâche – exclusions supplémentaires uniquement pour cette tâche ou une règle UNIQUEMENT (« copier uniquement certains types de fichiers »), ex. Tâche 1 uniquement `*.pdf`. L'icône 🔰 devient verte dès qu'une règle est définie ; les exclusions à l'échelle du profil s'appliquent toujours en plus.
- **Nouveau :** Niveau de détail des journaux sélectionnable (⚙) – Compact (par défaut) avec une ligne de synthèse par tâche, Détaillé avec une ligne par répertoire ; les erreurs sont toujours répertoriées intégralement dans le journal.
- **Nouveau :** File d'attente pour la planification – les exécutions en conflit ne sont plus perdues mais s'exécutent séquentiellement ; les fenêtres de résultats ne bloquent pas l'exécution suivante, ⏹ Stop n'interrompt que l'exécution en cours. La fenêtre d'action apparaît également en mode Tray et peut être minimisée ; les interruptions sont enregistrées dans le journal comme « RÉSULTAT (INTERROMPU) ».

## v3.3.1 — Juillet 2026 · Passage à Python

- Passage complet d'AutoIt à Python – le fonctionnement et le flux de travail restent inchangés, les fichiers de profils `3Kopier.ini` et `.3ko` existants fonctionnent sans adaptation.
- Les opérations de copie s'exécutent en arrière-plan – l'interface reste réactive même avec de nombreux fichiers ou des lecteurs réseau lents ; copie par blocs, « Stop » agit immédiatement.
- **Nouveau :** Planification automatique – exécuter des profils selon un planning en arrière-plan, y compris en mode silencieux et en mode Tray avec démarrage automatique.
- **Nouveau :** Liste d'exclusion – exclure des fichiers et des dossiers entiers (caches de navigateur, fichiers temporaires, grands formats d'image) de la copie ; avec des valeurs par défaut prêtes à l'emploi, ajustables par profil.
- **Nouveau :** Mode veille après la copie en alternative à l'extinction (les deux options s'excluent mutuellement).
- Nouveaux paramètres (⚙) : Échelle 90–200 %, conservation des journaux (1 jour à illimité) avec nettoyage immédiat ; les journaux sont désormais des fichiers séparés par exécution dans le dossier `Logs`.
- Fenêtre de résultats révisée (colonne séparée par tâche) ; la liste déroulante des profils se charge immédiatement sans bouton « Charger » ; les chemins très longs sont affichés tronqués (début…fin), chemin complet dans l'info-bulle.
- Chemins réseau/NAS (UNC) améliorés, calcul de la taille des données sans blocage ; le résumé des résultats est désormais en haut ; corrections mineures de mise en page ; `Lizenz.txt` inclus.

## v3.2.1 — Version AutoIt

- Gestion automatique des chemins longs (MAX_PATH) : les chemins de destination de plus de 260 caractères sont automatiquement raccourcis – d'abord le nom du fichier, puis le dernier sous-dossier si nécessaire. Les noms raccourcis reçoivent le marqueur `-3k`.
- La taille des données est correctement reflétée dans l'affichage et la barre de progression même avec des chemins longs.
- La taille du journal est automatiquement limitée à 512 Ko – les entrées les plus anciennes sont supprimées, les exécutions récentes sont conservées.

## v3.2.0 — Version AutoIt

- Les options d'écrasement/déplacement par tâche sont désormais sauvegardées à la fois dans l'INI et dans les profils `.3ko`.
- Les répertoires cibles sont créés avant la vérification ; les chemins réseau sont ignorés lors du calcul de la taille des données sans blocage.
- Corrections visuelles : espacement des en-têtes, largeurs des étiquettes et positions des cases à cocher révisées.

---

© 2026 Sattler IT-Service, Greifenstein · Auteur : Hans Udo Sattler