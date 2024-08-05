# 2024 NERSC Open Hackathon

The Hackathon is described [here](https://www.openhackathons.org/s/siteevent/a0C5e000008dWi2EAE/se000287).

## Zoom Meeting Link (for all dates):
https://us06web.zoom.us/j/81999469980?pwd=1nDlwyma78Pj7XMH6OE41JKvN6iTHM.1

Meeting ID: 819 9946 9980 // Passcode: 924348

## System Access: 

- Teams and mentors attending the event will be given access to the Perlmutter compute system during the duration of the Hackathon. Additional systems may also be made available, based on availability and interest.
- If you don’t have an account at NERSC please sign up for a training account here: https://iris.nersc.gov/train with training code dyrW. If your organization is not listed in the dropdown menu, select "NERSC".
- The training account will be active from August 6 to August 30, 2024. To log in: ssh [ntrain4@perlmutter-p1.nersc.gov](mailto:ntrain4@perlmutter-p1.nersc.gov)
- For more information visit:
https://docs.nersc.gov/getting-started
https://docs.nersc.gov/connect/
- If you have questions, please submit them in the Slack [#perlmutter-cluster-support](https://nerscopenhackathon.slack.com/archives/C07D4SWPXKR) channel.

## Timeline

- NERSC Open Hackathon Day 0 - Team/Mentor Meeting 10:30 AM PT:August 06, 2024

- NERSC Open Hackathon Day 1:August 13, 2024

- NERSC Open Hackathon Day 2:August 20, 2024

- NERSC Open Hackathon Day 3:August 21, 2024

- NERSC Open Hackathon Day 4:August 22, 2024

## AsterX Participants

- Hannah Ross (mentor)
- Mukul Dave (mentor)

- Steve Brandt
- Michail Chabanov
- Lorenzo Ennoggi
- Roland Haas
- Liwei Ji
- Jay Kalinani
- Lucas Timotheo Sanches 
- Erik Schnetter

## Communication channel:
### Slack Workspace
Please join the NERSC Open Hackathon workspace using the following link: 
https://join.slack.com/t/nerscopenhackathon/shared_invite/zt-2nwxpsmev-GhiLfxFVsJ86UmlVH6tStQ

After joining the workspace, please search for and join the #team-asterx channel.


## Compiling and running on Perlmutter

* Create ET folder in the home directory:

  ```
  cd ~/
  mkdir ET
  cd ET
  ```

* Download the code via the following commands:

  ```
  curl -kLO https://raw.githubusercontent.com/gridaphobe/CRL/master/GetComponents
  chmod a+x GetComponents
  ./GetComponents --root Cactus --parallel --no-shallow https://raw.githubusercontent.com/jaykalinani/AsterX/perlmutter/Docs/thornlist/asterx.th
  ```


* Simfactory files for Frontier are available in the folder: `Cactus/repos/AsterX/Docs/compile-notes/perlmutter`.

  - Copy `perlmutter-p1.ini` to `Cactus/simfactory/mdb/machines/.` 

  - Copy `perlmutter-p1.cfg` to `Cactus/simfactory/mdb/optionlists/.`

  - Copy `perlmutter-p1.run` to `Cactus/simfactory/mdb/runscripts/.`

  - Copy `perlmutter-p1.sub` to `Cactus/simfactory/mdb/submitscripts/.`

  - Copy `defs.local.ini` to `Cactus/simfactory/etc/.`, and edit user account details, source and base directory paths accordingly.

* Return to Cactus directory and compile using the following command:

  ```
  ./simfactory/bin/sim build -j32 <config_name> --thornlist=./thornlists/asterx.th --machine=perlmutter-p1
  ```

* Example command to create-submit a job for a shocktube test via simfactory

  ```
  ./simfactory/bin/sim submit B1 --parfile=./arrangements/AsterX/AsterX/test/Balsara1_shocktube.par --config=<config_name> --machine=frontier --allocation=m3374 --procs=1 --num-threads=1 --ppn-used=1 --queue=batch --walltime 00:01:00
  ```

* For a magnetized TOV test evolving spacetime, example submit command via simfactory

  ```
  ./simfactory/bin/sim submit magTOV_unigrid --parfile=./arrangements/AsterX/AsterX/par/magTOV_unigrid.par --config=<config_name> --machine=frontier --allocation=m3374 --procs=4 --num-threads=1 --ppn-used=4 --queue=batch --walltime 00:03:00
  ```

## Quick links

- AsterX Team introduction slides [here](https://docs.google.com/presentation/d/1Zy4hhFoBWTCQSKo5bgdlUE4DoOB1Z3hcCdF9VhEb6PA/edit?usp=sharing)

## Tasks 


## To-do list

