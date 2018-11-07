the spike_sort module is basically an electrode + event data object creator.
## creating the object
first import the module: 
`from moran_lab import spike_sort`

then create the object

`object_name = spike_sort.All_electrodes(mother_directory=None,base_file_name='amp-A-',start_val=0,stop_val=32,get_events=False,get_laser=False,event_list=['water','sugar','nacl','CA'],fs=30000,use_memmap=True)`

    spike_sort.All_electrodes creates one object that holds a field called electrodes which is a dictionary of electrode 
    numbers, each one is the for that electrode.

    for example All_electrodes.electrodes[1] will hold the model for electrode 1
    if you want to access the spike times of cluster 2 in electrode 7 the way to that is the following:
        All_electrodes.electrodes[7].spike_times_by_cluster[2]

    if you set get_events to True you should set event_list to be list of strings which correspond to taste files.
    what you will get is another field called event_times that holds the dictionary of event_times

    for example All_electrodes.event_times['water'] will hold an array of water event times.

    finally lets look at the final example - creating a PSTH:

    let's say you want to psth the spike_train of cluster 12 in electrode 21:
    plot_psth(All_electrodes.electrodes[21].spike_times_by_cluster[12],All_electrodes.event_times)

* **mother_directory** - the directory where all elec directories are. defaults to current directory.
* **base_file_name** - the base file name of the elec files. defaults to 'amp-A-'
* **start_val** / **stop_val** - start and stop values for electrodes to pull (will skip files if not found so no reason to change)
* **get_events** - a boolean that states whether or not to pull event times (taste event files should be named 'taste'.dat)
* **get_laser** - a boolean that states whether or not to pull laser times (laser event file should be named laser.dat)
* **event_list** - a list of event file names. defaults to ['water','sugar','nacl','CA']
* **fs** - frequency used when recorded the data - defaults to 30KHz
* **use_memmap** - whether to use np.memmap instead of np.fromfile when opening event files. defaults to True

# plotting functions
## PSTHs
### regular PSTH with raster plot
plot on 1 figure a PSTH + raster for all trials of the given tastes

`PSTH_with_rasters(electrode,cluster,tastes=['water','sugar','nacl','CA'], bin_width=0.05,start_time=-1,end_time=4)`
* **electrode**,**cluster** - the electrode and cluster numbers of the neuron to plot
* **tastes** - the tastes to plot. defaults to ['water','sugar','nacl','CA']
* **bin_width** - bin size of the PSTH in secs. defaults to 0.05 (50ms)
* **start_time**,**end_time** - the time in secs to take before and after each taste event. defaults to -1 and 4

### PSTH with raster plot for optogenetics
plot on 1 figure a PSTH + raster for trials with optogenetics and next to it another PSTH + raster for trials without optogenetics

`PSTH_raster_with_laser_data(electrode,cluster,taste_list,laser_start=0, laser_stop=0, bin_width=0.05, start_time=-1,end_time=4,save=False)`
* **electrode**,**cluster** - the electrode and cluster numbers of the neuron to plot
* **tastes** - the tastes to plot.
* **bin_width** - bin size of the PSTH in secs. defaults to 0.05 (50ms)
* **start_time**,**end_time** - the time in secs to take before and after each taste event. defaults to -1 and 4
* **laser_start**,**laser_stop** - the time in secs of the optogenetic events relative to the taste event.
* **save** - a boolean that state whether or not the figure should be shown (False) or saved (True)