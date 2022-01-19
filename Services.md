# MongoDB

Ensure you have Docker Desktop installed and running (Windows/Mac) or have Docker installed and the daemon running (Linux), MongoDB can be run with:

`sce run -s mongo`

This will map MongoDB's data volume to the default path `SCE-CLI/mongo/data/db` directory. To override this option and use your own directory, do:

`sce run -s mongo --dbpath {your path}`