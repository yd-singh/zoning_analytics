LocationMap Points of Interest (POI) Dataset

This directory contains location datasets for various points of interest in Bangalore, India. The data is organized into two main categories: specific dark store locations for quick commerce apps and general points of interest such as schools, hospitals, offices, medical stores, and gated societies.

Dataset Overview

1. Dark Stores

These files contain location data for dark stores or fulfillment centers operated by major quick commerce platforms.
	•	dark_stores_blinkit.csv
	•	dark_stores_swiggy.csv
	•	dark_stores_zepto.csv

Schema:

Column	Description
store_name	Name or identifier of the dark store or warehouse
latitude	GPS latitude
longitude	GPS longitude

2. General Points of Interest (POIs)

These files contain detailed information about categorized locations across the city.
	•	gated_society_final.csv
	•	hospital_final.csv
	•	medical_store_final.csv
	•	office_final.csv
	•	school_final.csv

Schema:

Column	Description
ID	Unique identifier for the POI, for example SOCI_NE_001, SCHO_NE_001
Name	Name of the location
Category	Category of the POI, such as Gated Society or School
Latitude	GPS latitude
Longitude	GPS longitude
Zone_ID	Administrative or logical zone identifier
Area_ID	Area identifier
SubArea_ID	Sub area identifier
Address	Full address of the location

Usage

These datasets can be used for:
	•	Mapping and visualization of service coverage
	•	Analyzing density and distribution of schools, hospitals, offices, or residential complexes
	•	Logistics and supply chain optimization studies based on dark store locations
	•	Urban planning, research, and analytical modeling

Responsible Usage and Disclaimer

This data is provided strictly for responsible, ethical, and lawful use. Accuracy, completeness, and timeliness of the data are not guaranteed. Users must apply their own judgment and discretion before relying on this information for any operational, commercial, or strategic decisions.

The dataset owner or maintainer assumes no responsibility or liability for errors, omissions, or outcomes resulting from the use of this data. The data must not be used for surveillance, harassment, profiling of individuals, invasion of privacy, or any activity that could cause harm to people, communities, or organizations. Users are expected to comply with applicable laws, regulations, and ethical standards when using or sharing this dataset.