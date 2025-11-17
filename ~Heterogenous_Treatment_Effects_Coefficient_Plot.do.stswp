
********************************************************************************
* HETEROGENEOUS TREATMENT EFFECTS (HTE) ESTIMATION AND VISUALIZATION TEMPLATE
* 
* Purpose: This template estimates treatment effects by subgroup and creates
*          a coefficient plot to visualize heterogeneity across characteristics
*
* Author: Sahil Nisar
* Date: 11th July 2025
********************************************************************************
********************************************************************************
* NOTES FOR USERS:
*
* 1. Replace Section 1 with your own data loading code
*
* 2. Adjust the regression specification in Section 3 to match your design:
*    - Add control variables as needed
*    - Modify clustering structure
*
* 3. The coefficient being plotted is 'treatment'
*    Update the keep() option if your coefficient has a different name
*
* 4. Add or remove HTE variables by modifying the 'hte_vars' local
*
* 5. Customize plot aesthetics in Section 4 (colors, sizes, labels)
*
* 6. For non-binary HTE variables, you'll need to modify the forvalues loop
*
********************************************************************************
clear all
set more off

********************************************************************************
* SECTION 1: GENERATE SAMPLE DATA
* (Replace this section with your own data loading code)
********************************************************************************

set seed 12345
set obs 1000

* Generate treatment assignment (0 = control, 1 = treatment)
gen treatment = runiform() > 0.5

* Generate individual ID for clustering
gen individual_id = _n

* Generate outcome variable (with treatment effect = 0.05)
gen outcome_var = 0.3 + 0.05*treatment + rnormal(0, 0.2)
replace outcome_var = max(0, min(1, outcome_var))  // bound between 0 and 1

* Generate heterogeneity variables (baseline characteristics)
gen female = runiform() > 0.5
gen married = runiform() > 0.6
gen urban = runiform() > 0.4
gen high_education = runiform() > 0.3
gen has_children = runiform() > 0.5
gen employed_baseline = runiform() > 0.7
gen good_health = runiform() > 0.8
gen asset_owner = runiform() > 0.6

* Generate sampling weights (optional)
gen survey_weight = runiform() + 0.5

* Label variables
label variable outcome_var "Primary Outcome"
label variable treatment "Treatment Assignment"
label variable female "Female"
label variable married "Married"
label variable urban "Urban Residence"
label variable high_education "Post-Secondary Education"
label variable has_children "Has Children Under 15"
label variable employed_baseline "Employed at Baseline"
label variable good_health "Self-Reported Good Health"
label variable asset_owner "Owns Assets"

********************************************************************************
* SECTION 2: DEFINE VARIABLES FOR HTE ANALYSIS
********************************************************************************

* Specify your outcome variable
local outcome_var outcome_var

* List all baseline characteristics you want to test for heterogeneity
local hte_vars female married urban high_education has_children ///
                employed_baseline good_health asset_owner

* Clear any existing estimation results
eststo clear

********************************************************************************
* SECTION 3: ESTIMATE TREATMENT EFFECTS BY SUBGROUP
* 
* This loop estimates the treatment effect separately for each value (0/1)
* of each heterogeneity variable
********************************************************************************

foreach hte_var of local hte_vars {
    
   
    * Loop over binary values of the HTE variable (0 and 1)
    forvalues subgroup = 0/1 {
        
        
        preserve
     
            * Keep only observations where HTE variable equals current subgroup value
            keep if `hte_var' == `subgroup'
            
            * Estimate treatment effect using difference-in-differences specification
            * Adjust this regression specification to match your research design
            reghdfe `outcome_var' treatment, vce(cluster individual_id)
            
            * Store estimation results with a systematic name
            * Format: est_[hte_variable]_[subgroup_value]
            eststo est_`hte_var'_`subgroup'
            
            * Calculate and store control group mean at baseline for reference
            quietly sum `outcome_var' if e(sample) & treatment == 0
            estadd scalar baseline_mean = `r(mean)'
            
            * Store sample size
            estadd scalar sample_n = e(N)
            
            * Add labels for subgroup
            if `subgroup' == 0 {
                estadd local subgroup_label "No"
            }
            else {
                estadd local subgroup_label "Yes"
            }
            
        restore
        
    } // end subgroup loop
    
} // end hte_vars loop

********************************************************************************
* SECTION 4: CREATE COEFFICIENT PLOT
* 
* This section creates a visual comparison of treatment effects across subgroups
********************************************************************************

* Define offset values to prevent overlapping points
local offset_no  -0.12   // offset for subgroup = 0
local offset_yes  0.12   // offset for subgroup = 1

* Create coefficient plot
coefplot ///
    /* Row 1: Female */ ///
    (est_female_0, keep(treatment) rename(treatment=female) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no') label("No")) ///
    (est_female_1, keep(treatment) rename(treatment=female) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes') label("Yes")) ///
    ///
    /* Row 2: Married */ ///
    (est_married_0, keep(treatment) rename(treatment=married) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no')) ///
    (est_married_1, keep(treatment) rename(treatment=married) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes')) ///
    ///
    /* Row 3: Urban */ ///
    (est_urban_0, keep(treatment) rename(treatment=urban) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no')) ///
    (est_urban_1, keep(treatment) rename(treatment=urban) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes')) ///
    ///
    /* Row 4: High Education */ ///
    (est_high_education_0, keep(treatment) rename(treatment=high_edu) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no')) ///
    (est_high_education_1, keep(treatment) rename(treatment=high_edu) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes')) ///
    ///
    /* Row 5: Has Children */ ///
    (est_has_children_0, keep(treatment) rename(treatment=children) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no')) ///
    (est_has_children_1, keep(treatment) rename(treatment=children) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes')) ///
    ///
    /* Row 6: Employed at Baseline */ ///
    (est_employed_baseline_0, keep(treatment) rename(treatment=employed) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no')) ///
    (est_employed_baseline_1, keep(treatment) rename(treatment=employed) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes')) ///
    ///
    /* Row 7: Good Health */ ///
    (est_good_health_0, keep(treatment) rename(treatment=health) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no')) ///
    (est_good_health_1, keep(treatment) rename(treatment=health) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes')) ///
    ///
    /* Row 8: Asset Owner */ ///
    (est_asset_owner_0, keep(treatment) rename(treatment=assets) ///
        msymbol(diamond) mcolor(navy) ciopts(color(navy)) ///
        offset(`offset_no')) ///
    (est_asset_owner_1, keep(treatment) rename(treatment=assets) ///
        msymbol(diamond) mcolor(cranberry) ciopts(color(cranberry)) ///
        offset(`offset_yes')) ///
, ///
    /* Plot options */ ///
    drop(_cons) ///
    xline(0, lwidth(thin) lcolor(gs10)) ///
    ///
    /* Customize y-axis labels */ ///
    coeflabels( ///
        female    = "A: Female" ///
        married   = "B: Married" ///
        urban     = "C: Urban Residence" ///
        high_edu  = "D: Post-Secondary Education" ///
        children  = "E: Has Children Under 15" ///
        employed  = "F: Employed at Baseline" ///
        health    = "G: Good Health Status" ///
        assets    = "H: Owns Assets" ///
    , labsize(small)) ///
    ///
    /* Control display order */ ///
    order(female married urban high_edu children employed health assets) ///
    ///
    /* Y-axis formatting */ ///
    yscale(reverse noline lcolor(gs15)) ///
    grid(between glpattern(solid)) ///
    ///
    /* X-axis formatting */ ///
    xscale(lcolor(gs15)) ///
    xlabel(, labsize(small) labcolor(gs4) tlcolor(gs4)) ///
    xtitle("Treatment Effect Estimate", size(small)) ///
    ///
    /* Legend */ ///
    legend(order(3 "Characteristic = No" 1 "Characteristic = Yes") ///
          rows(1) symxsize(*0.5) bplacement(c) size(*0.6) span pos(6)) ///
    /* Overall plot formatting */ ///
    title("Heterogeneous Treatment Effects by Baseline Characteristics", ///
          size(medium)) ///
    subtitle("Treatment Effect on Outcome Variable", size(small)) ///
    plotregion(lcolor(gs15)) ///
    graphregion(color(white)) ///
    name(hte_plot, replace)

* Export the graph
graph export "hte_coefficient_plot.png", replace width(2400)


	
	
	
	
	
	
	