### Filter
`aetherise dcm/csv/*.csv -month [9,9] -no [49,56]`

    dcm/csv/dcm_1925-09-17_49.csv
    dcm/csv/dcm_1925-09-17_50.csv
    dcm/csv/dcm_1925-09-17_51.csv
    dcm/csv/dcm_1925-09-17_52.csv
    dcm/csv/dcm_1925-09-17_53.csv
    dcm/csv/dcm_1925-09-17_54.csv
    dcm/csv/dcm_1925-09-17_55.csv
    dcm/csv/dcm_1925-09-17_56.csv

### Raw data
1. `aetherise -single -ignore all dcm/csv/*.csv -month [9,9] -no [50,50] -raw_reduced > s.dat`  
2. `plot_raw.sh s.dat`

[[images/example_plot_raw.png]]

### Data reduction
1. `aetherise -single -ignore all dcm/csv/*.csv -month [9,9] -no [50,50] -reduce > s.dat`  
2. `plot_signal.sh s.dat`

[[images/example_plot_reduce.png]]

### Difference signal extraction
1. `aetherise -single -ignore all dcm/csv/*.csv -month [9,9] -no [53,54] -reduce -aggregate mean -csv > data.csv`  
2. `aetherise -single -ignore all dcm/csv/*.csv -month [9,9] -no [49,50] -reduce -aggregate mean -data data.csv -subtract_data > s.dat`  
3. `plot_signal.sh s.dat`

[[images/example_plot_diff_signal.png]]
