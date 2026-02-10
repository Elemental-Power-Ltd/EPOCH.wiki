This walkthrough assumes that you have an instance of all the EPOCH services running with no prior site data in the database service. If that is not the case, please read the set-up Wiki [(url)](https://github.com/Elemental-Power-Ltd/EPOCH?tab=readme-ov-file#epoch-elemental-power-optimiser-with-clean-heat). 

This example demonstrates how to use EPOCH for analysis of a single site.

First you must enter site data.

On the Generate_DataSet tab
Click “Add new” button and add the following data to form:

<img width="940" height="1017" alt="image" src="https://github.com/user-attachments/assets/f606687d-5b84-46e0-9ef5-0761087e4bf1" />

 
Then click “Add site” button 
Then click Next to go to the next stage: 

Click “Select existing” select “Community_centre_example” [SL3.1]and click next 
 
<img width="942" height="577" alt="image" src="https://github.com/user-attachments/assets/450336de-74c4-4199-adaf-83a34edc279d" />

Upload the example gas data by selecting the file from its local folder and then clicking “upload”. We strongly recommend any new meter data is uploaded in exactly [this format](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/Data-Upload-and-Sources).

<img width="940" height="530" alt="image" src="https://github.com/user-attachments/assets/34cf4c35-83f9-44e0-910e-733f4062d1eb" />

Upload the example electricity data. Note this must be at least for some of the same baseline time period as the gas data.
 
<img width="940" height="592" alt="image" src="https://github.com/user-attachments/assets/600cf5fc-9515-48dc-959e-20eb598c08a6" />


Take good care not to mix up gas and electricity baseline data. This can easily result in data that looks credible for each but gives very erroneous analysis!
Next, add the solar locations. We recommend free tools such as Open Solar or Easy PV to determine these parameters for your sites.
Data for “West roof”

<img width="940" height="780" alt="image" src="https://github.com/user-attachments/assets/ecbeaf06-401e-4115-9b59-0a544aa1b007" />
 
Be sure to click “add solar location” each time.

Data for “Shallow South Roof”
 
<img width="940" height="780" alt="image" src="https://github.com/user-attachments/assets/ca2b61cb-0651-420e-be6d-f854830a1457" />

Data for “Steep South Roof”

<img width="940" height="774" alt="image" src="https://github.com/user-attachments/assets/86717193-6f23-4d3b-b315-9cfc1f993428" />

 
Data for “East Roof”
 
<img width="940" height="776" alt="image" src="https://github.com/user-attachments/assets/6846f25d-2e27-4760-9886-4b6aff55c7b4" />
 
Next configure the Site baseline parameters as below:

<img width="880" height="1415" alt="image" src="https://github.com/user-attachments/assets/14563a93-597e-4e41-aba1-7b6f7b51e342" />


Be sure to toggle on “incumbent” in all of the baseline assets[text](url) incumbent” in all of the baseline assets[SL5.1], as this tells the EPOCH simulator that the baseline equipment has already been paid for and installed. For simplicity, in this example, we are assume that the incumbent equipment is new, that is age 0 years, but at real sites it is essential understand the age and lifetime of existing equipment for accurate NPV calculations. The NPV calculation accounts for like-for-like replacement cost at the end of life-time where the lifetime falls within the NPV time horizon, or the residual value if the lifetime is beyond the time horizon. This includes equipment in the baseline. To exemplify: it is important to account for the fact that even in the baseline case you must replace a gas boiler with like-for-like at the end of its lifetime to continue business as usual.
Alternatively, you can upload the .json file with all the baseline parameters described. Note that baseline parameters can also be downloaded as a human readable .json file.
Be sure to click “add site baseline” before clicking next. Finally, there is the option upload the PHPP excel file for this site. Note that your PHPP file name must not have spaces – only underscores. Currently PHPP 10.3 is supported, but you must own a license to use this proprietary tool, this can be purchased from the Passive House Institute https://passivehouse.com/en/home/planning-tools/.

<img width="940" height="464" alt="image" src="https://github.com/user-attachments/assets/88ae0614-9611-4d01-85a8-98a2b26bf6ce" />

In the likely event you don’t have a PHPP excel file initially – this step can be skipped and there will be no fabric intervention indexes generated and associated costs.
The building PHPP (Passive House Planning Package) sets the baseline building fabric performance and must be completed by a qualified surveyor to ensure accurate data. The survey process must also determine which fabric interventions are feasible and compatible with the specific building, both individually and in combination. This allows for calculation of all individual feasible fabric interventions and their compatible combinations. Each combination of fabric intervention leads to a separate reduced thermal load profile calculated from the baseline and commensurate reduction in heat loss. These combinations of feasible interventions are denoted by “fabric intervention” index. CAPEX costs for fabric are currently calculated on square meterage basis and not editable in the cost model. 
The combinations to consider are set in the next step. Options should only be selected in this step if a PHPP survey has been completed and recommended fabric options are available.
Select: 
•	Cavity Wall Insulation (Full Fill)
•	Insulation to Ceiling Void
•	Replacement Internal Windows 

<img width="654" height="752" alt="image" src="https://github.com/user-attachments/assets/a6ae791a-321b-4ead-9b7f-a0e380fb5abe" />


And click “Set Invterventions”

Now “Generate Dataset” for a year’s worth of baseline data in 2022 as shown:

<img width="940" height="730" alt="image" src="https://github.com/user-attachments/assets/9ea1ee35-1dab-49ee-9a84-c5d42d8ac349" />

This last step can take a few minutes. You can monitor progress by seeing the queue of tasks reduce. 
 
<img width="794" height="1454" alt="image" src="https://github.com/user-attachments/assets/5b515f1d-2dfe-4e36-826a-51089d35c45d" />

Once the queue is empty the GUI will look like this again:

<img width="940" height="806" alt="image" src="https://github.com/user-attachments/assets/66e5ef39-051f-495e-8a88-5f577ab6edf3" />


Next, verify that there is site data associated with this site in the database. If the Generate Dataset process is run again with new data on the same baseline period the latest data will be supersede the old data in the database. 
Go to the “Sites” tab, select “Community_centre_example” and click on “view site data”. Different windows of data are available. For example, this is 7 days’ worth of half-hourly data.

<img width="940" height="843" alt="image" src="https://github.com/user-attachments/assets/629dc1c0-1afa-45cb-aa2e-fb0e025d05ca" />


Scrolling down on this tab you can inspect all the input data:

•	Solar yield time series for the four input array locations, kWh/kWp,
•	Five example import tariffs £/kWh varying by timestep:
 
<img width="940" height="431" alt="image" src="https://github.com/user-attachments/assets/43bf2f5a-d194-4ba5-b325-9476d14d823a" />

•	Site location air temperature and Grid CO2e intensity over the time period:

<img width="940" height="393" alt="image" src="https://github.com/user-attachments/assets/da8a4936-54a5-4d47-b80c-30d3a505c671" />
 
And the components that make up the baseline equipment / assets.
 
<img width="940" height="253" alt="image" src="https://github.com/user-attachments/assets/b732e70c-2668-41f1-a811-f7f29bd525eb" />

The “Bundle Hints” contain all the relevant data associated with this baseline Data Bundle. Note the indexing convention in each case begins at 0 not 1.

<img width="940" height="849" alt="image" src="https://github.com/user-attachments/assets/5f3469b3-a233-4b55-8b8d-9b4cc02769d3" />


In each case, the relevant .json data can be accessed by clicking the curly braces { } in the top right corner: 

<img width="940" height="336" alt="image" src="https://github.com/user-attachments/assets/6aa3a6ce-7f30-4ef1-b109-c91fde31c627" />

The “Bundle_id” is useful for adding/modifying the bundle baseline data through the GUI API.

Our baseline data is almost complete and ready to run simulations. However, the final initialisation step we need to understand cost modelling to allow for calculation of the CAPEX and OPEX of the baselines and scenarios.
Go to the “Costs tab” and from the “Create New Model” pane select “New Cost Model”

<img width="940" height="323" alt="image" src="https://github.com/user-attachments/assets/31b00abc-190e-4313-aa52-f89f0eee7c69" />
 
You will see a screen like that below:

<img width="940" height="339" alt="image" src="https://github.com/user-attachments/assets/7f71877d-7ba8-4a50-b07b-dc8ef7fe6d1e" />

From here, you can adjust the fixed costs and piecewise linear scaling of the different items of plant for both CAPEX (capital / upfront expenditure) and OPEX (annual operational expenditure). For example, clicking on CAPEX and PV panels allows to adjust the costs for the various aspects PV panel installations. Adjusting the cost model can be useful if you are a local installer and have an accurate of what each installation will cost for a customer at a site or you are working closely with an installer. 
 
<img width="772" height="1258" alt="image" src="https://github.com/user-attachments/assets/2449a0ce-a962-4d54-b47a-e06066aba696" />

Stick to the default costs for this example by simply creating a new model with the existing default parameters. In the “Edit Model” screen, enter “Default_cost_model” and click “Save Cost Model”.
Alternatively the default cost model can be selected from the Simulate and Optimise tabs.
You should now be able to see this model in the “Edit Cost Model” pane.

<img width="940" height="355" alt="image" src="https://github.com/user-attachments/assets/236533c0-c950-4ca5-a4d2-334366ed93ab" />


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

This confirms that since no investment or other change has been made, there is no difference against the baseline in terms of financial or carbon metrics. The “Overview” tab presents relative metrics (i.e. scenario compared against baseline) that often you want to optimise a scenario for. 
It is possible to confirm that baseline is the same as the simulation in the additional tabs that offers further detail on absolute metrics. [SL6.1]
On the Electricity tab the scenario metrics are the same as the baseline metrics:

<img width="940" height="372" alt="image" src="https://github.com/user-attachments/assets/d5c0a287-5fa7-47c3-b4dd-aeb31a95af31" />

On the Heat tab the scenario metrics are the same as the baseline metrics:

<img width="976" height="385" alt="image" src="https://github.com/user-attachments/assets/5b89cb77-3af0-4a64-bf62-d1eba83720e6" />

On the Meter Tab, the OPEX & Revenue of the scenarios due to are the same as the Baseline.

<img width="940" height="309" alt="image" src="https://github.com/user-attachments/assets/9f8d82b7-fcfe-4006-b430-38d79b5526f5" />

The financial metrics are all zero with the exception of the two NPVs (Net Present Value): in these cases the scenario NPV is the same as the Baseline NPV. (The Baseline NPV is negative due to the baseline OPEX and like-for-like equipment replacement cost being greater than revenue and equipment residual value over a ten-year time horizon. The baseline annual cashflow only incurs OPEX and has no revenue.)
 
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
 
<img width="940" height="514" alt="image" src="https://github.com/user-attachments/assets/b1e186b4-845a-4598-b74a-d004c1c86507" />

You can add heat flows by clicking “Show all” in the data set drop down to the right of the plot:
<img width="940" height="426" alt="image" src="https://github.com/user-attachments/assets/8ec6d102-3a12-4e80-9881-8e9942bf4c04" />

As for most site, in the heating season heating demand kWh outstrips electricity demand kWh by some margin.
Up to a years’ worth of data can be displayed. Increase the data window length to 7 days:
 
<img width="940" height="490" alt="image" src="https://github.com/user-attachments/assets/2403f045-3781-418a-b39a-73b4b7f43bfc" />

Notice that the electrical load significantly increases during Office Hours as we leave the holiday season.
As we leave the heating season, later in the year the heat demand reduces.

<img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/7d24282e-68bc-44aa-ae1f-f14304380c20" />

Viewing a full year’s worth of baseline data, the heat demand is much reduced over the summer months. As the baseline gas consumption data suggests, there is still significant heating demand in the summer overnight as the air temperature drops, suggesting the building’s heating system thermostat is on a constant setting all year round. 
Next, let’s simulate a scenario making a single change to the import tariff. 
Recall from the “Sites” tab that the baseline scenario tariff index 0 is fixed at 27p/kWh. 
 
<img width="908" height="681" alt="image" src="https://github.com/user-attachments/assets/3fee1fba-94ad-4f93-aa9d-69bc826cc865" />

When we add in an Agile style tariff linked to the wholesale market (tariff index 1) we see that on average for this day it is lower cost than the fixed tariff.

<img width="909" height="808" alt="image" src="https://github.com/user-attachments/assets/32d219a8-9591-41be-b8dd-1a1f78197bc4" />

In fact, if we plot over the first 90 days which shows the daily averages, we see that the Agile is almost always cheaper overall than the fixed tariff.

<img width="902" height="739" alt="image" src="https://github.com/user-attachments/assets/09e1b0a4-bbbc-4168-b76f-4a311b8b3614" />

Let’s try running a simulation scenario where we change the import tariff.
Going back to the Simulate tab, in the “Grid” card, change “Tariff Index” from 0 to 1. 
 
<img width="940" height="619" alt="image" src="https://github.com/user-attachments/assets/9dc0f2c2-2b58-4d13-a626-47b06d85a07e" />


Reselect the default cost model and click “Simulate”. This will run a scenario with the Agile tariff index against the baseline. 
In the Overview Tab, we begin to see some interesting metrics. Whilst there is no CAPEX associated with this scenario, we are now saving money, due to the reduced cost of imported electricity against the baseline. Therefore the “Operating Balance” is positive £500 and the NPV balance is also positive because the scenario is more economically favourable than the baseline.
 
<img width="940" height="399" alt="image" src="https://github.com/user-attachments/assets/52e40667-17ba-4d50-aad8-936a382d450e" />

In the meter tab, the change in import cost is reflected in a £500 annual saving in Operating Costs.

<img width="940" height="291" alt="image" src="https://github.com/user-attachments/assets/20ccef6c-ea26-4c0b-b132-e1b5ea141d17" />

And this saving translates to a NPV Balance of £5,500 (that is, (-42800) -  (-48,300)). In other words, the economic outlook over 10 years (cash basis, 0% discount rate) of the scenario is better than the baseline. 

<img width="940" height="361" alt="image" src="https://github.com/user-attachments/assets/c5f644e3-9226-49c4-8737-5eda2a6fe3d3" />

Next let’s simulate some solar panels against the baseline. Click the “back” button and change the tariff index back to zero. Click the solar panels icon at the top of the GUI such that a Solar Panel card appears below. 
 
<img width="940" height="1058" alt="image" src="https://github.com/user-attachments/assets/8e2e9f6b-acc2-43b1-a4cd-3eec63c830f8" />

We will simulate an array on the Steep South Roof of the building. Recall from the “Bundle Hints” Renewables section that this is array is yield index 2 in the “#” columm.  

<img width="940" height="230" alt="image" src="https://github.com/user-attachments/assets/e8d3f438-b9c0-4802-be7a-8fe329a1af3d" />

It is helpful to have the “Site Data” tab open in a separate browser window to refer to as you input simulation data, particularly taking care to match the correct indices.
Let’s simulate 5 kWp panels at this location which . Fill in the following data on the Solar Panels card.

<img width="614" height="1133" alt="image" src="https://github.com/user-attachments/assets/6f20d8ce-3613-4bfd-9273-98257968d451" />

 
Select the default cost model and click “Simulate”.
Now that 5 kWp of solar panels are added there is some CAPEX associated with the scenario (£9.9k).  Since this saves ~£800 a year it takes just under 13 years to pay this investment back.
 
Looking at the electricity tab, the benefit of the solar panels is clear: 
 
•	Only 2,800 kWh of electricity are imported in the scenario vs 5,100 kWh in the baseline
•	Additionally, 3,200 kWh of electricity are exported.

Looking at the Meter tab, the £800 positive operating balance comprises of £600 avoided import costs and £200 export revenue.
 
Clicking on “Show Analysis” and electrical variables for 7 days, we can see that the solar generation in yellow sometimes exceeds the building load, even in January. 
 
Next, let’s investigate the impact of Battery storage by adding a battery to the upgrade scenario. 
Press the “back” back button to set up on new simulation on the “simulate” tab.
Making sure the 5 KWp solar panels are still part of the scenario, add a Battery Energy Storage system: 
 
With the following parameters:
 

And run the simulation. 
Adding storage for this site significantly degrades the overall business case. The increased CAPEX leads to a longer payback period, smaller NPV balance and lower ROI. 
 
Additionally total carbon savings in this scenario are slightly lower than without the BESS as less electricity is exported. These reduces the level of zero carbon electricity exported from the site that displaces grid mix electricity.
If we look at 30 days’ worth of simulation in January, we see that the BESS is under-utilised in this scenario. The battery charging and discharging actions are shown in purple. It is worth recalling that we are operating under the baseline of a fixed flat tariff 27p/kWh and a simple self consumption battery control algortihm. Other Tariffs and Battery control algorithms will change the economic payback of the BESS considerably. Additionally the operations at this site and commensurate electricity load are well aligned to daylight hours reducing the economic benefit of battery storage to boost site self consumption,

  

Now let’s use the Optimise tab to find the optimal combination of Solar, BESS and Heat Pumps from an emissions and cost perspective for this site.
Select the “Optimise” Tab.

 
Enter a task name for the Optimisation service: “Community_centre_example_solar_bess_optimisation” and make sure the window of analysis is the same as the baseline data 1/1/2022 – 1/1/2023. Under Objectives select “Total Carbon Savings” and “NPV Balance”. Note there are many objective metrics for which the optimiser can be run, but we believe these two generally give the best balance between Carbon emissions savings and long-term economic gain. 
Under “Add site”, add Community_centre_example. (More sites can be added as part of an overall portfolio optimisation.)
Select the drop down for “Community_centre_example” to configure the search space for this site.
 
At this stage, we will specify which simulation scenarios to run against the baseline. Broadly, this consists of which components to consider and their parameter ranges. 
-	Retain the building, Grid and Gas Heater elements as they are presently configured. It is important to have these incumbent assets in any scenario otherwise the scenario simulation will not be valid – e.g. no source of heating to supply the heat load leading to a shortfall. 
-	For now we will not examine the impact of any other tariffs on the business case. 
-	Select the small plus sign (add item) to add a solar Panel element to the search space, so that PV arrays on the East Roof in sizes of 0-5 kWp in 1 kWp increments will be considered.
o	Minimum capacity  = 0 
o	Maximum capacity = 5
o	Step = 1
o	Yield index = 0
o	Deselect incumbent
 
-	Add a solar Panel element to search through PV arrays on the Shallow South Roof in sizes of 0-9 kWp in 1 kWp increments
o	Minimum capacity  = 0 
o	Maximum capacity = 9
o	Step = 1
o	Yield index = 1
o	Deselect incumbent

 

-	Add a solar Panel element to search through PV arrays on the Steep South Roof in sizes of 0-5 kWp in 1 kWp increments
o	Minimum capacity  = 0 
o	Maximum capacity = 5
o	Step = 1
o	Yield index = 2
o	Deselect incumbent
 

-	Add a solar Panel element to search through PV arrays on the West Roof in sizes of 0-4.5 kWp in 0.5 kWp increments
o	Minimum capacity  = 0 
o	Maximum capacity = 4.5
o	Step = 0.5
o	Yield index = 3
o	Deselect incumbent
 

Add an Energy Storage Element that will sweep through a BESS of various energy and power capacity combinations.

Capacity 
Min = 2 kWh
Max = 20 kWh
Step = 2 kWh
Charge Power
	Min = 2 kW
	Max = 20 kW
	Step = 2 kW
Discharge Power
	Min = 2 kW
	Max = 20 kW
	Step = 2 kW
For the default cost model, the BESS module CAPEX scales with energy capacity (kWh) and the BESS PCS costs scale with the maximum of the charge or discharge power (kW). EPOCH’s ability to simulate asymmetric BESS charge and discharge parameters can be useful to understand some specialised industrial applications (for example with a constrained grid connection for BESS peak shaving you might want a low charge power and high discharge power).  However, to attribute accurate costs, detailed design and modelling will usually be required to understand the most suitable inverter type and sizing, in combination with the BESS module(s), solar installation and the site electrical AC and DC architecture.
Battery Mode = “Consume”
This simple control mode attempts to maximise onsite self-consumption by buffering any time misaligned generation and electrical load and so minimising necessary grid import and export. The economic driver for this is the generally safe assumption that imported electricity costs much more than revenue for exported electricity. 
An additional experimental algorithm called “Consume Plus” is available which tops up the battery to a certain percentage when the time dependent tariff falls below a much than lower average 24 hour rate, in addition to boosting self-consumption. With “Consume_plus” It is nuanced decision of what percentage threshold to top up because without solar and load forecasting, there can often be an opportunity cost to topping up the battery with cheap energy from the grid from losing out to free surplus energy from onsite renewables later.  The current parameters associated with CONSUME_PLUS are fixed but can be modified in the EPOCH C++ source code.
Initial Charge 
Max = 0 kWh
Min = 0 kWh
Step = 0 kWh
The initial charge can also be selected which becomes significant for shorter battery simulations.
 
Finally make sure the default cost model is selected in the bottom drop down.
 
With the search space configured, it’s time to run the optimisation. Click “Run Optimisation” button at the bottom of the page.
 

 and then you should be taken to the “Results” tab. Initially you will see this as the optimisation service considers the necessary scenarios in the search space. Your named task should be at the top of the queue followed by any previous tasks.
 
When the optimisation is complete you will see this:
 
Click on the right hand arrow under number of results to see your results. 
 
A selection of three optimal results in the pareto front are automatically summarised:
 
•	Best Carbon Savings, (total emissions saving against the baseline) 
•	Best Return on Investment (the reciprocal of payback horizon in years)
•	Best Cost savings (the highest annual operating cost savings of scenario vs baseline)
Clicking on “More Info” shows the search space. For example for this one site concentrating on solar and BESS the optimiser has intelligently searched through 3.6 million possible combinations of parameters.
 

It is important to appreciate that when optimising for more than one objective, a trade-off is necessary. The user must decide which scenario has the most favourable trade off. 
Clicking on “View all results” shows different ways in which this trade off can be effectively balanced. Formally this is called a Pareto Front, solutions for which no one objectives can be further improved without degrading the other.
 
Each solution scenario can be re-run as a simulation for and then independently analysed further. Click on the right-hand arrow under the first solution, 
 
then scroll to the bottom to “Site Results” and the “i” button under the solution column.
 
This will present more information about that scenario as also seen in the simulation tab.
 
From here, the .json that defines the specific scenario simulation can be downloaded “Download Taskdata”. This is useful if you want to run this individual simulation again in the “Simulate” tab.
Additionally “Analyse Results” will run the simulation again.
Clicking on “Show Analysis” will show the yearly timeseries of energy volumes in a stacked bar chart. Additionally various line plots can be produced here for any time window and up to simulation variables compared in each pane. Finally the complete underlying timeseries data for the scenario can be downloaded in .CSV format via the “Download CSV” button at the bottom of the page.
 
Next, let’s explore the optimum Heat Pump within this search space, considering tariffs and fabric options. Electrification of heat is the only way to reduce onsite scope 1 emissions but is economically challenging due to the high CAPEX and the cost of electricity vs gas.
 Heading back to “Optimise” tab, make the following changes to the search space configuration:
Rename the task “Community_centre_example_solar_bess_HP_optimisation”
-	Deselect the Gas Heater. (Most net zero funding does not permit any incumbent fossil fuel heating so we don’t want any gas heating to be considered as part of the search space. That said, different combinations of hybridised gas & ASHP systems may be considered if this is left selected.)
-	Under “Settings” select “Use Boiler Upgrade Scheme” (this automatically discounts the HP CAPEX by £7500 in line with the present government grant)
 
-	Select a Heat Pump element and configure with the following parameters:
-	Heat power
o	Min = 10 kWth
o	Max = 45 kWth
o	Step = 2 kWth
The optimiser automatically rejects scenarios where the Heat Pump power is not sufficient to meet 99% of the annual heat load. 
-	Send temperature 
o	40 degrees C
o	40 degrees C
o	The HP send temperature is redundant in the current version of EPOCH. Instead the heat pump model is weather compensated, meaning the send temperature continually adjusts to the outdoor weather temperature to achieve the most efficient SCOP for a given heating load.
-	Age = 0 years – the heat pump is new.
-	Lifetime = 15 years – a reasonable estimate for the lifetime of an ASHP
 
-	In the “Building” tile, add additional fabric intervention indexes to consider 1 – 7.
-	Add the floor area from this building’s EPC of 226 m2 so that fabric interventions costs may be accurately calculated
-	Very importantly, make sure the “Incumbent” toggle in the building tile is deselected (otherwise the CAPEX for fabric interventions will no be considered)
 

In the “Grid” Tile add the additional tariff indexes 1-4. 
 

Run the Optimisation. Now we can see the trade-off between emissions and cost is much more acute:
 

Therefore, it is worth considering the full results carefully to find a well-balanced scenario. Click on “View All Results”.
 
For example, the highlighted scenario achieves reasonably high scope 2 savings with a relatively low payback / high ROI and reasonable CAPEX. Importantly the NPV over 10 years is healthy, and the Carbon Cost is £160/tonne CO2e indicating high eligibility for decarbonisation funding.
 

For this scenario, the asset parameters are:
 
-	The maximum 9 KWp and 5 kWp on both south roofs. Nothing on the East or West roofs.
-	A 14 kWth ASHP. That is, the minimum HP required to meet 99% of the scenario annual heat load within 2 KWth.
-	PPA style tariff at an estimated cost of 18p/kWh
-	No fabric interventions (for this building and this scenario these are more costly than simply installing a large Heat Pump that is subsidised by the Boiler Upgrade Scheme)
-	No battery storage as this is not economic in this case (flat tariff and only Consume algorithm considered, operations during daylight hours for this site)




d 

It cannot be overstated that the optimal mix of interventions in each solution will be completely different for each building as this depends on degree of matching between load and available generation in each. For example, Battery Energy Storage may be an excellent fit for sites with 24/7 operations, good solar potential but not at others where operations are mostly in daylight hours. Moreover, clearly the assumptions on costs, particularly CAPEX and import tariffs can swing the economic metrics completely. All being equal, we have found optimality to be quite stable between different baseline years – but it is possible to analyse different baseline years provided the underlying consumption data is available.
In general the most robust business case for local site interventions will be solution that payback within the lifetime of any import/export energy contracts, also within the lifetime of equipment and with a positive NPV balance. From an emissions perspective Scope 1 emissions should be prioritised since Scope 2 emissions will reduce year on year vs the baseline year as the National Generation mix steadily decarbonises.