## Functionality available in v.1.5.2+

Use this functionality for export of the whole project, e.g. for archiving purposes you can use [[project export| Export Project]].
For export of single documents look for [[document export]]. 

## What is Project Export

In general Qualianon project consists of [[various folders|Project Structure]]. 
Only the essential information(folders) is exported in project export:
* [[anonymized|anonymized folder]]
* [[categories|categories folder]]
* [[identification|identification folder]]

These folders are essential, because they allow to generate the rest of folders like [[exports|exports folder]]. Edit-> New Export

Essential project folders are separated in 2 Zip archives during project export:

<img width="462" alt="image" src="https://github.com/user-attachments/assets/00f4b2f1-f5e2-46ba-b11b-f3a6615703e2" />

    - TestProject_anonymized.zip
        - anonymized
        - categories
    - TestProject_id.zip
        - identification

Project export in 2 Zips facilitates separate archival of anonymized and identification data.

Retrieval of additional data, not contained in [[anonymized folder]] , e.g. during export [[identification folder]] is impossible 
without the contents of [[identification folder]]. 

System folders (backup, trash) potentially containing not-anonymized data are not exported.  

## How to use Project Export

File-> Export Project 

<img width="222" alt="image" src="https://github.com/user-attachments/assets/43a964a6-3f0a-43fe-b022-8f6dfce1b6b2" />

Select folder where 2 Zips will be saved. The names of Zips are created automatically. 

<img width="786" alt="image" src="https://github.com/user-attachments/assets/8aee3a96-f363-4241-bdbc-ba6cfccc3662" />

## After Project Export
In case you want to get additional data from exported anonymized project, combine contents of 2 Zips in one folder:
Project folder:
- anonymized
- categories
- identification

<img width="203" alt="image" src="https://github.com/user-attachments/assets/e155ea35-ba63-4c53-b70c-bfd38954b813" />

Open the project folder in Qualianon "Open Project".

Now you can use the project as usual, e.g. create [[export documents|document export]]. 


