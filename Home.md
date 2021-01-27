### Overview of main features
- Filter data sheets
- Display raw data
- Data reduction
- Calculation of the theoretical signal using Lorentz ether theory
- Signal extraction
- Curve fitting (optional [Minuit2](https://github.com/root-project/root/tree/master/math/minuit2) support)
- Fast console tool
- Supports Windows and Linux

### Requirements & Recommendations
- Designed to run in the console in an UTF-8 encoded environment
- Will work with any encoding which has a ASCII subset

### Directory structure
- `aetherise/` Source code of *aetherise*
- `dcm/` Everything related to Miller's experiments
    - `data_sheets.ods` Libre Office table containing the main statistics of all data sheets
    - `data_sheets.pdf` Generated PDF of `data_sheets.ods`
    - `Millers_notes.txt` Miller's experiment log
- `dcm/csv/` CSV files of the data sheets
- `/`
    - `plot_*.sh` Linux scripts to display data using Gnuplot
    - `plot_*.bat` Windows batch files to display data using Gnuplot
    - `*.gnuplot` Gnuplot programms





