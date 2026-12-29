# Drone Landing Zone Mapping

Given an aerial photo and a target pixel, where could a drone put down a package? Our model labels the terrain. The [search](src/geometry.py) then checks where the package fits and ranks nearby patches by distance, roughness and terrain.

When it finds a placement, the program draws the footprint in `output.jpg`. See the [related evaluator’s analysis](https://raw.githubusercontent.com/KhushalVardhanNeeli/khushalvardhanneeli.github.io/main/Portfolio/assets/projects/evaluator-analysis.png) for an example of the terrain and depth panels.

## Run an evaluation

Install the dependencies from the repository root. Place your trained checkpoint at `src/best_model.pth` and replace the example image path and coordinates.

```sh
python -m pip install -r requirements.txt
cd src
python main.py path/to/aerial-image.jpg 400 300
```

The project uses PyTorch, OpenCV and MiDaS. The first run may download depth weights. To train the terrain model, extract the TU Graz Semantic Drone Dataset under `semantic_drone_dataset/` at the repository root. From `src/`, run `python split_data.py` followed by `python train.py`.

## Two versions

Start with `src/`. It resizes training images and masks to 800 × 600 before model preprocessing and includes slippery terrain in two mission rules. The [earlier evaluator](evaluator/README.md) skips that resize, plots terrain with a different palette and expects its dataset inside `evaluator/`.

Built as a team project by Anurag Padhy (lead), Khushal Vardhan Neeli and Harshit Verma.
