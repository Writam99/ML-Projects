# ML-Projects

Machine learning practice from 2023-24, mostly in Python notebooks. These are learning exercises, so each entry names the material it follows.

| Project | What it does | Source |
|---|---|---|
| [KNN from scratch](KNN%20Scratch.ipynb) | k-nearest-neighbours classifier in NumPy on the scikit-learn breast cancer dataset. Test accuracy is 0.947 at k = 7, the same as scikit-learn's own classifier on the same split. | - |
| [Neural network from scratch](Implementing_a_Neural_Network_from_Scratch_in_Python.ipynb) | One-hidden-layer network with hand-written backpropagation, compared with logistic regression on the two-moons data across seven hidden-layer sizes. | Follows Denny Britz's [tutorial](https://wildml.com/posts/wildml/implementing-a-neural-network-from-scratch/) |
| [Softmax classifier vs neural network](CNN_for_Visual_Recognition.ipynb) | Both models in NumPy on a three-class spiral. Training accuracy goes from 0.49 (linear) to 0.98 (one hidden layer of 100 ReLU units). | Follows the Stanford CS231n [case study](https://cs231n.github.io/neural-networks-case-study/) |
| [Image captioning](End_To_End_Image_Captioning_Project) | VGG16 image features with an LSTM decoder on Flickr8k, plus a Streamlit app. | Follows Jason Brownlee's [tutorial](https://machinelearningmastery.com/develop-a-deep-learning-caption-generation-model-in-python/) |
| [Email smart compose](Email-Smart-Compose) | Sentence completion on the Enron emails, with character-level and word-level encoder-decoder models and GPT-2. | Based on the project in [this article](https://medium.com/@menitishsawant/email-smart-compose-assist-in-sentence-completion-b706269da181) |

## Running the notebooks

Open a notebook in Jupyter or Google Colab. The first three need only NumPy, Matplotlib and scikit-learn. The captioning and email notebooks use Google Drive paths, so change those to your own. The captioning app also needs trained weights (`model_18.h5`), which are not in this repo.
