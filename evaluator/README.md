# Drone Landing Zone Evaluator

How much should a rough patch of ground count against a short trip to the target? The evaluator combines distance, estimated surface roughness and the terrain penalties in [mission_config.json](mission_config.json).

![Terrain, depth and placement analysis](https://raw.githubusercontent.com/KhushalVardhanNeeli/khushalvardhanneeli.github.io/main/Portfolio/assets/projects/evaluator-analysis.png)

## Run an evaluation

From the folder containing this README, put trained weights in `best_model.pth` and run

```sh
python -m pip install -r requirements.txt
python main.py path/to/aerial-image.jpg 400 300
```

Replace the path and the target pixel coordinates. The first run may download MiDaS weights. To train the PyTorch model, extract the [TU Graz dataset](https://cloud.tugraz.at/index.php/s/csxYfaKmie6LyqA) here so `training_set/images` and `training_set/gt/semantic/label_images` exist. Run `python split_data.py` followed by `python train.py`.

Built as a team project by Anurag Padhy (lead), Khushal Vardhan Neeli and Harshit Verma. The [mapping version](../README.md) uses a different preprocessing step and data layout.
