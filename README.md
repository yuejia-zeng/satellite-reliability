# Satellite Land-Cover Reliability

An interactive research page exploring how loss of image detail affects EuroSAT land-cover classification.

The page compares four trained settings, examines paired predictions at different detail levels, and demonstrates uncertainty-based review prioritization. All reported measurements come from the project experiments.

## View

Open `index.html` locally, or visit the GitHub Pages deployment linked in this repository.

## Implementation

A self-contained HTML file with embedded CSS, JavaScript, image examples and exported model predictions. No build step, API keys or server are required. The browser replays saved predictions.

## Scope

Results use one stratified EuroSAT split and one training seed. Controlled downsampling does not establish performance on geographically independent scenes or different satellite sensors. See the page for methods, limitations and references.

## Data

- [EuroSAT source and paper](https://github.com/phelber/EuroSAT)
- [Official dataset archive](https://zenodo.org/records/7711810)

Research by Sophie Zeng for MGSC 673.
