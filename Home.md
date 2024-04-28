Welcome to the Ranalyser wiki!

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/e0707736-4c84-480a-92cf-a2b0ed2e7a2f width="500" >


# Ranalyser
Ranalyser is support tool for [Rgrains](https://github.com/keitaroyamada/Rgrains). This app allows us to fit statistical distribution or other measurement dataset. Ranalyser calculates the mixing ratios of the distribution based on the information of the end-members and the model. The results are shown as percentages in 'contribution' in the table. However, Ranalyser only returns the calculation results. Therefore, please evaluate the mixing ratios carefully."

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
The calculation results will be displayed in the table on the right. Please judge whether the fit is appropriate or not based on the AIC (Akaike Information Criterion), BIC (Bayesian Information Criterion), etc. If the fit is not good, try changing the number of classes. If it still does not good,  it may indicate that the data cannot be represented by a gaussian mixture model. The options are available in [Advanced settings > analysis settings].

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/e0707736-4c84-480a-92cf-a2b0ed2e7a2f width="500" >

#### 3.2. Real fit
This method can be used when all the source end-members are clearly identified. It calculates the mixing ratios using the distributions of the end-members, so they do not need to be normal distributions. 　

First, load the data of the end-members. Press "Load endmembers" and read a CSV where each end-member is entered in separate columns. 　

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/53416c6f-8981-4e0d-a8ff-e63670001a0a width="100" >

Then, press "Analyse" and Ranalyser fits using MATLAB's built-in function '[fmincon](https://jp.mathworks.com/help/optim/ug/fmincon.html)' to minimize the  sum of squares of the difference between the model and each bin. The fit results will be displayed in the table on the right. First, check if the results have converged, and then evaluate the model based on criteria such as the RMSE. The options are available in [Advanced settings > analysis settings].

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/49a18e64-32b2-42fb-bb4f-5844b64d98e0 width="500" >

#### 3.3. Real fit (N Prob)
This method can be used when the end-members are clearly identified and follow a normal distribution. End-members are loaded by pressing 'Load endmembers' and reading the mean and standard deviation from a CSV.  

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/32f4ffb1-137d-432b-9bc4-b1ca73350e96 width="200" >

Based on this information, fitting is performed using '[fmincon](https://jp.mathworks.com/help/optim/ug/fmincon.html)' to minimize the sum of squares of the differences between each bin and the model, thereby calculating the mixing ratio.

<img src=https://github.com/keitaroyamada/Ranalyser/assets/146403785/dd738950-b810-4eae-bb25-12cf4ca29e4b width="500" >

### 4. Export results
The calculation results can be exported as a CSV file. Select the table you wish to save from 'table type', and click 'save shown table' to save it as a CSV.

### 5. Test
Ranalyser can perform tests from 'test' menu. The supported tests are as follows.
* _**1 sample KS test**_  
The KS test performs a test on the currently displayed data using [Kolmogorov–Smirnov test](https://jp.mathworks.com/help/stats/kstest.html) at a 5% significance level. This method can verify whether the distribution is normal.

* _**2 sample MWU test**_  
The MWU test performs a test at a 5% significance level using [Mann–Whitney U test](https://jp.mathworks.com/help/stats/ranksum.html) on two selected data from the loaded table data. This method can verify whether the two distributions are derived from the same population.

