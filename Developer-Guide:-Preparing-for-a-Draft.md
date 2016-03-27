* Create the list of players:
   * Manually save Rotoworld depth charts to `C:/data/hockeyPool/rotoWorldDepthCharts.txt`.
   * Run `C:/git/rotoworld-nhl-depth-charts-parser` to create `C:/data/hockeyPool/players.csv.txt`.
   * Copy `players.csv.txt` to this Git project (`nhl-hockey-pool-draft/nhl-hockey-pool-draft/src/main/resources`), check in the changes, and push them to the remote repository.
* Download player photos:
   * Empty the `C:/data/hockeyPool/nhlpa-photos` folder.
   * Run `C:/git/nhlpa-photo-downloader` to put JPG images in `C:/data/hockeyPool/nhlpa-photos`.
   * Manually download photos to `C:/data/hockeyPool/nhlpa-photos` when there is a name discrepancy between Rotoworld and NHLPA (for example, Teddy Purcell vs. Ted Purcell).
   * When a new player doesn't have an image, copy `nhl-hockey-pool-draft/nhl-hockey-pool-draft/src/main/resources/unknown-player-photo.jpg` to `C:/data/hockeyPool/nhlpa-photos` and rename the copied file to match the missing player (for example, `Frank_Vatrano.jpg`).
   * Make sure that all images are the same size (360 x 360):
      * Right-click -> Snagit -> Batch convert images
   * Delete all player photos from this project's `src/main/resources/nhlpa-photos` folder.
   * Copy all player photos from `C:/data/hockeyPool/nhlpa-photos` to this project's `src/main/resources/nhlpa-photos folder`.
* For playoff pools, update the teams listed in this project's `src/main/resources/playoffTeams.csv.txt` file.
* Commit all changes (Team->Commit in Eclipse) and push them to the remote repository (Team->Push in Eclipse).