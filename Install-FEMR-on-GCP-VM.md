1. Click the "Create Enstance" button in the compute section of the GCP console: https://console.cloud.google.com/compute/instances?project=som-nero-nigam-starr (NOTE: If you need to download data from a bucket stored on `som-nero-phi-nigam-starr` you will want to create your VM on `som-nero-phi-nigam-starr` instead)

2. **Include your name in the name of the instance**

3. **Make sure to obtain 8 GB of RAM**. 

4. In the VM settings, there will be a "Boot disk" section.

5. Press "Change" in the "Boot disk" section.

6. Select the "Deep Learning on Linux" operating system.

7. Choose the version titled "Debian 11 based Deep Learning VM with CUDA 11 M109"

8. Give yourself enough hard drive space by adding Local SSD if you're going to be doing an extract on eg STARR-OMOP or Truven. See https://chat.openai.com/share/a26c2b84-9395-4675-8de4-1ff83ec05a88 for details.

9. Launch the instance. Note that if you get an error like `Invalid value for field 'resource.disks[0].initializeParams.diskType': ''. The URL is malformed.` you may need to retry creating the instance using the GCloud CLI. To get the exact command, go through the process above, but copy/paste the code using the "Equivalent Code" button in the upper right corner of the instance creation page.

10. SSH into the instance. The recommended approach is to install https://cloud.google.com/sdk/docs/install on your machine and then use `gcloud compute ssh`. To get the appropriate command, under the `Connect` column on the "VM Instances" page, click the arrow and select "View gcloud command". Make sure you're on Stanford's VPN.

11. Create a conda environment. `conda create -n femr python=3.10 -c conda-forge`

12. Activate the conda environment. `conda activate femr`

13. Copy the jax wheel to the instance. `gsutil cp gs://femr_jax_wheels/jaxlib-0.4.7+cuda11.cudnn86-cp310-cp310-manylinux2014_x86_64.whl .`

14. Install the jax wheel on the instance. `pip install jaxlib-0.4.7+cuda11.cudnn86-cp310-cp310-manylinux2014_x86_64.whl`

15. Install jax. `pip install "jax[cuda11_pip]==0.4.8"`

16. Install femr. `pip install "femr_cuda[models]"`

17. If you need to download a folder hosted in a GCP Bucket you can download that directly to the VM instance using the `gsutil cp` command e.g., `gsutil cp -r gs://truven_backup/TRUVEN_CDMv5/ .` NOTE: If you mounted an external SSD disk, be sure you have write permission. You can use e.g., `sudo chown [USERNAME]:[USERNAME] [MOUNTED_DIR]` where `MOUNTED_DIR` is the path indicated under the `Mounted on` column when you call `df -T -h`