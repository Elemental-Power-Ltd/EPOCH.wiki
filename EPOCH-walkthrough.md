This walkthrough assumes that you have instances of all the EPOCH services running but with no existing site data for the example site in the database. If that is not the case, please read the set-up [Wiki](https://github.com/Elemental-Power-Ltd/EPOCH?tab=readme-ov-file#epoch-elemental-power-optimiser-with-clean-heat). 

This example demonstrates how to use EPOCH for analysis of a single site.

# Data Preparation
## Add Site

First you must enter site data.

On the "Generate Dataset" tab, click “Add new” button and add the following data to form:

<img width="940" height="1017" alt="image" src="https://github.com/user-attachments/assets/f606687d-5b84-46e0-9ef5-0761087e4bf1" />

Then click “Add site” button and click "Next". 

## Upload Meter Data

Click “Select existing” select “Community_centre_example” and click next.
 
<img width="942" height="577" alt="image" src="https://github.com/user-attachments/assets/450336de-74c4-4199-adaf-83a34edc279d" />

Upload the [example gas .csv data](https://github.com/user-attachments/files/25214507/community_centre_gas.csv) by selecting the file from its local folder and then clicking “upload”. We strongly recommend any new meter data is uploaded in exactly [this format](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/Data-Upload-and-Sources).

<img width="940" height="530" alt="image" src="https://github.com/user-attachments/assets/34cf4c35-83f9-44e0-910e-733f4062d1eb" />

Upload the [example electricity .csv data](https://github.com/user-attachments/files/25214564/community_centre_elec.csv).
Note this must be at least for some of the same baseline time period as the gas data, with the period of overlap a whole calendar year.
 
<img width="940" height="592" alt="image" src="https://github.com/user-attachments/assets/600cf5fc-9515-48dc-959e-20eb598c08a6" />

Take good care not to mix up gas and electricity baseline data. This can easily result in data that looks credible for each but gives very erroneous analysis!

## Add Solar Locations

Next, add the solar locations. We recommend free tools such as Open Solar or Easy PV to determine these parameters for your sites.
Data for “West roof”:

<img width="940" height="780" alt="image" src="https://github.com/user-attachments/assets/ecbeaf06-401e-4115-9b59-0a544aa1b007" />
 
Be sure to click “add solar location” each time.

Data for “Shallow South Roof”:
 
<img width="940" height="791" alt="image" src="https://github.com/user-attachments/assets/a58cbfb4-599b-4f4a-bc61-b279ac1196e4" />

Data for “Steep South Roof”:

<img width="940" height="774" alt="image" src="https://github.com/user-attachments/assets/86717193-6f23-4d3b-b315-9cfc1f993428" />
 
Data for “East Roof”:
 
<img width="940" height="776" alt="image" src="https://github.com/user-attachments/assets/6846f25d-2e27-4760-9886-4b6aff55c7b4" />
 
## Configure Site Baseline

Next configure the site baseline parameters as below:

<img width="880" height="1415" alt="image" src="https://github.com/user-attachments/assets/14563a93-597e-4e41-aba1-7b6f7b51e342" />

Be sure to toggle on “incumbent” in all of the baseline assets, as this tells the EPOCH simulator that the baseline equipment has already been paid for and installed. For simplicity, in this example, we assume that the incumbent equipment is new, (that is, age 0 years), but at real sites it is essential to understand the age and lifetime of existing equipment for accurate NPV calculations. The NPV calculation accounts for like-for-like replacement cost at the end of lifetime where the lifetime falls within the NPV time horizon, or the residual value if the lifetime is beyond the time horizon. This includes equipment in the baseline. To exemplify: it is important to account for the fact that even in the baseline case you must replace a gas boiler with like-for-like at the end of its lifetime to continue business as usual.
Alternatively, you can upload the .json file with all the baseline parameters described. Note that baseline parameters can also be downloaded as a human readable .json file.
Be sure to click “add site baseline” before clicking next. 

## Upload PHPP and set feasible interventions

Finally, there is the option to upload the PHPP (Passive House Planning Package) Excel file for this site. Note that your PHPP file name must not have spaces – only underscores. Currently PHPP 10.3 is supported, but you must own a license to use this proprietary tool, this can be purchased from the Passive House Institute https://passivehouse.com/en/home/planning-tools/.

<img width="940" height="464" alt="image" src="https://github.com/user-attachments/assets/88ae0614-9611-4d01-85a8-98a2b26bf6ce" />

For the purposes of this walkthrough example we have created an Excel file:
[Community_Centre_PHPP_demo.xlsx](https://github.com/user-attachments/files/25214655/Community_Centre_PHPP_demo.xlsx) that parses the relevant data in the same way as the original PHPP Excel model. Upload this now.

In the likely event you don’t have a PHPP excel file initially – this step can be skipped and there will be no fabric intervention indexes generated and associated costs.
The building PHPP sets the baseline building fabric performance and must be completed by a qualified surveyor to ensure accurate data. The survey process must also determine which fabric interventions are feasible and compatible with the specific building, both individually and in combination. This allows for calculation of all individual feasible fabric interventions and their compatible combinations. Each combination of fabric intervention leads to a separate reduced thermal load profile calculated from the baseline and commensurate reduction in heat loss. These combinations of feasible interventions are denoted by “fabric intervention” index. CAPEX costs for fabric are currently calculated on square meterage basis and not editable in the cost model.

The combinations to consider are set in the next step. Options should only be selected in this step if a PHPP survey has been completed and recommended fabric options are available.
Select: 

* 	Cavity Wall Insulation (Full Fill)
* 	Insulation to Ceiling Void
* 	Replacement External Windows 

<img width="654" height="752" alt="image" src="https://github.com/user-attachments/assets/a6ae791a-321b-4ead-9b7f-a0e380fb5abe" />


And click “Set Interventions”

## Generate Dataset

Now “Generate Dataset” for a year’s worth of baseline data in 2022 as shown:

<img width="940" height="730" alt="image" src="https://github.com/user-attachments/assets/9ea1ee35-1dab-49ee-9a84-c5d42d8ac349" />

This last step can take a few minutes. You can monitor progress by seeing the queue of tasks reduce. 
 
<img width="794" height="1454" alt="image" src="https://github.com/user-attachments/assets/5b515f1d-2dfe-4e36-826a-51089d35c45d" />

Once the queue is empty the GUI will look like this again:

<img width="940" height="806" alt="image" src="https://github.com/user-attachments/assets/66e5ef39-051f-495e-8a88-5f577ab6edf3" />

## View Site Data

Next, verify that there is site data associated with this site in the database. If the Generate Dataset process is run again with new data on the same baseline period, the latest data will supersede the old data in the database. 
Go to the “Sites” tab, select “Community_centre_example” and click on “view site data”. Different windows of data are available. For example, this is 7 days’ worth of half-hourly data.

<img width="940" height="843" alt="image" src="https://github.com/user-attachments/assets/629dc1c0-1afa-45cb-aa2e-fb0e025d05ca" />


Scrolling down on this tab you can inspect all the input data:

• Solar yield time series for the four input array locations, kWh/kWp,
• Four example import tariffs £/kWh varying by timestep:
 
<img width="1390" height="793" alt="image" src="https://github.com/user-attachments/assets/e929f188-b203-4340-bc3b-388e20cf58c8" />

• Site location air temperature,
• Grid CO2e intensity over the time period:

<img width="940" height="393" alt="image" src="https://github.com/user-attachments/assets/da8a4936-54a5-4d47-b80c-30d3a505c671" />
 
And the components that make up the baseline equipment / assets.
 
<img width="940" height="253" alt="image" src="https://github.com/user-attachments/assets/b732e70c-2668-41f1-a811-f7f29bd525eb" />

The “Bundle Hints” contain all the relevant data associated with this baseline Data Bundle. Note the indexing convention in each case begins at 0 not 1.

<img width="940" height="826" alt="image" src="https://github.com/user-attachments/assets/f72890ce-8c36-4db9-97d1-1f54eee0bfc5" />

In each case, the relevant .json data can be accessed by clicking the curly braces { } in the top right corner: 

<img width="940" height="336" alt="image" src="https://github.com/user-attachments/assets/6aa3a6ce-7f30-4ef1-b109-c91fde31c627" />

The “Bundle_id” is useful for adding/modifying the bundle baseline data through the GUI API.

## Defining a Cost Model

Our baseline data is almost complete and ready to run simulations. However, as a final initialisation step we need to perform some cost modelling to allow for calculation of the CAPEX and OPEX of the baselines and scenarios. A “Default Costs Model” is already created, based and in the database based on broad UK market data in 2025. This model can be selected and edited here from the Simulate and Optimise tabs.
Go to the “Costs tab” and from the “Edit Cost Model” pane select “Default Cost Model”

<img width="940" height="355" alt="image" src="https://github.com/user-attachments/assets/7a70a608-3c15-44da-a583-709dfa5b8221" />
 
From here, you can adjust the fixed costs and piecewise linear scaling of the different items of plant for both CAPEX (capital / upfront expenditure) and OPEX (annual operational expenditure). For example, clicking on CAPEX and PV panels allows adjustment of the costs for the various aspects PV panel installations. Adjusting the cost model can be useful if you are a local installer and have an accurate idea of what each installation will cost for a customer at a site or you are working closely with an installer. 
 
<img width="772" height="1258" alt="image" src="https://github.com/user-attachments/assets/2449a0ce-a962-4d54-b47a-e06066aba696" />

Stick to the default costs for this example. In the “Edit Model” screen, enter “Default Cost Model” and click “Save Cost Model”.
Alternatively the default cost model can be selected from the Simulate and Optimise tabs.

# Running Simulations

Now you should have all the required data to begin running simulations and optimisations. 
Run a single scenario Simulation by going to the “Simulate” tab. Select the site and click next.

<img width="940" height="254" alt="image" src="https://github.com/user-attachments/assets/d85b8abe-b3fa-4513-9059-9a09f4b3d055" />

The baseline component data is automatically loaded into the simulation and marked as “incumbent” as this was configured in the baseline.
To begin with we simply run a baseline simulation to verify the baseline data has been entered correctly. 
Select the cost model created in the previous step at the bottom of the window.

<img width="940" height="253" alt="image" src="https://github.com/user-attachments/assets/4fc84afa-b64a-44ca-a090-35734990356a" />

Then click “Simulate”. 
Since the “Scenario simulation” is exactly the same as the “Baseline simulation” all the scenario metrics will be zero in the Overview Tab:

<img width="940" height="477" alt="image" src="https://github.com/user-attachments/assets/e699df2b-7a01-4ca2-bbeb-329c9fbf8850" />

This confirms that since no investment or other change has been made, there is no difference against the baseline in terms of financial or carbon metrics. The “Overview” tab presents relative metrics (i.e. scenario compared against baseline) that you may want to optimise for. A full explanation of all EPOCH metrics and their calculation methodology can be found [here](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/EPOCH-Outputs#metrics).
It is possible to confirm that the baseline is the same as the simulation in the additional tabs that offers further detail on absolute metrics.
On the Electricity tab the scenario metrics are the same as the baseline metrics:

<img width="940" height="372" alt="image" src="https://github.com/user-attachments/assets/d5c0a287-5fa7-47c3-b4dd-aeb31a95af31" />

On the Heat tab the scenario metrics are the same as the baseline metrics:

<img width="976" height="385" alt="image" src="https://github.com/user-attachments/assets/5b89cb77-3af0-4a64-bf62-d1eba83720e6" />

On the Meter Tab, the OPEX & Revenue of the scenarios are the same as the Baseline.

<img width="940" height="309" alt="image" src="https://github.com/user-attachments/assets/9f8d82b7-fcfe-4006-b430-38d79b5526f5" />

The financial metrics are all zero with the exception of the two NPVs (Net Present Values): in these cases the scenario NPV is the same as the Baseline NPV. (The Baseline NPV is negative due to the baseline OPEX and like-for-like equipment replacement cost being greater than revenue and equipment residual value over a ten-year time horizon. The baseline annual cashflow only incurs OPEX and has no revenue.)
 
<img width="940" height="368" alt="image" src="https://github.com/user-attachments/assets/3dbb8c9e-d031-4bea-b1f0-f6c678bee920" />

On the Carbon tab, the scenario carbon metrics are the same as the baseline metrics. Scope 1 emissions are high because the baseline and scenario both use gas for onsite heating. 

<img width="940" height="304" alt="image" src="https://github.com/user-attachments/assets/0775baa6-58bd-42d3-8a77-fd39e3d3bde8" />

Total CAPEX is zero:

<img width="940" height="231" alt="image" src="https://github.com/user-attachments/assets/72a1ba77-348d-4f1e-baa8-431d8d345749" />
 
Scenario Tab parameters are the same…

<img width="940" height="523" alt="image" src="https://github.com/user-attachments/assets/5da44e2a-45a5-4acf-a23c-7c22fe46e263" />

…as the baseline parameters.

<img width="940" height="514" alt="image" src="https://github.com/user-attachments/assets/1a97bd2c-30e5-46b5-b7e9-2bb455673bfb" />
 
Clicking on the “Show Analysis” button will show you a stacked bar chart of all the half hourly site energy flows for that scenario. Initially just the electrical flows are shown for the first day.  
 
<img width="940" height="469" alt="image" src="https://github.com/user-attachments/assets/bbb26a32-8d3f-4f48-b7df-e533355a839b" />

You can add heat flows by clicking “Show all” in the data set drop down to the right of the plot:
<img width="940" height="426" alt="image" src="https://github.com/user-attachments/assets/8ec6d102-3a12-4e80-9881-8e9942bf4c04" />

As for most sites, in the heating season heating demand kWh exceeds electricity demand kWh considerably.
Up to a years’ worth of data can be displayed. Increase the data window length to 7 days:
 
<img width="940" height="490" alt="image" src="https://github.com/user-attachments/assets/2403f045-3781-418a-b39a-73b4b7f43bfc" />

Notice that the electrical load significantly increases during office hours as we leave the holiday season.
As we leave the heating season, later in the year the heat demand reduces.

<img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/7d24282e-68bc-44aa-ae1f-f14304380c20" />

Viewing a full year’s worth of baseline data, the heat demand is much reduced over the summer months. As the baseline gas consumption data suggests, there is still significant heating demand in the summer overnight as the air temperature drops, suggesting this building’s heating system thermostat is on a constant setting all year round. 

Next, let’s simulate a scenario making a single change to the import tariff. 
Recall from the “Sites” tab that the baseline scenario tariff index 0 is fixed at 27p/kWh. 
 
<img width="908" height="681" alt="image" src="https://github.com/user-attachments/assets/3fee1fba-94ad-4f93-aa9d-69bc826cc865" />

We will add in a PPA style tariff linked to a long term contract with a renewable generator (tariff index 3) at 18p/kWh.

<img width="839" height="452" alt="image" src="https://github.com/user-attachments/assets/e09e9ef1-e1d9-4ede-af8e-da8d933e63de" />

Let’s try running a simulation scenario where we change the import tariff.
Going back to the Simulate tab, in the “Grid” card, change “Tariff Index” from 0 to 3. 
 
<img width="807" height="704" alt="image" src="https://github.com/user-attachments/assets/2e393ffc-8bef-45e7-8717-564efd0dc25d" />

Reselect the default cost model and click “Simulate”. This will run a scenario with the PPA tariff index against the baseline. 
In the Overview Tab, we begin to see some interesting metrics. Whilst there is no CAPEX associated with this scenario, we are now saving money, due to the reduced cost of imported electricity against the baseline. Therefore the “Operating Balance” is positive £400 and the NPV balance is also positive because the scenario is more economically favourable than the baseline.
 
<img width="990" height="484" alt="image" src="https://github.com/user-attachments/assets/61f79c32-5007-450e-a342-1265b8d9045d" />

In the meter tab, the change in import cost is reflected in a £400 annual saving in Operating Costs.

<img width="981" height="412" alt="image" src="https://github.com/user-attachments/assets/bb514053-f382-4adf-bbc0-0d3ff010e4b6" />

And this saving translates to a NPV Balance of £4,100 (that is, (-44,400) -  (-48,300)). In other words, the economic outlook over 10 years (cash basis, 0% discount rate) of the scenario is better than the baseline. 

<img width="975" height="475" alt="image" src="https://github.com/user-attachments/assets/a45c9f61-42d3-45c1-bff8-b49dff723e40" />

Next let’s simulate installing some solar panels against the baseline. Click the “back” button and change the tariff index back to zero. Click the solar panels icon at the top of the GUI such that a Solar Panel card appears below. 
 
<img width="940" height="1058" alt="image" src="https://github.com/user-attachments/assets/8e2e9f6b-acc2-43b1-a4cd-3eec63c830f8" />

We will simulate an array on the Steep South Roof of the building. Recall from the “Bundle Hints” Renewables section that this is array is yield index 2 in the “#” columm.  

<img width="940" height="230" alt="image" src="https://github.com/user-attachments/assets/e8d3f438-b9c0-4802-be7a-8fe329a1af3d" />

It is helpful to have the “Site Data” tab open in a separate browser window to refer to as you input simulation data, particularly taking care to match the correct indices.
Let’s simulate 5 kWp panels at this location which is the maximum array size this area of roof will fit. Fill in the following data on the Solar Panels card.

<img width="614" height="1133" alt="image" src="https://github.com/user-attachments/assets/6f20d8ce-3613-4bfd-9273-98257968d451" />

Select the default cost model and click “Simulate”.
Now that 5 kWp of solar panels are added there is some CAPEX associated with the scenario (£9.9k).  Since this saves ~£800 a year it takes just under 13 years to pay this investment back.

<img width="940" height="488" alt="image" src="https://github.com/user-attachments/assets/1d00c529-c324-4022-9594-a4e40032da6a" /> 

Looking at the electricity tab, the benefit of the solar panels is clear: 

<img width="940" height="476" alt="image" src="https://github.com/user-attachments/assets/89f6c680-9d82-4563-a827-c3d50470d288" />
 
•	Only 2,800 kWh of electricity are imported in the scenario vs 5,100 kWh in the baseline
•	Additionally, 3,200 kWh of electricity are exported.

Looking at the Meter tab, the £800 positive operating balance comprises of £600 avoided import costs and £200 export revenue.

<img width="940" height="415" alt="image" src="https://github.com/user-attachments/assets/f6bd0719-e9d8-4c4c-b6dc-08d6f92fd7d1" />

Clicking on “Show Analysis” and electrical variables for 7 days, we can see that the solar generation in yellow sometimes exceeds the building load, even in January. 

<img width="940" height="417" alt="image" src="https://github.com/user-attachments/assets/c6a6ddec-39d3-4a4c-858c-b027013f8940" />

Next, let’s investigate the impact of Battery storage by adding a battery to the upgrade scenario. 
Press the “back” back button to set up on new simulation on the “simulate” tab.
Making sure the 5 KWp solar panels are still part of the scenario, add a Battery Energy Storage System (BESS): 
 
<img width="940" height="754" alt="image" src="https://github.com/user-attachments/assets/e8acd6e1-9664-485c-8151-4a0025345cc9" />

With the following parameters:
 
<img width="622" height="1320" alt="image" src="https://github.com/user-attachments/assets/d2ef92e8-adf4-42e8-b905-dd3871ae1b94" />

And run the simulation. 
Adding storage for this site significantly degrades the overall business case. The increased CAPEX leads to a longer payback period, smaller NPV balance and lower ROI. 

<img width="940" height="483" alt="image" src="https://github.com/user-attachments/assets/be7cdcb7-3ff1-4ece-876c-e9263db17592" />
 
Additionally total carbon savings in this scenario are slightly lower than without the BESS as less electricity is exported. These reduce the level of zero carbon electricity exported from the site that displaces grid mix electricity.
If we look at 30 days’ worth of simulation in January, we see that the BESS is under-utilised in this scenario. The battery charging and discharging actions are shown in purple. It is worth recalling that we are operating under the baseline of a fixed flat tariff 27p/kWh and a simple self consumption battery control algorithm. Other tariffs and battery control algorithms will change the economic payback of the BESS considerably. Additionally the operations at this site and commensurate electricity load are well aligned to daylight hours reducing the economic benefit of battery storage to boost site self consumption.

<img width="940" height="389" alt="image" src="https://github.com/user-attachments/assets/a712f79b-358d-4d15-8687-696ca3d7f4ad" />

# Optimising

Now let’s use the Optimise tab to find the optimal combination of Solar, BESS and Heat Pumps from an emissions and cost perspective for this site.
Select the “Optimise” Tab.

<img width="940" height="486" alt="image" src="https://github.com/user-attachments/assets/52e7aa23-f934-4067-984e-86b13276e2b9" />

Enter a task name for the Optimisation service: “Community_centre_example_solar_bess_optimisation” and make sure the window of analysis is the same as the baseline data 1/1/2022 – 1/1/2023. Under Objectives select “Total Carbon Savings” and “NPV Balance”. Note there are many objective metrics for which the optimiser can be run, but we believe these two generally give the best balance between Carbon emissions savings and long-term economic gain. 
Under “Add site”, add Community_centre_example. (More sites can be added as part of an overall portfolio optimisation.)
Select the drop down for “Community_centre_example” to configure the search space for this site.

<img width="940" height="400" alt="image" src="https://github.com/user-attachments/assets/d12a4469-65dc-41bd-9482-61089b231852" />
 
At this stage, we will specify which simulation scenarios to run against the baseline. Broadly, this consists of which components to consider and their parameter ranges. 
-	Retain the building, Grid and Gas Heater elements as they are presently configured. It is important to have these incumbent assets in any scenario otherwise the scenario simulation will not be valid – e.g. no source of heating to supply the heat load leading to a shortfall. 
-	For now we will not examine the impact of any other tariffs on the business case. 
-	Select the small plus sign (add item) to add a solar Panel element to the search space, so that PV arrays on the East Roof in sizes of 0-5 kWp in 1 kWp increments will be considered.

* 	Delesect Mandatory Component (we want to give the optimiser the option of not placing any panels at this location)
* Minimum capacity = 0 
* 	Maximum capacity = 5
* 	Step = 1
* 	Yield index = 0
* 	Deselect incumbent

<img width="394" height="1086" alt="image" src="https://github.com/user-attachments/assets/771e432e-d483-46ef-bbd5-7122fe0bade6" />


-	Add a solar Panel element to search through PV arrays on the Shallow South Roof in sizes of 0-9 kWp in 1 kWp increments
* 	Delesect Mandatory Component
* 	Minimum capacity = 0 
* 	Maximum capacity = 9
*	Step = 1
* 	Yield index = 1
* 	Deselect incumbent

<img width="416" height="1116" alt="image" src="https://github.com/user-attachments/assets/7430a6c0-0f8b-4d25-aaaa-b894de864f79" />
 

-	Add a solar Panel element to search through PV arrays on the Steep South Roof in sizes of 0-5 kWp in 1 kWp increments
* 	Delesect Mandatory Component
* 	Minimum capacity  = 0 
* 	Maximum capacity = 5
* 	Step = 1
* 	Yield index = 2
* 	Deselect incumbent

<img width="374" height="1078" alt="image" src="https://github.com/user-attachments/assets/e1d97a6a-f8be-4336-936e-c2311a18fd17" />

-	Add a solar Panel element to search through PV arrays on the West Roof in sizes of 0-4.5 kWp in 0.5 kWp increments
* 	Delesect Mandatory Component
* 	Minimum capacity  = 0 
* 	Maximum capacity = 4.5
* 	Step = 0.5
* 	Yield index = 3
* 	Deselect incumbent
 
<img width="391" height="1197" alt="image" src="https://github.com/user-attachments/assets/072c3c1e-90b2-4edd-9e04-5f1f97c3c053" />

Add an Energy Storage Element that will sweep through a BESS of various energy and power capacity combinations.

- Capacity 
* Min = 2 kWh
* Max = 20 kWh
* Step = 2 kWh

- Charge Power
* Min = 2 kW
* Max = 20 kW
* Step = 2 kW

-Discharge Power
* Min = 2 kW
* Max = 20 kW
* Step = 2 kW

For the default cost model, the BESS module CAPEX scales with energy capacity (kWh) and the BESS PCS costs scale with the maximum of the charge or discharge power (kW). EPOCH’s ability to simulate asymmetric BESS charge and discharge parameters can be useful to understand some specialised industrial applications (for example with a constrained grid connection for BESS peak shaving you might want a low charge power and high discharge power). However, to attribute accurate costs, detailed design and modelling will usually be required to understand the most suitable inverter type and sizing, in combination with the BESS module(s), solar installation and the site electrical AC and DC architecture.

Battery Mode = “Consume”
This simple control mode attempts to maximise onsite self-consumption by buffering any time misaligned generation and electrical load and so minimising necessary grid import and export. The economic driver for this is the generally safe assumption that imported electricity costs much more than revenue for exported electricity. 
An additional experimental algorithm called “Consume Plus” is available which tops up the battery to a certain percentage when the time dependent tariff falls below a much than lower average 24 hour rate, in addition to boosting self-consumption. With “Consume_plus” It is nuanced decision of what percentage threshold to top up, and the tariff threshold. This is because without accurate solar and load forecasting, there can often be an opportunity-cost to topping up the battery with cheap energy from the grid from losing out to free surplus energy from onsite renewables later.  The current parameters associated with CONSUME_PLUS are fixed but can be modified in the EPOCH C++ source code.

-Initial Charge 
* Max = 0 kWh
* Min = 0 kWh
* Step = 0 kWh
The initial BESS state of charge can also be selected which becomes significant for much shorter battery simulations.

<img width="324" height="1454" alt="image" src="https://github.com/user-attachments/assets/679c12e1-5c96-42f6-8d40-f9de9be35be6" />

Finally make sure the default cost model is selected in the bottom drop down.

<img width="940" height="155" alt="image" src="https://github.com/user-attachments/assets/514afeea-e9ea-47de-8463-ad3f0817934d" />

With the search space configured, it’s time to run the optimisation. Click “Run Optimisation” button at the bottom of the page.
 
<img width="940" height="84" alt="image" src="https://github.com/user-attachments/assets/e492ae2c-d7f9-4806-8756-237d822c7509" />

and then you should be taken to the “Results” tab. Initially you will see this as the optimisation service considers the necessary scenarios in the search space. Your named task should be at the top of the queue followed by any previous tasks.

<img width="940" height="344" alt="image" src="https://github.com/user-attachments/assets/b1ff3433-14fc-41f0-997c-340ec4885717" />
 
When the optimisation is complete you will see this:

<img width="940" height="182" alt="image" src="https://github.com/user-attachments/assets/00c1306c-401e-4bcc-b472-de5c926c695d" />

Click on the right hand arrow under number of results to see your results. 

<img width="940" height="197" alt="image" src="https://github.com/user-attachments/assets/0c1a1d3d-0e7f-4e4b-ab5c-9f95ed46123a" />
 
A selection of three optimal results in the Pareto front are automatically summarised:

<img width="985" height="828" alt="image" src="https://github.com/user-attachments/assets/4df8a299-6272-4eef-92c5-14206c710c9a" />

•	Best Carbon Savings, (total emissions saving against the baseline) 
•	Best Return on Investment (the reciprocal of scenario payback horizon in years)
•	Best Cost savings (the highest annual operating cost savings of scenario vs baseline)

Clicking on “More Info” shows the search space. For example, for this one site concentrating on solar and BESS the optimiser has intelligently searched through 3.6 million possible combinations of parameters.
 
<img width="940" height="336" alt="image" src="https://github.com/user-attachments/assets/ffde1d44-e738-4dd3-98a7-81570f4b1751" />

It is important to appreciate that when optimising for more than one objective, a trade-off is necessary. The user must decide which scenario has the most favourable trade off. 
Clicking on “View all results” shows different ways in which this trade off can be effectively balanced. Formally this is called a Pareto Front, solutions for which no one objective metric can be further improved without degrading the other(s).

<img width="591" height="889" alt="image" src="https://github.com/user-attachments/assets/517d3cd8-6ce8-45f4-961e-cfef15117b14" />

Each solution scenario can be re-run as a simulation for and then independently analysed further. Click on the right-hand arrow under the first solution, 
 
<img width="613" height="397" alt="image" src="https://github.com/user-attachments/assets/320e66ad-db22-4827-9a90-ff9a55401809" />

then scroll to the bottom to “Site Results” and the “i” button under the solution column.
 
<img width="640" height="122" alt="image" src="https://github.com/user-attachments/assets/6e57803b-b978-4ac5-a18c-5d64d8924e77" />

This will present more information about that scenario as also seen in the simulation tab.

<img width="940" height="736" alt="image" src="https://github.com/user-attachments/assets/6b05c2ad-cb87-455a-a4d4-63b6c1bdf01b" />

From here, the .json that defines the specific scenario simulation can be downloaded “Download Taskdata”. This is useful if you want to run this individual simulation again in the “Simulate” tab.
Additionally “Analyse Results” will run the simulation again.
Clicking on “Show Analysis” will show the yearly timeseries of energy volumes in a stacked bar chart. Additionally various line plots can be produced here for any time window and up to simulation variables compared in each pane. Finally the complete underlying timeseries data for the scenario can be downloaded in .CSV format via the “Download CSV” button at the bottom of the page.

<img width="940" height="341" alt="image" src="https://github.com/user-attachments/assets/f37f7172-7e69-4476-a104-cefd0c8bc7fa" />
 
Next, let’s explore the optimum Heat Pump within this search space, considering tariffs and fabric options. Electrification of heat is the only way to reduce onsite scope 1 emissions but is economically challenging due to the high CAPEX and the present cost of electricity vs gas in the UK.
Heading back to “Optimise” tab, make the following changes to the search space configuration:
Rename the task “Community_centre_example_solar_bess_HP_optimisation”
-	Deselect the Gas Heater. (Most net zero funding does not permit any incumbent fossil fuel heating so we don’t want any gas heating to be considered as part of the search space. That said, different combinations of hybridised gas & ASHP systems may be considered if this is left selected.)
-	Under “Settings” select “Use Boiler Upgrade Scheme” (this automatically discounts the HP CAPEX by £7500 in line with the present government grant)

<img width="940" height="622" alt="image" src="https://github.com/user-attachments/assets/21768455-b050-425c-86f9-44ee5575b5c0" />

 
-	Select a Heat Pump element and configure with the following parameters:
- Mandatory Component = selected (we only want scenario with Heat Pumps to be considered. With no gas heater available without the Heat Pump there will be a heating shortfall)
-	Heat power
* Min = 10 kWth
* Max = 45 kWth
* Step = 2 kWth
The optimiser automatically rejects scenarios where the Heat Pump power is not sufficient to meet 99% of the annual heat load. 
-	Send temperature 
* 40 degrees C
* 40 degrees C
	The HP send temperature is redundant in the current version of EPOCH. Instead the heat pump model is weather compensated, meaning the send temperature continually adjusts to the outdoor weather temperature to achieve the most efficient SCOP for a given heating load.
-	Age = 0 years – the heat pump is new.
-	Lifetime = 15 years – a reasonable estimate for the lifetime of an ASHP
-       Incumbent = deselected (consider capital costs with this asset.

<img width="457" height="1454" alt="image" src="https://github.com/user-attachments/assets/ba57858c-1a6e-4037-8915-c25841fa7a36" />

-	In the “Building” tile, add additional fabric intervention indexes 1 - 7 so that all combinations 0 – 7 are now considered.
-	Add the floor area from this building’s EPC of 226 m2 so that fabric interventions costs may be accurately calculated
-	**Very importantly**, make sure the “Incumbent” toggle in the building tile is **deselected** (otherwise the CAPEX for fabric interventions will not be considered)
 
<img width="361" height="1321" alt="image" src="https://github.com/user-attachments/assets/ad585d52-e1bb-4fa8-9830-1e723ab51ce5" />

In the “Grid” Tile add the additional tariff indexes 1-3. 
 
<img width="156" height="823" alt="image" src="https://github.com/user-attachments/assets/f9e2ac89-4814-44ba-82b3-569b04ac5d25" />

Run the Optimisation. Now we can see the trade-off between emissions and cost is much more acute:
 
<img width="820" height="692" alt="image" src="https://github.com/user-attachments/assets/425972bc-b096-4107-a5f1-0dfe349d9544" />

Therefore, it is worth considering the full results carefully to find a well-balanced scenario. Click on “View All Results”.

<img width="793" height="631" alt="image" src="https://github.com/user-attachments/assets/f38d2935-35d6-4d82-8498-6e976a7a5a9a" />
 
For example, the highlighted scenario achieves reasonably high scope 2 savings with a relatively low payback / high ROI and reasonable CAPEX. Importantly the NPV balance over 10 years is healthy, and the Carbon Cost is only £160/tonne CO2e indicating high eligibility for decarbonisation funding.
 
<img width="808" height="631" alt="image" src="https://github.com/user-attachments/assets/8345965d-5084-409d-995f-b508bed54371" />

For this scenario, the asset parameters are:

<img width="798" height="638" alt="image" src="https://github.com/user-attachments/assets/fc989be6-c5e4-4792-a0f8-37f9d64548c0" />

-	The maximum 9 KWp and 5 kWp on both of the south roofs, respectively. No array on the East or West roofs.
-	A 14 kWth ASHP. That is, the minimum HP required to meet 99% of the scenario annual heat load within 2 KWth.
-	PPA style tariff at an estimated cost of 18p/kWh
-	No fabric interventions (for this building and this scenario these are more costly than simply installing a large Heat Pump that is subsidised by the Boiler Upgrade Scheme)
-	No battery storage as this is not economic in this case (flat tariff and only Consume algorithm considered, operations during daylight hours for this site)

<img width="852" height="711" alt="image" src="https://github.com/user-attachments/assets/25f1e034-5432-480c-a534-f2712b6a85d7" />

It cannot be overstated that the optimal mix of interventions will be completely different for each building as this depends on specific degree of matching between load and scenario site generation in each case. For example, Battery Energy Storage may be an excellent fit for sites with 24/7 operations and good solar potential, but not at others where operations are mostly in daylight hours. Moreover, clearly the assumptions on costs, particularly CAPEX and import tariffs can swing the economics completely. All being equal, we have found optimality to be quite stable between different baseline years – seasonal solar yields and load variation between years tend to "come out in the wash", so that even if the absolute metrics are different, the relative savings are similar and so the same upgrades are recommended for different years. That said, it is possible if desired, to analyse different baseline years provided the underlying consumption data is available.
In general the most robust business case for local site interventions will be any solution that pays back within the lifetime of any import/export energy contract (e.g. long term PPA), also within the lifetime of equipment and with a positive NPV balance. From an emissions perspective, Scope 1 emissions should be prioritised since Scope 2 emissions will reduce year on year vs the baseline year as the National Generation mix steadily decarbonises. Scope 2 emissions savings will vary depending on whether you are using location based reporting (as per EPOCH) or market based reporting, with both required as per current GHG Scope 2 protocol. 