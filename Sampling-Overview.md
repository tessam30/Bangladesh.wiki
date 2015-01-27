![Administrative Divisions](http://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Bangladesh_divisions_english.svg/450px-Bangladesh_divisions_english.svg.png)  

### Administrative Geography  
Bangladesh is composed of seven divisions, 64 districts, and 488 upazilas. Each division is named after the largest city within the jurisdiction. The latter administrative unit is comparable to the county-level in the United States. See [here][2] for a full summary.

### Sampling notes      
The sample is representative of rural areas in each of the seven divisions of the country plus the Feed the Future zones (italicized) (*derived from [FTF Basline report][1]*):  
1. *Barisal*  
2. Chittagong  
3. *Dhaka*  
4. *Khulna*  
5. Rajshahi  
6. Rangpur  
7. Sylhet  

Around 6,500 households were surveyed using a two-stage stratified sampling design. In stage one, 325 PSUs were allocated to eight strata (7 divisions + FTF zones) using probability proportional-to-size based on the total number of households in each stratum. This step resulted in the following distribution of PSUs:

| Division  | PSU distribution | Households Sampled |
| ------------- |-----: | -----:
| Barisal  | 21  | 700 |  
| Chittagong  | 48  | 960 |   
| Dhaka  | 87  | 1,980 |  
| Khulna  | 27  | 1,020 |   
| Rajshahi  | 29  | 580 |  
| Rangpur  | 27  | 543 |   
| Sylhet  | 36  | 720 |  
| FTF Zone  | 50  |  1000 | 

After selecting the PSUs, the survey team conducted a complete census of the 325 selected villages. From the census list, 20 households were randomly selected and interviews were conducted with male and female respondents from each household.   

The survey started on October 26, 2011. The survey of the FTF zone was completed on November 30, 2011, and the entire BIHS was completed by March 15, 2012.  

### Sampling Weights  
Two sets of sampling weights have been provided with the data (FTF_BIHS_household expenditure_Zihad_2_wq.dta). Use the ```[aw=popweight]``` option in Stata to apply the sampling weights.  
  
For the FTF sample:  
Household weight: wgt_new  
Population weight: popwgt  
 
For the BIHS sample:  
Household weight: hhweight  
Population weight: popweight  
[1]: http://www.usaid.gov/sites/default/files/documents/1867/FTF-baseline-Bangladesh-Final-Report.pdf    
[2]: http://en.wikipedia.org/wiki/Administrative_geography_of_Bangladesh  