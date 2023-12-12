Welcome to the Ranalyser wiki!

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/e0707736-4c84-480a-92cf-a2b0ed2e7a2f width="500" >


# Ranalyser
Ranalyser is support tool for [Rgrains](https://github.com/keitaroyamada/Rgrains). This app allows us to fit statistical distribution or other measurement dataset.

## Usage

### 1. Load data
Ranalyser can be also read CSV data with property names in the first row and data in subsequent rows. There is no limit to the number of columns that can be read.

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/cb6d6f8c-2bba-441f-ba51-aa373d1fa13f width="500" >

### 2. Data acquisition
- *"X axis"*

> - *"Analyse column"*  
Analysis target column. Once a column is selected, a histogram is created according to the bin settings.

> - *"Analysis bins"*  
A histogram is created according to the bin settings. Step means each bin width. The easiest way is to press "Auto adjust". Auto adjust will select the optimal maximum and minimum values.

> - *"Scale"* ["Linear", "Ln", "Phi" (default: "Linear")]  
Scale of X axis. Changing the scale may cause the data to not plot in the displayed range. In that case, press "Auto adjust" or manually adjust "Analysis bins". The definitions of each are as follows. Where x is the input value from the loaded table data and y is shown value. 
> > - *"Linear"*  
$y = x$
> > - *"Ln"*  
$y = ln(x)$
> > - *"Phi"*  
$y = -log2(x*10)$  
Note: $x$ unit is cm.

- *"Y axis"*  
> - *"Count type"* ["Count"　(default: "Count")]
> > -*"Count"*  
This is the recommended setting. Ranalyser creates a histogram based on counts.


### 3. Analyse
#### 3.1. Gaussian mixture model  
When it is assumed that the distribution of the entered data is formed by a mixture of multiple normal distributions (gaussian mixture model), this method can be used. By inputting the number of classes thought to be mixed and clicking 'analyse', the mixing ratio will be calculated. This calculation is performed using MATLAB's built-in function ['fitgmdist'](https://jp.mathworks.com/help/stats/fitgmdist.html). For more details, please refer to the linked page.  
The calculation results will be displayed in the table on the right. Please judge whether the fit is appropriate or not based on the AIC (Akaike Information Criterion), BIC (Bayesian Information Criterion), etc. If the fit is not good, try changing the number of classes. If it still does not good,  it may indicate that the data cannot be represented by a gaussian mixture model.

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/e0707736-4c84-480a-92cf-a2b0ed2e7a2f width="500" >

#### 3.2. Real fit


#### 3.3. Real fit (N Prob)

### 4. Export results
