# 🔍 ImageForensIQ

**ImageForensIQ is a machine-learning-assisted tool that checks whether an image shows signs of digital manipulation.** Upload a photo and it runs several classic image-forensics techniques, combines them into 12 numeric features, and a trained classifier returns a forgery score and a verdict (authentic or likely forged), along with visual maps that show *where* the suspicious areas are.

🌐 **Live demo:** [add your Streamlit link here after deploying]

<!-- Add 2-3 screenshots here, e.g. ![Result screen](screenshots/result.png) -->

## How it works

Each image is resized to 512×512 and analysed with five techniques:

| Technique | What it looks for | Features |
|---|---|---|
| **Error Level Analysis (ELA)** | Regions that react differently to JPEG re-compression, which can reveal pasted or edited areas | mean, max, block variation, max/median ratio |
| **Noise analysis** | Inconsistent sensor noise (Laplacian residual), which suggests parts came from different sources | global mean, block variation, block range |
| **DCT analysis** | Unusual high-frequency content in 8×8 blocks, a sign of double compression | variance, mean high-frequency ratio |
| **Statistical analysis** | Deviation of pixel first-digits from Benford's law, and histogram entropy | Benford deviation, entropy |
| **Texture analysis** | Uneven gradient (Sobel) texture across blocks | texture variation |

The 12 features are standardised with a saved `StandardScaler` and fed to a **soft-voting ensemble of Random Forest and Gradient Boosting**, whose probabilities are calibrated (isotonic regression). A decision threshold (default 0.5) turns the forgery probability into the final verdict.

## Project structure

```
imageforensiq/
├── app.py                # Streamlit web app (run this)
├── prepare_data.py       # Extracts the 12 features from dataset/ into training_data.csv
├── train_model.py        # Trains the ensemble and saves forensic_model.pkl
├── training_data.csv     # Extracted features (lets you retrain without the images)
├── forensic_model.pkl    # Trained model + scaler + threshold
├── requirements.txt
├── samples/              # Example images to try
└── README.md
```

## Run it locally

```bash
git clone https://github.com/<your-username>/imageforensiq.git
cd imageforensiq
pip install -r requirements.txt
streamlit run app.py
```

Open the address shown in the terminal (usually http://localhost:8501) and upload an image from `samples/`.

## Retrain the model (optional)

1. Download the dataset: [add dataset name and link here]
2. Arrange it like this inside the project folder:
   ```
   dataset/
   ├── authentic/   (genuine images)
   └── forged/      (manipulated images)
   ```
3. `python prepare_data.py` extracts features into `training_data.csv`.
4. `python train_model.py` trains the model, prints the evaluation, and saves `forensic_model.pkl`.

If you only want to retrain, `training_data.csv` is already included, so you can skip steps 1 to 3.

## Results

Evaluated on a held-out 20% test split of [dataset name]:

| Metric | Value |
|---|---|
| Accuracy | [fill in from train_model.py output] |
| Balanced accuracy | [fill in] |
| AUC-ROC | [fill in] |
| 5-fold CV balanced accuracy | [fill in] |

## Limitations

- This is a statistical aid, not proof. No single technique is fully reliable, and results should not be used as legal evidence without professional forensic tools.
- Images are resized to 512×512 before analysis, so some original compression traces are lost. Heavily compressed, screenshot, or social-media images can give misleading scores.
- The model only knows the kinds of forgeries present in its training data.

## Tech stack

Python · Streamlit · OpenCV · NumPy · Pillow · scikit-learn · pandas

## License

Released under the MIT License (see `LICENSE`).
