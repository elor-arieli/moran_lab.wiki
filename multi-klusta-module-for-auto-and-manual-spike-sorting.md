# starting
first you need to get all the data into complete dat files in the same directory.
if your data is in a "one file per channel" format and you have many .dat files you're good. just put them in the same dir.
if not then:
* open a command line window in the directory where your files are like this:
![opening CMD in the files firectory](https://farm5.staticflickr.com/4829/31890688278_524823b718_b.jpg)
* then activate klusta and run python or ipython.

`activate klusta`

`ipython`

* import multi_klusta

`from moran_lab import multi_klusta`

if your data is in the rhd format run:
>`multi_klusta.turn_rhd_to_dat_full_directory(directory=???)`
>
>where directory is the path to the directory holding all the .rhd files. if directory is not given it will assume you are already in it.

if your data was broken up during recording and you need to merge two .dat containing directories into one run:
>`multi_klusta.merge_directories(first_dir,second_dir,out_dir,amp_letter="A")`
>
>where first dir is the first recorded files directory, second dir is the second recorded files directory, out_dir is the name you want for the new dir holding the full recording files and amp_letter can be "A"/"B"/"C"/"D" according to the amp used.
 
move the chan1.prb and amp-A/B/C/D.rar files into the directory with all .dat files. and extract the .rar file.
there are several amp-A.rar files under the extra_files directory in moran_lab:
1. amp-A.rar - unlimited clusters, 1s chunks
2. amp-A 3-10 clusters.rar - 3-10 clusters, 1s chunks
3. amp-A 3-10 clusters big chunks.rar - 3-10 clusters, 1m chunks

### we are finally ready for sorting

1. run `multi_klusta.run_klusta(start_val=0, stop_val=32, CAR=False, move_files=False)`
2. after automatic sorting has finished, run `multi_klusta.run_kwik_gui()` for manual sorting. each time you close a window it will move you to the next electrode.
> notice that you save (ctrl+s) before closing.