- After checking that the HARP installation in your user account at ATOS / other system is correct, next step is producing a basic point verification for one of the test cases delivered by task 3.1 from WP5:
https://github.com/DEODE-NWP/WP53/wiki/Case-studies-associated-with-M330531 .

- First, select one of the case studies where at least a reference (exp1) and a test run with the deode prototype (exp2) for the period are already available. We will refer to every case studie by the combination "Region+Date" from the table in the link above. These instructions assume that you have access to the vfld files extracted from the forecasts ( they're produced by default in the Harmonie dev-46h1_deode prototype). Also to the vobs files , either the ones produced by the reference / prototype runs or the ones routinelly collected for verification of the operational model in your institution.

- Secondly, download the [svianaj/deode_harp_verification_scripts](https://github.com/svianaj/deode-verif-scripts) which have been adapted from [harphub/accord_verification_scripts](https://github.com/harphub/accord-verif-scripts). For a minimal modification of the existing scripts for your case, it is suggested to do it in a folder called "deode_verif" in your $PERM:

> 
> `cd $PERM; mkdir deode_verif; cd deode_verif; git clone https://github.com/svianaj/deode-verif-scripts.git`

- The command above will create the folder "deode-verif-scripts" and populate it with the scripts from the git repository. Again, the following folder structure at your $PERM directory is suggested for locating vfld and vobs for every "RegionDate" case study:

>     ↳ $PERM/user
>        ↳ deode_verif
>          ↳ deode-verif-scripts (This is where the harp scripts and configuration files are located)
>          ↳ cases
>             ↳RegionDate (This is where you put your vobs/vlfd files, and where the verification results will be stored
>                ↳ vobs
>                ↳ vfld
>                    ↳ exp1
>                    ↳ exp2

- Go to $PERM/deode_verif/deode-verif-scripts/ and substitute all paths in main.sh and scr/config_atos.yml with your paths, the example experiment names with the ones from your test case, the corresponding start_date and end_date, forecast lengths (fclen), frequency of observations in vobs (by_vobs_step), time between model runs (by_step), etc. Currently the script only works if there is at least 2 model runs (i.e. it might fail if start_date=end_date). If you just want to test that your harp installation works with the example in the script, you can keep vfld_path and vobs_path untouched in the script (but reproduce the folder structure above up to "RegionDate"). Currently in the script the case is "Spain20220502" which refers to a case of heavy thunderstorms in the gulf of Valencia. For testing this case, currently you can get the vfld/vobs files from /ec/res4/scratch/sp3c/deode_verif/cases/Spain20220503/

- Now you're ready to run the main verification script, main.sh. This script calls to 6 different R programs which each will complete a different step of the verification process, each with dedicated variable in main.sh which can be set to yes/no to activate/deactivate every step. This is because some steps need only to be run once (i.e. conversion of vobs to sql, etc). So one good idea (specially the first time) is to run main.sh 6 times activating each single step every time. This saves time when debugging if something goes wrong.
    1. Convert vobs to sql. Activate with RUN_VOBS2SQL=yes
    2. Convert vfld to sql. Activate with RUN_VFLD2SQL=yes
    3. Run point verification for variables defined in config/config_atos.R. Activate with RUN_POINT_VERF=yes
    4. Run complete verification set, figures, etc. Activate with RUN_POINT_VERF_LOCAL=yes
    5. Generate scorecards. They're stored as a .png file in the /output directory. Activate with SCORECARDS=yes
    6. Open shiny web page to inspect results. Activate with SHOW_WEB=yes ( See more nstructions in last paragraph).

- After running all steps, if everything went fine, you will have the following folders in your $PERM/deode_verif/cases/RegionDate folder:

>     ↳ $PERM/deode_verif/cases/RegionDate
>          ↳ FCTABLE where the vlfd conversions to sqlite are stored for every experiment
>          ↳ OBSTABLE where the vobs conversions to sqlite are stored for every experiment
>          ↳ output
>            ↳ verif_results. Where the .rds R data files with verification results created in step 3 are stored. These are used later to feed the interactive visualization web page.
>            ↳ start_date-end_date. Where a big number of .png figures with verification results created in step 4 are stored, including maps showing station bias, etc...which are not presented in the visualization web page.

- The last step is deploying the harp web page for inspection of the verification results using the shiny R package. You do this by setting SHOW_WEB=yes in main.sh and running. R will tell you something like this: "Listening on [http://127.0.0.1:3548]", where 3548 is the port number that you specified in main.sh. You can open a firefox window and type that address to connect to your harp's verification, but in ATOS you need to do an additional step to bridge from the atos computing host ( hpc-login, ad6-101, etc..) to the VDI host, i.e. you need to set up an ssh tunnel to this address from the Linux VDI. Open a terminal from the VDI window and type the following command, where you must substitute 3548 with the port number you used in main.sh, and ad6-101 by the  Atos host where you run R if it's different (i.e. it might be hpc-login or ecs-login):
 > ssh -L 3548:localhost:3548 ad6-101

- After opening the verification page, lookf for "Select Verification Directory" and navigate to "$PERM/deode_verif/cases/RegionDate/verif_results" to start visualizing your verification results.



 

 
![Screenshot from 2023-01-19 09-26-43](https://user-images.githubusercontent.com/89007398/213391762-61d8b7c7-3abd-43a9-955b-2df045c446ea.png)



