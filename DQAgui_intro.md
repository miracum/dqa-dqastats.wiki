# DQAgui Intro

<!---
### !!! ###
Hinweis für uns intern: Der Link zu dieser Seite darf nicht angepasst werden, da er im DQAgui Manuskskript hinterlegt ist!
Im Manuskript hinterlegter Link: https://github.com/miracum/dqa-dqastats/wiki/DQAgui_intro
### !!! ###
-->

:bulb: To spin up the container, see the instructions within the [Deployment](https://github.com/miracum/dqa-dqastats/wiki/Deployment) section.

- [DQAgui Intro](#dqagui-intro)
  - [The start page](#the-start-page)
  - [Loading the MDR](#loading-the-mdr)
  - [Setup the connections to the datasets](#setup-the-connections-to-the-datasets)
  - [Start the analysis](#start-the-analysis)
  - [The results](#the-results)

## The start page

The first page after loading or resetting the DQA Tool looks something like this:

![Landing page](./img/initial_load_screen.png)

---

## Loading the MDR

Like the displayed message says, start configuring the DQA tool in the first step by loading the MDR on the config tab:

![Load the Meta Data Repository (MDR)](./img/load_mdr.png)

---

## Setup the connections to the datasets

After loading the MDR, the connection/path to the data must be specified:

![Load the MDR on the config tab](./img/config_tab_source_target_select.png)

![Select the path to the source date](./img/config_tab_source_path.png)

1. Specify the path to the input data by clicking on the button "**Source Dir**". A window opens where the path to the input folder (!) needs to be specified:
   1.1. Select "**source**" on the left. Now the example files should show up on the right.
   1.2. Confirm the path by clicking "**Select**" at the bottom of the window.
2. Now the path to the source database is set. Repeat the same for the target database by selecting "**exampleCSV_target**"
3. Also specify the "**Target Dir**" again the same way, like the "Source Dir" before.

💡 This demo data sets are loaded from here: <https://github.com/miracum/dqa-dqastats/tree/master/inst/demo_data>

---

## Start the analysis

![Start the analysis](./img/config_tab_start_analysis.png)

1. Select "**undefined**" as sitename.
2. Before starting the analysis, additional (optional) settings like "time filtering" or subsetting the data elements to analyize can be adjusted. Finally, start the analysis by clicking on "**Load data**".

---

## The results

:tada: All results are displayed on the dashboard:

![Dashboard with analysis results](./img/dashboard_after_analysis.png)

One can easily access and browse through the results via the menu structure on the left.
