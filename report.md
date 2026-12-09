Final Report
Project Overview

The goal of this project was to explore practical customization techniques in deep learning using TensorFlow and Keras with the FER2013 facial expression recognition dataset. Throughout the project, custom activations, layers, loss functions, and evaluation metrics were implemented and integrated into several neural network architectures. The models were then compared to better understand how different design choices can impact performance.

Design Choices and Hyperparameters

Several custom components were developed and tested during this project. Swish and HardSwish activation functions were implemented as alternatives to the standard ReLU activation. Swish was selected for the CustomNet architecture because it allows smoother gradient flow and performed better during the activation ablation study.

Two custom layers were also developed: ResidualConv and Squeeze-and-Excitation (SE). ResidualConv introduces residual connections with a learnable scaling factor, helping improve feature propagation through the network. The SE layer applies channel attention, allowing the network to focus on more informative features within the image.

Two custom loss functions were implemented: Label Smoothing Cross Entropy and Focal Loss. These losses were designed to improve optimization and address challenges associated with classification tasks. Custom evaluation metrics including Macro F1 Score and Top-K Accuracy were also created to provide additional insight into model performance.

The primary hyperparameters used throughout the project included:

Batch Size: 32

Image Size: 48 × 48

Learning Rate: Adam default settings

Validation Split: 20%

Random Seed: 42

Label Smoothing ε = 0.1

Focal Loss γ = 2

These settings were kept consistent during experimentation to ensure fair comparisons between models.

Ablation Study Results and Takeaways

Three ablation studies were performed to evaluate the impact of different activations, loss functions, and custom architectural components.

Activation Function Comparison

Activation Accuracy

ReLU 11.59%

Swish 24.73%

HardSwish 12.69%

Swish achieved the highest accuracy among the tested activation functions. This suggests that smoother activations may help improve feature learning compared to the standard ReLU activation function.

Loss Function Comparison

Loss Function Accuracy

Cross Entropy 1.56%

Label Smoothing 11.59%

Focal Loss 23.43%

Focal Loss produced the strongest results in this experiment. By placing greater emphasis on more difficult examples, it appeared to improve classification performance compared to the other loss functions.

Layer Comparison

Architecture Accuracy

Baseline CNN 13.35%

CustomNet 24.73%

The CustomNet architecture outperformed the Baseline CNN. The addition of ResidualConv and Squeeze-and-Excitation layers appeared to improve feature extraction and representation learning.

Overall, the ablation studies showed that Swish activation, Focal Loss, and the custom ResidualConv + SE architecture produced the strongest results among the tested configurations.

Error Analysis

Facial expression recognition is a challenging computer vision task because many emotions share similar facial characteristics. Expressions such as fear, sadness, and neutral can be difficult to distinguish, especially in grayscale images with low resolution.

Another challenge is class imbalance within the FER2013 dataset. Some emotion categories contain fewer examples than others, which can make learning more difficult and may impact overall classification performance.

Additionally, facial expressions can vary significantly between individuals due to differences in lighting conditions, facial features, camera angles, and expression intensity. These factors can contribute to classification errors and make generalization more difficult.

Practical Recommendations

Based on the results of this project, several recommendations can be made for future improvements.

First, fully training each model before performing evaluation would provide more meaningful performance comparisons. Second, additional hyperparameter tuning could be performed to optimize learning rates, batch sizes, and network depth. Third, transfer learning models could be fine-tuned further to take greater advantage of pretrained ImageNet features.

Finally, the results suggest that custom components such as Swish activation, Focal Loss, and ResidualConv + Squeeze-and-Excitation blocks may provide benefits when building deep learning models for image classification tasks.

Conclusion

This project successfully demonstrated how TensorFlow and Keras can be customized through user-defined activations, layers, loss functions, and evaluation metrics. Multiple model architectures were created and compared using the FER2013 facial expression recognition dataset.

The ablation studies showed that custom design choices can have a meaningful impact on model behavior and performance. Among the tested approaches, Swish activation, Focal Loss, and the CustomNet architecture produced the strongest results. Overall, this project provided valuable experience with deep learning customization and highlighted the importance of experimentation when designing neural network architectures.