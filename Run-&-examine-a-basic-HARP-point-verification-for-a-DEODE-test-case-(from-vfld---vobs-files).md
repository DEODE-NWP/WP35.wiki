After checking that the HARP installation in your user account at ATOS / other system is correct, next step is producing a basic point verification for one of the test cases delivered by task 3.1 from WP5:
https://github.com/DEODE-NWP/WP53/wiki/Case-studies-associated-with-M330531

- First, select one of the case studies where at least a reference (exp1) and a test run with the deode prototype (exp2) for the period are already available. We will refer to every case studie by the combination "Region+Date" from the table in the link above. These instructions assume that you have access to the vfld files extracted from the forecasts ( they're produced by default in the Harmonie dev-46h1_deode prototype). Also to the vobs files , either the ones produced by the reference / prototype runs or the ones routinelly collected for verification of the operational model in your institution.

- Secondly, download the [svianaj/deode_harp_verification_scripts](https://github.com/svianaj/deode-verif-scripts) which have been adapted from [harphub/accord_verification_scripts](https://github.com/harphub/accord-verif-scripts). For a minimal modification of the existing scripts for your case, it is suggested to do it in a folder called "deode_verif" in your $PERM:

> 
> `cd $PERM; mkdir deode_verif; cd deode_verif; git clone https://github.com/svianaj/deode-verif-scripts.git`

- The command above will create the "harp-verification-scripts" and populate it with the scripts from the git repository. Again, the following folder structure at your $PERM directory is suggested for locating vfld and vobs for every "RegionDate" case study:
> $PERM

>     ↳ deode_verif
>       ↳ harp-verif-scripts
>       ↳ cases
>         ↳RegionDate
>          ↳ vobs
>          ↳ vfld
>             ↳ exp1
>             ↳ exp2

- Go to $PERM/deode_verif/ and substitute all paths in main.sh and scr/config_atos.yml with your paths / experiment names, etc. If you just want to test 
 


