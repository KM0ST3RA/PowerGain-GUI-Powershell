# PowerGain-GUI-Powershell - MP3GAIN GUI

==================================================

ENGLISH

PowerGain-GUI v0.15

A PowerShell GUI for mp3gain.exe, created with help from ChatGPT.

I created this GUI because my copy of MP3Gain GUI stopped working, even after I downloaded it again. This project is the result of that effort, with help from ChatGPT.

PowerGain-GUI lets you:
- Add individual or multiple MP3 files, or scan a folder and its subfolders; remove selected files or clear the list.
- Analyze tracks and albums, analyze the full list as one album, and apply track gain to every loaded file individually using the target volume.
- Analyze or apply album gain one folder at a time. This option is enabled by default. When files are selected, all loaded MP3s from folders containing selected files are included. With no selection, all loaded files are grouped by folder. Uncheck the option to treat the selection—or the full list when nothing is selected—as one album.
- Undo gain changes; apply constant or per-channel gain; measure maximum amplitude; and check, delete, or recalculate MP3Gain tags. Per-channel gain works with stereo MP3s, but not Joint Stereo.
- Set a target volume from 75 to 95 dB; the default is 89 dB. Clipping prevention is enabled by default for track and album gain.
- View per-file results: estimated volume, track and album gain, maximum amplitude, MP3 gain steps, predicted clipping risk after track gain, and file status. The clipping column predicts risk from the proposed track gain; it does not indicate clipping already present in the file.
- Sort numeric result columns numerically. Resize the file list with the splitter, and adjust the window width to fit the table columns.
- Follow operations in the progress bar, status bar, and file-status column. The status bar shows the current phase and a percentage when MP3Gain reports one. Cancel a running operation while keeping the interface responsive. Raw byte-progress messages are omitted from the log.
- Handle Unicode paths, including Japanese filenames, using a compatible temporary path while preserving the original file.
- Find mp3gain.exe beside the script or on PATH, display its version in the window title, and prompt you to select it if it cannot be found. The MP3Gain Help button displays MP3Gain’s command-line help.
- Choose APE or ID3v2 gain tags; APE is the default. Configure advanced options such as timestamp preservation, quiet mode, MPEG-2 Layer III handling, gain wrapping, and additional dB or MP3-step adjustments.
- Use the interface in French or English. File-changing operations require confirmation. Settings are saved in settings.ini.

==================================================

FRANÇAIS

PowerGain-GUI v0.15

Une interface graphique PowerShell pour mp3gain.exe, créée avec l’aide de ChatGPT.

J’ai créé cette interface parce que ma version de MP3Gain GUI ne fonctionnait plus, même après l’avoir retéléchargée. Ce projet est le résultat de ce travail réalisé avec l’aide de ChatGPT.

PowerGain-GUI permet de :
- Ajouter un ou plusieurs fichiers MP3, ou parcourir un dossier et ses sous-dossiers ; retirer les fichiers sélectionnés ou vider la liste.
- Analyser les pistes et les albums, analyser toute la liste comme un seul album, et appliquer le gain piste individuellement à tous les fichiers chargés selon le volume cible.
- Analyser ou appliquer le gain album dossier par dossier. Cette option est activée par défaut. Si des fichiers sont sélectionnés, tous les MP3 chargés des dossiers contenant ces fichiers sont inclus. Sans sélection, tous les fichiers chargés sont regroupés par dossier. Décochez l’option pour traiter la sélection — ou toute la liste si rien n’est sélectionné — comme un seul album.
- Annuler des changements de gain ; appliquer un gain constant ou par canal ; mesurer l’amplitude maximale ; vérifier, supprimer ou recalculer les tags MP3Gain. Le gain par canal fonctionne avec les MP3 stéréo, mais pas avec le Joint Stereo.
- Régler le volume cible entre 75 et 95 dB ; la valeur par défaut est 89 dB. La prévention de l’écrêtage est activée par défaut pour les gains piste et album.
- Consulter les résultats par fichier : volume estimé, gains piste et album, amplitude maximale, pas de gain MP3, risque d’écrêtage prévu après le gain piste et état du fichier. La colonne d’écrêtage prévoit le risque lié au gain piste proposé ; elle n’indique pas un écrêtage déjà présent dans le fichier.
- Trier les colonnes de résultats numériques par valeur. Redimensionner la liste des fichiers avec la barre séparatrice et ajuster la largeur de la fenêtre pour adapter les colonnes.
- Suivre les opérations dans la barre de progression, la barre d’état et la colonne d’état des fichiers. La barre d’état indique la phase en cours et le pourcentage lorsque MP3Gain le fournit. Annuler une opération en cours sans bloquer l’interface. Les messages bruts de progression en octets sont masqués dans le journal.
- Traiter les chemins Unicode, y compris les noms de fichiers japonais, au moyen d’un chemin temporaire compatible tout en conservant le fichier d’origine.
- Trouver mp3gain.exe dans le dossier du script ou dans le PATH, afficher sa version dans le titre de la fenêtre et proposer de le sélectionner s’il est introuvable. Le bouton MP3Gain Help affiche l’aide en ligne de commande de MP3Gain.
- Choisir le format des tags de gain APE ou ID3v2 ; APE est le format par défaut. Configurer les options avancées : préservation de la date du fichier, mode silencieux, traitement MPEG-2 Layer III, bouclage du gain et corrections supplémentaires en dB ou en pas MP3.
- Utiliser l’interface en français ou en anglais. Les opérations qui modifient les fichiers demandent une confirmation. Les réglages sont enregistrés dans settings.ini.

==================================================

Tested with mp3gain.exe version 1.5.2 (mp3gain-dos-1_5_2.zip)

sources : [sourceforge - MP3GAIN](https://sourceforge.net/projects/mp3gain/) / [MP3GAIN](https://mp3gain.sourceforge.net/download.php)

==================================================

Screenshots 

screenshot updated with v0.15
<img width="1186" height="813" alt="image" src="https://github.com/user-attachments/assets/7211a54c-460a-4253-ad20-a7b294ab4508" />



