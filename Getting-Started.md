# Installation
To install the OCcountant, first you need Java.  If you don't have it installed already, go to [java.com](http://www.java.com) and download and install it.

After java is installed, download the latest version of the OCcountant from the [releases](https://github.com/Updownquark/OGame-ROI/releases) page.  The jar file is the one you need.

Double-click the jar file to run it.

# Setting up your account
The first thing to do is create an account.  Click the "+" sign at the top of the app to create an account.  In the **Settings** tab that appears, input the settings of your universe.

In the **Planets** tab, tell the app your research levels for the account

Next, add your planets.  In the **Planets** tab, click the "+" sign and Put in your planet's data, especially
* Temperatures
* Buildings
* Crawlers and sats
* Utilization percentages
You can tell it your other ships and defenses too, if you like.

# Goals
Next, set your goals for the account.  You can put your goals in the same place as the research and planet data, in the **Planets** tab.
Most of the fields support a "LL/GG" format, where "LL" is the current level of your planet and "GG" is your goal for that field.  For example, if you have a level 35 metal mine on a planet, but you're planning to upgrade it twice soon, put in "35/37".  If you already have "35" for the mine, you can just type "/37" and the 35 will be kept.  Similarly, after the field says "35/37", you can enter "36/" to change the current level while keeping the goal level the same.  If you enter "35", both the current level and the goal will be set to 35, i.e. your metal mine is level 35 and you have no goal to change it soon.

If you have any buildings or research currently upgrading, you can set those in the "Upgrade" research field or under "Upgrd" for the planet.  When an upgrade finishes, you can select "Done" in the upgrade field to automatically clear the upgrade and level the correct building/research by one.

After you've given it your goals, select the **Upgrades** tab.  You'll see each level of building and research you'll need along with its cost, the amount of time it will take to build, and some more information.  If you like, you can re-order these to reflect the order you want to do the upgrades in.  Do this by selecting an upgrade (or multiple upgrades by holding Ctrl or Shift while selecting) and dragging them to another spot in the table.

The Filter text box above the upgrade table allows you to filter the list to see a sub-set of the upgrades you've scheduled.  For example, typing "Upgrade:Deut" will only show Deuterium Synthesizer upgrades.  The "Total" row at the bottom will also be modified so it will show the totals for only the shown upgrades.  This text box can also sort (e.g. "sort:time"), and abbreviation is supported (e.g. "upg:deu").

The ROI column for production upgrades (mines, plasma, astro, etc.) shows the amount of time that it will take for the upgrade's added production to pay for the upgrade, using the universe's trade ratios (in the Settings tab).  Optimal account growth is done by always upgrading the lowest-ROI feature first.  The ROI feature has known bugs--sometimes no value is shown, and sometimes the value is incorrect.  The feature is still useful when it works, but should not be relied on currently.

# Trades
Select the **Resources** tab.  In this tab, you can enter the resources you currently hold and plan any trades necessary to accomplish your goals as quickly as possible.  Click the "+" in the **Holdings* section.  You can enter the metal, crystal, and deuterium in the fields.  In the case that you're using an upgrade you plan to cancel to hold resources, you can select the upgrade in the "Type" column to have the resource amounts filled in for you.

In the **Trades** tab, you should see 4 rows:
* Total Trades, which should be zero until you add your own trades
* Goal Completion, which is the amount of time, for each resource type, it will take to accumulate what you need to fund all your goals after any trades you've specified.
* Trades Needed is the total amount of resources you should trade in order to accomplish your goals as quickly as possible.  These numbers take into account:
  * Your account's current production rates
  * The production of your account after all goals are finished
  * The universe's trade ratios
* Goal Completion 2 is the amount of time, which should be the same for all resources, that it will take to accomplish all your goals if you make the recommended trades.

# Features
## Production
The production tab shows you the per-planet and total production of your account.  Production is shown:
* For each resource type
* Total for all types
* Total metal-equivalent value
* Number of large cargoes needed to harvest planet production
* Number of large cargoes needed to harvest planet production, assuming the cargoes are being built on each planet using the planet's produced resources (Self-Sustaining or SS Cargoes)
* The amount of time it will take for a planet's production to fill its storages

## Resource Settings
This view is intended to mostly reflect the "Resource settings" view in the OGame interface, showing where all production is coming from and where all energy is being used.

## Flights
This standalone feature gives flight time, deuterium usage, and cargo capacity for any flight.

## ROI Sequence
_The ROI Sequence Generator is in Alpha!!!_  This feature generates an optimal sequence of upgrades for your account.  Click the "Generate ROI Sequence" button at the bottom of the Upgrades tab.  Fill in the requested information and click "Generate".  Wait for it to complete and see what the feature says you should do next.