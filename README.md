# Railway Data Analysis Project

## Overview
This project provides a comprehensive analysis of Indian Railway operations using a dataset containing 11,114+ train records. The analysis follows a structured approach across four main tasks, from basic data operations to advanced visualization and reporting.

## Dataset Description
- **File**: `Railway_info.csv`
- **Records**: 11,114 train entries
- **Columns**:
  - `Train_No`: Unique train identifier
  - `Train_Name`: Name of the train service
  - `Source_Station_Name`: Departure station
  - `Destination_Station_Name`: Arrival station
  - `days`: Day of the week the train operates

## Project Structure

```
cognifyz/
├── Railway_info.csv                                    # Raw dataset
├── Task1_Basic_Operations.ipynb                        # Data loading, inspection & cleaning
├── Task2_Data_Transformation_and_Aggregation.ipynb     # Data filtering & aggregation
├── Task3_Advanced_Data_Analysis.ipynb                  # Pattern analysis & insights
├── Task4_Data_Visualization_and_Reporting.ipynb       # Visualizations & heatmaps
├── Railway_Data_Analysis_Report.md                     # Comprehensive stakeholder report
├── Railway Data Analysis Report.pdf                    # PDF version of the report
├── Source_vs_Destination_Stations.png                 # Station comparison visualization
├── TrainNumber_Stations.png                           # Top stations analysis chart
├── TrainNumber_vs_Days.png                            # Day-wise distribution chart
└── README.md                                           # This file
```

## Task Breakdown

### Task 1: Basic Operations
**File**: `Task1_Basic_Operations.ipynb`

**Objectives**:
- Load and inspect the railway dataset
- Perform basic statistical analysis
- Clean and standardize data

**Key Operations**:
1. **Data Loading & Inspection**
   - Import dataset using pandas
   - Display first 10 records
   - Examine data structure and types

2. **Basic Statistics**
   - Count unique trains, source stations, and destination stations
   - Identify most common source and destination stations
   - Generate frequency distributions

3. **Data Cleaning**
   - Check for missing values (result: no missing data found)
   - Standardize station names to uppercase format
   - Validate data consistency

**Key Findings**:
- Dataset is clean with no missing values
- Station names successfully standardized
- Basic statistics provide foundation for deeper analysis

### Task 2: Data Transformation and Aggregation
**File**: `Task2_Data_Transformation_and_Aggregation.ipynb`

**Objectives**:
- Filter data based on specific criteria
- Perform grouping and aggregation operations
- Enrich data with additional features

**Key Operations**:
1. **Data Filtering**
   - Filter trains operating on specific days (e.g., Saturday)
   - Extract trains from specific source stations (e.g., MADGOAN JN.)
   - Create focused datasets for targeted analysis

2. **Grouping and Aggregation**
   - Count trains per source station
   - Calculate average trains per day for each station
   - Generate summary statistics by station

3. **Data Enrichment**
   - Add "Operating Day" classification (Weekend/Weekday)
   - Create categorical features for enhanced analysis

**Key Outputs**:
- Filtered datasets for specific operational days
- Station-wise train frequency counts
- Enhanced dataset with operational classifications

### Task 3: Advanced Data Analysis
**File**: `Task3_Advanced_Data_Analysis.ipynb`

**Objectives**:
- Identify operational patterns and trends
- Analyze day-of-week distributions
- Discover major railway hubs

**Key Operations**:
1. **Pattern Analysis**
   - Day-of-week train frequency analysis
   - Identification of peak and low-traffic days
   - Visual representation of operational patterns

2. **Hub Analysis**
   - Top 10 source stations by train frequency
   - Top 10 destination stations by traffic volume
   - Major railway hub identification

3. **Correlation Analysis**
   - Day-of-week vs. train frequency correlation
   - Operational pattern insights

**Key Findings**:
- **Friday**: Highest train frequency (peak operations)
- **Monday**: Lowest train frequency
- **Major Hubs**: CST-MUMBAI, SEALDAH, CHENNAI BEACH
- **Optimal Maintenance Days**: Tuesday and Wednesday

**Recommendations**:
- Increase service frequency during peak hours on high-traffic routes
- Schedule maintenance during low-traffic periods (Tuesday/Wednesday)
- Enhance infrastructure at major hub stations

### Task 4: Data Visualization and Reporting
**File**: `Task4_Data_Visualization_and_Reporting.ipynb`

**Objectives**:
- Create comprehensive visualizations
- Generate heatmaps for route analysis
- Provide visual insights for stakeholders

**Key Visualizations**:
1. **Route Frequency Heatmap**
   - Cross-tabulation of top 15 source and destination stations
   - Color-coded frequency representation
   - Interactive visual analysis of route popularity

2. **Visual Analytics**
   - Station-wise traffic distribution
   - Route connectivity patterns
   - Network density visualization

**Technical Implementation**:
- Uses Seaborn and Matplotlib for visualization
- 15x10 figure size for optimal readability
- YlGnBu color scheme for professional presentation

## Visualizations Gallery

### Day-wise Train Distribution
![Train Distribution by Days](TrainNumber_vs_Days.png)

This visualization shows the distribution of trains across different days of the week, clearly highlighting Friday as the peak operational day and identifying low-traffic periods optimal for maintenance scheduling.

### Station Traffic Analysis
![Top Railway Stations](TrainNumber_Stations.png)

Analysis of the busiest railway stations showing the concentration of train services at major hubs across the Indian railway network.

### Source vs Destination Comparison
![Source vs Destination Analysis](Source_vs_Destination_Stations.png)

Comparative analysis between source and destination stations, revealing the hub-and-spoke nature of the railway network with major metropolitan stations serving as key connection points.

## Installation and Setup

### Prerequisites
```bash
pip install pandas
pip install matplotlib
pip install seaborn
pip install collections
```

### Running the Analysis
1. Clone or download the project folder
2. Ensure `Railway_info.csv` is in the root directory
3. Run notebooks in sequential order:
   - Task1_Basic_Operations.ipynb
   - Task2_Data_Transformation_and_Aggregation.ipynb
   - Task3_Advanced_Data_Analysis.ipynb
   - Task4_Data_Visualization_and_Reporting.ipynb

## Key Insights

### Operational Patterns
- **Peak Day**: Friday (highest train frequency)
- **Low Traffic**: Tuesday and Wednesday (optimal for maintenance)
- **Weekend vs Weekday**: Clear operational distinctions

![Train Distribution by Days](TrainNumber_vs_Days.png)
*Figure 1: Train frequency distribution across different days of the week*

### Network Analysis
- **Major Hubs**: CST-Mumbai, Sealdah, Chennai Beach dominate traffic
- **Route Concentration**: High frequency between major metropolitan areas
- **Network Structure**: Hub-and-spoke model evident

![Top Railway Stations](TrainNumber_Stations.png)
*Figure 2: Top railway stations by train frequency*

![Source vs Destination Analysis](Source_vs_Destination_Stations.png)
*Figure 3: Source and destination stations traffic comparison*

### Strategic Implications
- Infrastructure investment priorities identified
- Maintenance scheduling optimization opportunities
- Capacity planning insights for peak periods

## Technical Stack
- **Python 3.12**: Primary programming language
- **Pandas**: Data manipulation and analysis
- **Matplotlib**: Statistical plotting and visualization
- **Seaborn**: Advanced statistical visualization
- **Collections (Counter)**: Frequency analysis
- **Jupyter Notebooks**: Interactive development environment

## Output Files
- **Railway_Data_Analysis_Report.md**: Comprehensive stakeholder report
- **Railway Data Analysis Report.pdf**: PDF version for distribution
- **Visualization outputs**: Generated charts and heatmaps

## Data Quality
- **Completeness**: 100% (no missing values)
- **Consistency**: Station names standardized
- **Accuracy**: Data validation performed
- **Reliability**: Comprehensive error checking implemented

## Future Enhancements
- Time series analysis for seasonal patterns
- Predictive modeling for demand forecasting
- Geographic visualization with mapping
- Real-time data integration capabilities
- Performance benchmarking metrics

