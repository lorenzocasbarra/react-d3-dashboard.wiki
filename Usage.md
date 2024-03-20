# Home
## Data Manager
Here you can upload and configure your data
### Data Uploading
You can submit data with the following fashions:
* CSV File Upload: blah
* Github Gist: blah blah

In both cases your data should be a text file in comma-separated (csv) format.
Depending on the "Data Type" (see [Data Configuration](https://github.com/lorenzocasbarra/react-d3-dashboard/wiki/Usage/_edit#data-configuration) selected the table format may vary. Currently this application supports only time series data hence the following format should be the only reference:

| Time Points<br>(mm/dd/YYYY) *   | Entry Column #1<br>(integers/float64)  | Entry Column #2 <br>(integers/float64)  | Entry Column #n<br>(integers/float64/null)| Boolean Column #1 <br>(True/False/null) | Boolean Column #m<br>(True/False/null)|
|:------------:|:--------------:|:-------------:|:-------------:|:-------------:|:-------------:|
| 12/28/2011       |    0.000639      |       1148  |       44.7  |       True  |       True  |
| 01/30/2012       |    0.2502      |       0  |       45.9  |         |       True  |
| 02/29/2012       |          |       1240  |         |         |         |
| 04/03/2012       |          |       947  |       43.8  |       False  |       False  |
| 04/11/2012       |    0.1445      |         |       0  |       False  |       True  |

Column headers have to be always included but there aren't any naming conventions since after the upload step, columns content is recognized and you will be prompted to select which ones are useful and should be kept for the visualization (see [Data Configuration](https://github.com/lorenzocasbarra/react-d3-dashboard/wiki/Usage/_edit#data-configuration)). Columns marked with (*) are mandatory and should always be present in your time series data sheet formatted as the example.

### Data Configuration
## Data
Here you can visualize your uploaded data in a table format
# Charts
## Multi Line Chart
# Help
## Report Issue