# Dublin Student Accommodation: Rental & Accessibility Analysis

## Project Overview

This project analyses selected Dublin neighbourhoods to understand how rental costs relate to public transport accessibility and access to essential amenities for students.

Using rental data, public transport GTFS data and OpenStreetMap amenity data, I prepared and analysed neighbourhood-level metrics using Python and Pandas, then developed an interactive Power BI dashboard to compare rental affordability, transport availability and local amenities.

The analysis focuses on eight Dublin neighbourhoods and examines relationships between rent, transport accessibility and amenity availability within a 1 km radius.

## Business Question

Which Dublin neighbourhoods offer different combinations of rental affordability, public transport accessibility and access to essential amenities for students?

## Data Sources

- **Residential Rent:** RTB/CSO rental data containing average monthly rents by location, property type and bedroom category.
- **Public Transport:** NTA GTFS data containing stops, routes, trips and stop-time information.
- **Amenities:** OpenStreetMap data for cafés, grocery stores and pharmacies.
- **Neighbourhood Coordinates:** Reference coordinates used for proximity calculations.

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Power BI
- SQL concepts
- GTFS data
- OpenStreetMap
- Data visualisation
- Exploratory data analysis

## Data Preparation & Analysis

### Rental Analysis

Rental data was filtered to:

- Year: 2025
- Bedrooms: All bedrooms
- Property type: All property types
- Metric: Average monthly market rent (€)

### Transport Analysis

NTA GTFS data was processed through the following relationships:

`Stops → Stop Times → Trips → Routes`

The large `stop_times` dataset was processed in chunks to reduce memory usage.

Transport accessibility was measured using:

- Number of transport stops within 1 km
- Number of transport modes within 1 km
- Distance to nearest bus stop
- Distance to nearest Luas stop
- Distance to nearest rail/DART stop

Distances were calculated using the Haversine formula.

### Amenities Analysis

OpenStreetMap data was used to identify:

- Cafés
- Grocery stores
- Pharmacies

The number of amenities within a 1 km radius was calculated for each neighbourhood.

## Neighbourhoods Analysed

- Dundrum
- Stillorgan
- Rathmines
- Ranelagh
- Donnybrook
- Stoneybatter
- Drumcondra
- Blackrock

## Key Findings

- Stoneybatter had the highest number of transport stops within 1 km and the highest number of mapped amenities in the selected sample.
- Rathmines had the lowest average monthly market rent among the selected neighbourhoods.
- The analysis shows a negative association between rent and transport-stop availability within this sample.
- Rent and total amenity availability also showed a negative relationship.
- Transport availability and amenity availability showed a positive relationship.

These relationships describe associations within the selected eight neighbourhoods and should not be interpreted as causal relationships.

## Power BI Dashboard

The final Power BI dashboard provides interactive comparisons of:

- Average monthly rent
- Transport accessibility
- Transport mode diversity
- Essential amenities
- Relationships between rent, transport and amenities

The dashboard allows users to filter the analysis by neighbourhood.

## Methodology & Limitations

- Rental figures represent average monthly market rent, not student-room prices.
- Some neighbourhoods span multiple postal districts, and rental data availability varies by location.
- A 1 km radius was used as an analytical threshold for transport and amenities.
- Transport distances are straight-line distances rather than walking distances.
- OpenStreetMap amenity coverage may vary by location.
- The analysis covers eight selected neighbourhoods.
- Relationships identified in the analysis represent associations rather than causation.

## Project Structure

```text
data/
├── raw/
└── processed/

notebooks/
├── 01_rent_analysis.ipynb
├── 02_transport_analysis.ipynb
├── 03_amenities_analysis.ipynb
└── 04_merged_analysis.ipynb

powerbi/
└── Dublin_Student_Accommodation.pbix