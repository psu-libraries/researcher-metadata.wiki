# Restore Production Database
We use Argo Workflows to Restore a production database into a preview, or QA environment.

The Restore workflow will grab a list of database backups from s3, scale down the rmd deployment, restore the file into postgres, and then scale back up the deployment. 

1.) https://argo.dev.k8s.libraries.psu.edu/workflow-templates
2.) fill in your namespace (e.g researcher-metadata-qa for qa)
3.) Choose the `restore-database` task
4.) Click "Submit"
5.) On the pop up dialog, choose "Submit"
6.) Once the "Choose File" task shows up, click on it and choose "Resume"
7.) Select your file from the Dropdown and click "OK"

https://github.com/psu-libraries/researcher-metadata/assets/3694886/b0177391-6dee-49a2-ad89-a3186f0bd347



