This guide is for installing and configuring Dataflow for Milestone 3 of the Final Project. 

From your GCP console:

**1. enable the Dataflow API** (APIs & Services -> Dataflow -> Enable Dataflow API) 

**2. create new service account** (IAM & admin -> Service accounts -> Create Service Account)
   * service account name: robot
   * role: Project -> Owner
   * check off furnish a private key with key type = JSON
   * download robot.json to your local machine

**3. create a Cloud Storage bucket** (Storage -> Browser -> Create Bucket)
   * name: team name with a unique suffix (bucket names must be unique across all regions)
   * upload robot.json to your bucket (from previous step)
   * create these folders in your bucket: staging, temp, output

**4. open Cloud Shell from the top-right-menu** (menu option called Active Google Cloud Shell) 
   * create a new file named config with the following 3 lines:<br/>
     `PROJECT=<project id>`<br/>
     `BUCKET=gs://<bucket name>`<br/>
     `GOOGLE_APPLICATION_CREDENTIALS=$BUCKET/robot.json`<br/>

     Note:<br/>
     `<project id>` = the ID of your Google Cloud project<br/>
     `<bucket name>` = the name of your bucket<br/>
   * save and close the file
   * run: `source config`

**5. install the apache beam and dataflow libraries**
   * run: `sudo pip install google-cloud-dataflow`

**6. test your Dataflow setup by running the Wordcount examples**
   * run the first wordcount example: `python -m apache_beam.examples.wordcount --output wordcount.out`
   * open wordcount.out and look at the contents
   * if the first wordcount example produced any errors in stdout, stop and debug. 
   * run the second wordcount example:<br/>
    `python -m apache_beam.examples.wordcount \`<br/>
     `--project $PROJECT \`<br/>
     `--runner DataflowRunner \`<br/>
     `--staging_location $BUCKET/staging \`<br/>
     `--temp_location $BUCKET/temp \`<br/>
     `--output $BUCKET/results/output`<br/> 
   * open your Dataflow console, find the job, and examine the output.
   * if both Wordcount jobs ran successfully, your Dataflow setup is complete. 

**Very important:** you'll need to re-run `sudo pip install google-cloud-dataflow` on each new Cloud Shell instance. The VM is ephemeral, the only thing that persists across sessions is your home directory. 