### 2.1. Dataset
To compare our models' stability and accuracy with the wide range of former studies, we have chosen a training and test dataset originally constructed by Chou and Elrod [5][6]. This dataset contains all membrane protein Amino acids sequences including the amino acids sequence letter. To be more precise, this dataset only indicates the membrane protein amino acids sequences and we have done a series of comprehensive functions to transform it into a numerical dataset. in continuing, we explain all the procedures in detail.
### 2.2. Feature extraction 
Wavelet transform is a robust tool in signal processing, and it could provide us with deep and precise insight into the structure of the signals. Wavelets might be used in analyzing one-dimensional or multi-dimensional signals. The discrete wavelet transform could be calculated by passing through a set of filters. The signals would be divided into two or more signals in the same frequency domain using <br>the low and high pass filters [9]. 
The low pass filter generates the approximate coefficient, and the high pass filter would result in the detail coefficients. 
First, all the protein sequences from the FASTA file (main dataset) were converted to six-dimensional signals. These signals contain the hydropathy scale, polarity, secondary structure, molecular volume, codon diversity, and electrostatic charge. these six- dimensional signals then were used as input data for the wavelet that result in generating approximate coefficient and detail coefficient. our detail coefficients contain 4 different datasets including horizontal, Vertical, and diagonal details.
<br>We calculated seven criteria for approximation and detail coefficients, including maximum, minimum, average, median, standard deviation, Shannon entropy, and signal energy, leading to 28 feature vectors. Moreover, we have taken to account the slope and standard error between three detail coefficients and approximation coefficients due to their effect, which results in six more feature vectors. Moreover, we ultimately employed the wavelength and overall signal energy for each protein, simply creating a feature space of 36. These features were applied due to the following reasons:
The maximum, minimum, median, average, and standard deviation of the signals are the most incredible criteria of every single signal that could be used in signal processing. 
Shannon entropy could measure the uncertainty of a random process. It could be achieved using the following equation: 
<br>
$ X = -\sum \limits_{i=1}^{n} P(x_i )logP(x_i) $   	(2.1)

In which P(xi) is the probability of xi. In a periodic signal, some components would be repeated frequently, which leads to lower Shannon entropy. While this parameter is varied subsequently with various data, it could be a part of a signal's characteristics (Galar and Kumar, 2017).
One of the other principal features of a signal is signal energy. Signal energy could be obtained using the following equation in which g(n) is a discrete signal:

$ E= -\sum \limits_{n=-∞}^{∞} g(n^2) $	  (2.2)

The slope is the feature that indicates the rate of change in a variable. The slope of a curve y = f(x) at point P could define as the slope of the tangent at point P. Many applications could be solved by calculating the slope since it tells us the rate of change at a particular instant. The below equation could define the slope.

$ m=  \frac{Δy}{Δx}= \frac{y_2- y_1}{x_2- x_1}$	(2.3)

The standard error of the estimated slope (gradient), under the assumption of residual normality, is the other feature that could be taken into account and calculated using the following equation.

$ SE=  \frac{σ}{\sqrt{n}} $	(2.4)
<br>In this equation σ is the sample standard deviation and n is the number of samples.

<br>
Regarding the following comprehensive information, our Columns include   '1-  Label',  2- 'Max Approximate Coef',  3-  'Max Horizontal Detail', 4- 'Max Vertical Detail', 5- 'Max Diagonal Detail',  6- 'Min  Approximate Coef', 7- 'Min Horizontal Detail', 8- 'Min Vertical Detail',   9- 'Min Diagonal Detail',10- 'Avg Approximate Coef', 11- 'AVG Horizontal Detail', 12- 'AVG Vertical Detail', 13- 'AVG Diagonal Detail', 14- 'Median Approximate Coef',  15-  'Median Horizontal Detail', 16- 'Median Vertical Detail',  17- 'Median Diagonal Detail', 18- 'STD Approximate Coef', 19-  'STD Horizontal Detail', 20- 'STD Vertical 21- Detail',  'STD Diagonal Detail',   22- 'Entropy Approximate Coef', 23-  'Entropy Horizontal Detail', 24- 'Entropy Vertical Detail', 25- 'Entropy Diagonal Detail',  26-'Energy Approximate Coef', 27-  'Energy Horizontal Detail',   28- 'Energy Vertical Detail', 29-  'Energy Diagonal Detail', 30- 'Slope LH toward LL', 31-'Slope HL toward LL',  32- 'Slope HH toward LL',  33- 'STD Slope LH toward LL', 34- 'STD Slope HL toward LL', 35-'STD Slope HH toward LL', 36- 'Wave Length' 37-  'Overall Signal Energy'

### 2.3. Classification model
establishing the predictive model is of vital importance to every theoretical predictive model. To eradicate overfitting, we have considered random forests for this study. The random forest has been applied based on various advantages. Thanks to the random forest classifier, overfitting would never happen [10];
After establishing the model, it should be evaluated with a series of tests, accordingly; in this step, we have evaluated our model with self-consistency, jack-knife (leave one out), 10-fold cross-validation, and independent dataset. Figure.2 shows the running model in brief.
![download](https://user-images.githubusercontent.com/48170643/212435538-02a3bf0a-fa78-4b71-88ea-9bc95f00e0ed.png)
<center>Figure.2. Our proposed algorithms in brief</center>


