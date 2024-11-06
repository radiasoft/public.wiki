All employees are eligible for Sirepo Jupyter accounts that give them access to more storage and allow them to execute MPI jobs via [rsmpi](https://github.com/radiasoft/devops/wiki/rsmpi).

There are three Sirepo JupyterHub servers: [alpha](https://alpha.sirepo.com/jupyter), [beta](https://beta2.sirepo.com/jupyter), and [production](https://www.sirepo.com/jupyter). The software team always pushes software updates through this staging pipeline. You should do any of your work on [prod](https://www.sirepo.com/jupyter). The other stages may be wiped at any time.

### Docker Container

When you login, JupyterHub starts a personal Jupyter server, which has many pre-installed software packages. Most employees work inside Jupyter as their "IDE". 

The file structure of your Jupyter server requires care in using, because your Jupyter server is running inside a Docker container, which can be stopped and started at any time. The Docker image from which this container is started is updated weekly with new software. You are running as the user `vagrant` inside the container. This user's home directory is `/home/vagrant`, which contains the pre-installed in various directories such as `/home/vagrant/.pyenv` and `/home/vagrant/bin`. These are writable by you, but these directories disappear when your Jupyter server is restarted.

### Work Directories

Your server starts in `~/jupyter`, which is your work directory with a few TBs of storage. You are sharing this with all other users so you may be asked to reduce your consumption from time to time. This directory is backed up nightly, but it is not archived, that is, the backups are over-written daily. If you make a mistake, it's important to let the software team know right away so we can recover the file(s) from backups that day.

You also have a directory in `~/jupyter/StaffScratch/<username>`, which shows up as `StaffScratch` in your Jupyter file browser. This directory has +60TB of space, which you are sharing with other staff members. This directory is *not* backed up. If you delete something, it's gone forever. This is like the scratch directory on most supercomputers. It's large, and you should use it for simulation output. All your development work, e.g. Python notebooks and input scripts, should be stored in `~/jupyter`.

There are other shared directories such as `Public`, which have special purposes. We can create shared project directories if you need to restrict access. In general, we operate openly internally so everybody can see each other's `StaffScratch` directories, but only you can write yours.



