OCC PI Dr. Becki Beadling developed and manages a high performance computing system at TU that includes a **compute server** and a high capacity **TrueNAS storage system** for long term data storage. We will refer to these as compute and storage - in short, compute is where the calculations occur while storage is used for long term archival storage where datasets and model output can be retrieved.

Compute is a Lenovo system running Linux Ubuntu 22.04.5 with 14.4 TB of local storage configured with RAID 5 and 768 Gb RAM. Storage is a TrueNAS storage system with 828 TB raw storage capacity (570.2 TB usable). These two systems are located in TU’s Science Education and Research Center’s (SERC) climate controlled server room.

Each student is provided with a unique account on the compute that can be accessed via SSH (secure shell protocol): 
`ssh tuid@cstocean.tu.temple.edu`

### Accessing datasets on the server

We have two locations on the server where datasets are stored that are upstream from your personal home directory (`/home/tuid`: **/pachamama** and **/backup**. These can be navigated to in the command line with the `cd` command and the path to the directory. See the flowchart below to understand where your directory is in relation to these two storage locations. 


<img width="1099" alt="diagram" src="https://github.com/user-attachments/assets/7756636d-504c-4ce6-9809-0c986243f88a">
