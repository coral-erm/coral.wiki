## Coral 1.2 Update Notes

The 1.2 update to the CORAL Resources module includes a number of enhancements:
* Added coverage to the resource record.
* Added an alternative URL to the resources record.
* Add subject terms to the resource record.
* Changed how the related products are displayed for the resource.
* Added defaultsort to the configuration.ini. If used this changes the default sort order for the resources. Example: defaultsort=\"TRIM(LEADING 'THE ' FROM UPPER(R.titleText)) asc\"

This upgrade will connect to MySQL and run the CORAL Resources structure changes. No changes to the configuration file are required.

Database structure changes include:
* Create subjects tables: GeneralSubject, DetailedSubject, GeneralDetailSubjectLink, and ResourceSubject. (subjects are configurable in the admin)
* Add coverageText, resourceAltURL columns to the Resource table.

For the manual install refer to manual_upgrade_1_2.txt in the /install/ directory

## Coral 1.2 Upgrade:
These steps need to be performed if your current CORAL version is below 1.2. A quick way to check is to add a new resource and look for the Alt URL field.

![image](https://github.com/user-attachments/assets/4643158a-b482-483e-a820-1d8e2a101105)

If you do not see this field then your version is below 1.2 and should be upgraded. This document will focus on the steps required to upgrade a Coral install that is NOT hooked directly into GitHub and requires manually downloading the updated files and copying them over to the web server. If your install is checked out from GitHub directly you should be able to do a git pull and receive the updated files. Also, this document is meant as a general
guideline. Coral can be setup mutiple ways and on mutiple servers. The steps here cover only the simpleset of installs where everything is on one box. So your process may be a bit different but the general process will be the same.

*When performing upgrades your configuration file (/admin/configuration.ini) should always be backed up first so that when you check out the new code you are sure to not overwrite it.

### Step 1 – Get the new files
Download current .zip of project: https://github.com/ndlibersa/resources/archive/master.zip

![image](https://github.com/user-attachments/assets/b929d21c-6d60-43c3-9011-a543de13c50b)

This will give you a .zip file that contains the complete code for the resources module.

You can choose to download and save for later or download and open the file. For this document we will go ahead and open the file since we are planning to just copy all the files over to the coral resources web server.

![image](https://github.com/user-attachments/assets/9f136ca2-3c01-4d25-a5f1-2d34c6748a5b)

Once the .zip file is open drill down to the contents of the resources-master folder. This is where all the files for the resources module exist.

![image](https://github.com/user-attachments/assets/fd6a2244-90ec-47da-84d1-fd88645387c3)

Here we see the complete list of files that makeup the Coral resources module. We are going to select all the files and then copy them over to the Coral resources web server.

![image](https://github.com/user-attachments/assets/1f3d261f-f648-4cd7-981a-4677e1e8bbf0)

Find your webserver document root where the Coral resources module lives and paste the files you copied previously.

![image](https://github.com/user-attachments/assets/f65d77dc-7db7-48e1-b48e-1fffc8cb258f)

You will get prompted that you are overwriting the existing folders.

![image](https://github.com/user-attachments/assets/e76772fa-6cac-4881-b901-f3cf4af87092)

Say YES this will cause all the newer folders to be merged with the existing ones.

![image](https://github.com/user-attachments/assets/e2804964-c2f9-479a-85f1-4da4b972b069)

Tell it to copy and replace this will cause all the files to overwrite the existing ones and add any files that previously didn’t exist.

Verify your configuration file (/admin/configuration.ini) did not get overwritten or deleted. At this point your
resources files should be updated. After performing upgrade, be sure to remove your /install/ directory.
Now you must run the web updater to make the database changes needed.

### Step 2 – Run the web update:
For the web install, go to /install/update.php and follow the instructions on the screen.

![image](https://github.com/user-attachments/assets/641b16b3-5844-4f7b-9276-d38d225d9fbb)

It will detect that your coral needs to be upgraded. This is because your database table schema is outdated. All this script will do is update the tables with the needed schema changes.

![image](https://github.com/user-attachments/assets/0afddafc-9110-4abb-9631-771056396002)

Clicking on the Run Update 1.2 button will affect the changes to your schema.

Upon completion of the update you should now be able to check by trying to add a new resource and look for the Alt
URL field.

![image](https://github.com/user-attachments/assets/ddb60327-98f9-4e83-9ab7-950dac69a5f2)

![image](https://github.com/user-attachments/assets/881fee66-f5eb-4dd0-b021-4de560aa97d6)


## Notes:
Some of the issues people have seen are:

Losing the (/admin/configuration.ini) file. This could be caused by actually deleting your existing Coral resources module and putting the new files in place. The new files should be copied over the existing Coral resources. This will ensure that all files currently in your Coral installation will still be there and only the newer ones will be overwritten.

After upgrade changes did not appear on the web interface. This could be caused by the browser cache. Quite a few javascript changes were made and at times the local browser will not detect these changes and download a fresh copy.