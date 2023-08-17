# Cron Jobs
Cronjob docs will go here

# Deployments
ArgoCD/Rancher docs will go here

# Restore Production Database
We use Argo Workflows to Restore a production database into a preview, or QA environment.

The Restore workflow will grab a list of database backups from s3, scale down the rmd deployment, restore the file into postgres, and then scale back up the deployment. 

*  https://argo.dev.k8s.libraries.psu.edu/workflow-templates
*  fill in your namespace (e.g researcher-metadata-qa for qa)
*  Choose the `restore-database` task
*  Click "Submit"
*  On the pop up dialog, choose "Submit"
*  Once the "Choose File" task shows up, click on it and choose "Resume"
*  Select your file from the Dropdown and click "OK"

https://github.com/psu-libraries/researcher-metadata/assets/3694886/b0177391-6dee-49a2-ad89-a3186f0bd347



