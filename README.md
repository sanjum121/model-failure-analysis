# model-failure-analysis
# Where does a small CNN fail on satellite land-use images?

**Question:** Where does a small CNN fail on satellite land-use images, and how sure is it when it's wrong?

## Dataset

[EuroSAT](https://github.com/phelber/EuroSAT): 27,000 Sentinel-2 satellite images (64x64 pixels) in 10 land-use classes: AnnualCrop, Forest, HerbaceousVegetation, Highway, Industrial, Pasture, PermanentCrop, Residential, River, SeaLake. The images come from European cities and regions, which matters for the limits below.

I split it 70% train, 15% validation and 15% test (fixed random seed 42). The test set was not touched until the final model was chosen.

## Models

| Model | Description | Validation accuracy |
|---|---|---|
| Baseline | One linear layer on raw pixels | 35.6% |
| Small CNN | 3 convolution blocks + dropout, 8 epochs | [fill in] |
| Small CNN + flips | Same CNN, random horizontal and vertical flips on training images, 10 epochs | 80.6% |

**Chosen model:** [name]. Chosen because it had the higher validation accuracy ([number] vs [number]).

Runs are tracked in Weights & Biases: [link to your project].

## Training notes

- The baseline underfit: train and validation accuracy were both about 36%, so the model was too simple.
- The CNN was still improving at the last epoch, so longer training would likely help.
- [Add one thing you noticed yourself.]

## Results on the test set

[Fill in after Dec 2 step: overall accuracy, per-class accuracy, confusion matrix.]

## Failure analysis

[Fill in later: the most confident mistakes, the reasons for them, the calibration chart.]

## Limits

- EuroSAT images are from Europe, so results may not carry over to Pakistan.
- The images are small (64x64) and one model type was tried.
- One random split and one training run per model, so small differences may be noise.

## Run it

Open `analysis.ipynb` in Google Colab with a T4 GPU and run the cells in order.
