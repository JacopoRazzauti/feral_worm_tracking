# C. elegans tracking and behavior classification

Code used to generate the worm behavior labels (forward, reverse, pause, turn) analysed in the FERAL manuscript (*FERAL: A Supervised Video-Understanding System for Direct Video-to-Behavior Mapping*). It tracks individual worms in background-subtracted image sequences, extracts midline and shape features, and classifies behavior with rules adapted from Huang et al. 2006 and Yemini et al. 2013.

## Pipeline
1. `get_worm_track_features.ipynb` reads a folder of background-subtracted JPEG frames, tracks each worm (`GenerateBehTrack/WormTrack_062225.py`) and writes per-worm tracks and features.
2. `behavior_classification_adjusted_speed.ipynb` loads those features and assigns the behavior of each frame (forward, reverse, pause, turn), using the thresholds in `beh_config.yaml` (6 frames per second; velocity over 4 frames; pause = speed below the configured threshold for at least 0.5 s).

Run the notebooks in this order, after setting the data paths at the top of each notebook (they are placeholders, `/path/to/data`).

## Layout
- `beh_config.yaml`: frame rate, speed and shape thresholds (self-intersection: `area_to_perimeter` x `area_to_perimeter_ratio_thres`).
- `GenerateBehTrack/`: tracking, midline and shape features, behavior classifier.
- `FileHandlers/`, `VectorandImageHandlers/`: image, video and array helpers.

## Install
`pip install -r requirements.txt` (versions are not pinned; the original analysis used Python 3.8).

## Data
The raw videos and example outputs are not part of this repository (see the Data availability section of the manuscript).

## License and citation
MIT (see LICENSE). Please cite the FERAL manuscript if you use this code.
