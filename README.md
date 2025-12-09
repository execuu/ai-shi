# Phishing URL Detection using CNN-LSTM Hybrid Model

This project implements a deep learning model for detecting phishing URLs using a Convolutional Neural Network (CNN) and Long Short-Term Memory (LSTM) hybrid architecture on the PhishIISiL dataset from the UCI Machine Learning Repository.

## Features

- **Automatic Dataset Download**: Downloads the PhishIISiL dataset directly from UCI ML Repository
- **Character-Level Processing**: Processes URLs at the character level without manual feature engineering
- **CNN-LSTM Hybrid Architecture**: Combines CNN for local pattern detection and LSTM for sequential dependencies
- **Interactive Widgets**: 
  - Real-time URL tester for instant phishing detection
  - Training controls for hyperparameter adjustment
  - Visualization controls for customizing plots
- **Comprehensive Visualizations**: Confusion matrix, ROC curve, training history, and performance metrics

## Requirements

- Python 3.11 or higher
- Jupyter Notebook or JupyterLab
- See `requirements.txt` for all dependencies

## Installation

1. Clone or download this repository

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `notebook.ipynb` and run all cells

## Usage

### Running the Notebook

1. **Dataset Download**: The notebook will automatically download the PhishIISiL dataset from UCI ML Repository when you run the dataset acquisition cells.

2. **Model Training**: The model will train automatically when you run the training cells. Training uses:
   - Adam optimizer with learning rate 0.001
   - Binary cross-entropy loss
   - Early stopping based on validation loss
   - Batch normalization and dropout for regularization

3. **Interactive URL Tester**: 
   - Enter any URL in the text input field
   - Click "Predict" to get real-time classification
   - View prediction probability and classification result

4. **Training Controls**:
   - Adjust learning rate, batch size, and epochs using sliders
   - Click "Start Training" to retrain with new hyperparameters
   - Monitor training progress in real-time

5. **Visualization Controls**:
   - Toggle checkboxes to show/hide specific visualizations
   - Select metrics from dropdown menu
   - Click "Update Visualizations" to refresh plots

## Model Architecture

The CNN-LSTM hybrid model consists of:

1. **Embedding Layer**: Character-level embeddings (64 dimensions)
2. **CNN Layers**: Three 1D convolutional layers with filter sizes 3, 5, and 7
3. **Max Pooling**: Reduces dimensionality while retaining important features
4. **LSTM Layer**: 128 hidden units for sequential pattern recognition
5. **Dense Layer**: Fully connected layer with dropout (0.5)
6. **Output Layer**: Sigmoid activation for binary classification

## Dataset

The PhishIISiL Phishing URL Dataset is downloaded from:
- **Source**: UCI Machine Learning Repository
- **URL**: https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset
- **Format**: Contains labeled URLs (phishing = 1, legitimate = 0)
- **Split**: 80% training, 10% validation, 10% testing

## Evaluation Metrics

The model is evaluated using:
- **Accuracy**: Overall correctness of predictions
- **Precision**: Proportion of predicted phishing URLs that are actually phishing
- **Recall**: Proportion of actual phishing URLs correctly identified
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC**: Area under the ROC curve for discriminative power

## Results

The model achieves strong performance on the test set with:
- High accuracy (>95% expected)
- Balanced precision and recall
- Low false negative rate (critical for security applications)
- Good generalization to unseen URLs

## Project Structure

```
jbFinal/
├── notebook.ipynb          # Main Jupyter notebook
├── requirements.txt        # Python dependencies
├── README.md              # This file
└── data/                  # Dataset directory (created automatically)
```

## Notes

- The notebook uses character-level processing, so URLs are treated as sequences of characters
- Maximum sequence length is set to 200 characters (URLs are padded or truncated)
- Training may take several minutes depending on dataset size and hardware
- GPU acceleration is optional but recommended for faster training

## Troubleshooting

**Dataset download fails:**
- Check internet connection
- Verify UCI ML Repository is accessible
- The notebook includes fallback sample data for demonstration

**Training is slow:**
- Reduce batch size or number of epochs
- Use GPU if available (TensorFlow will detect automatically)
- Consider using a smaller subset of data for testing

**Widgets not displaying:**
- Ensure ipywidgets extension is installed: `jupyter nbextension enable --py widgetsnbextension`
- For JupyterLab: `jupyter labextension install @jupyter-widgets/jupyterlab-manager`

## References

- PhishIISiL Phishing URL Dataset: UCI Machine Learning Repository
- TensorFlow/Keras Documentation: https://www.tensorflow.org/
- ipywidgets Documentation: https://ipywidgets.readthedocs.io/

## License

This project is for educational purposes as part of the CSAC 212: Introduction to Artificial Intelligence course.

## Author

John Benedict Martinez
Camarines Sur Polytechnic Colleges
2023

