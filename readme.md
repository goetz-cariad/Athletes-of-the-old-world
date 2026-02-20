# Athletes of the Old World
A small project to collect, analyze and clean data of historical athletes and sporting events from antiquity. 
Useful as a dataset for further analysis or seed for simulations and educational apps.
The project follows the guiding questions:
1. Who was the most “famous” athlete of the ancient world?
2. Was theren any "home advantage" for local athletes?
3. Can we predict popular sports by region using basic machine‑learning techniques?


## Features
- Download of dataset from the Connected Contests database
- Analysis and clean-up of data
- Visualization of dataset connections
- modelling and answer of the guiding questions


## Getting started
Prerequisites
- Python >= 3.13.7
- (Jupyter) notebook
- pandas
- numpy
- scikit-learn
- matplotlib
- typing
- pyvis
- networkx
- requests
(exact versions to be found in requirements.txt)

1. Clone the repo:
    ``` git clone <repository-url> ```
2. Install the requirements
    ``` pip install requirements.txt ```
3. the /data folder is optional and can be deleted if a new version of the data shall be downloaded


## Files
- Athletes of the old world.ipynb - The main Jupyter notebook containing all code and comments
- blogpost.md - Mardown file containing an blog post which describes and reports the project
- requirements.txt - necessary python libraries to install
- /data folder containg
    - raw data files (contests.csv, disciplines.csv, events.csv, persons.csv, places.csv)
    - cleaned data files (contests_clean.csv, disciplines_clean.csv, events_clean.csv, persons_clean.csv, places_clean.csv)
- /res folder containing
    - supporting images (df_relationships.png, heritage.png, wrestler.jpg)
    - example html file output (df_relationships.html)


## Acknoledgements
- Data Source: [Connected Contests project](https://connectedcontests.org/)
- Credits go to the team of Connected Contests: 
    - *** Prof. Dr. Onno Van Nijf ***
    - *** Dr. Christina Williamson ***
    - Dr. Cristian Marocico
    - Dr. Jonas Bulthuis
    - Iris Loois
    - Caroline van Toor
    - Tom Britton MA
    - Robin van Vliet MA
    - Adam Wiznura MA
    - Dr. Andrew Farrington
    - Dr. Mali Skotheim
    - Pieter Kampinga
    - Jeffrey Schulman
    - Yoram Poot
    - Dies van der Linde
    - Nadine Blaak
    - Epameinondas Kazolis
    - Pim Schievink

