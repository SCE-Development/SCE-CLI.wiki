### How to Run MongoDB

Ensure you have Docker Desktop installed and running (Windows/Mac) or have Docker installed and the daemon running (Linux), MongoDB can be run with:

`py sce.py run -s mongo`

This will map MongoDB's data volume to the default path `SCE-CLI/mongo/data/db` directory. To override this option and use your own directory, do:

`py sce.py run -s mongo --dbpath {your path}`