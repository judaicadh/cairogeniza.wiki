**Exporting the Data from Zooniverse**
1. After you log in to Zooniverse, click "lab" in the top bar. 
2. On the left-hand side, click "Data exports" from the vertical menu.
3. Request a new **workflow classification** sorting export. 
4. Note: if you have changed the workflow in any way, you will need to also request a workflow export. 
5. The data will come via email and may take 5-10 min depending on how much data you have. 

---

**Getting the Data into a CSV**
1. First clone this [repository](https://github.com/zooniverse/aggregation-for-caesar). This repository will allow you to easily manipulate your data into a csv and also aggregate the data.
2. Open terminal or a similar application 
3. Navigate to the repository you just cloned in your terminal

```
cd aggregation-for-caesar
```
4. Then use a command, like this:

```
extract_panoptes_csv.py scribes-of-the-cairo-geniza-classifications.csv scribes-of-the-cairo-geniza-workflows.csv 4712 --human  -o genizadata.csv
``` 

* scribes-of-the-cairo-geniza-classifications.csv - The classification data I downloaded
* scribes-of-the-cairo-geniza-workflows.csv - The workflow data I downloaded
* 4712 - The number 4712 is the workflow id number. The way you can find this is by going to the workflows tab in the vertical menu bar and clicking the workflow you wish to have your data correspond to. When you open that workflow, the URL will show the workflow id number at the end. The other way to find the workflow id, is immediately next to the title of the workflow is the workflow id. 
* Don't forget to look at the documentation with the repository referenced above for additional options that you can use with this command.

5. Once you have all these variables together, you can now run this script. Even with a lot of data, this step does not take a long time. You will find this data in the aggregation-for-caesar folder under two csv's, depending on how your workflow is structured. We asked people to use the point tool, as well as to answer questions, so we have one csv with all of the point data and one csv with all of the answer-to-question data. 

6. However, while these csv's can be useful, what can be more helpful is the aggregate data from each subject; essentially knowing the overall weight of how many people thought a subject was in Hebrew script v. Arabic script. 

---

**Aggregating the CSV**

1. In order to aggregate the csv's you just made, stay in the directory aggregation-for-caesar. If you close Terminal or another similar application, the command to get back to the directory is: 

```
cd aggregation-for-caesar
```

2. Then you use the command below, and **tweak it based on your own preferences** to aggregate each csv. The command below can take some time (1.5 hrs for a ~20mb csv) depending on how much data you have. 

*Question Data Aggregation*

```
reduce_panoptes_csv.py question_extractor_genizadata.csv -F first -k '{"eps": 5, "min_sample": 3}' -o questionreducer.csv’
```
*Point Data Aggregation (Does not work for other geometries in Zooniverse)* 

```
reduce_panoptes_csv.py point_extractor_genizadata.csv -F first -k '{"eps": 5, "min_sample": 3}' -o pointreducer.csv’
```

* question_extractor_genizadata.csv - The csv I created from the question and answer classifications (section above).
* point_extractor_genizadata.csv - The csv I created from the point data classifications (section above).
* questionreducer.csv - aggregated question and answer data from the question and answer classification csv
* pointreducer.csv - aggregated point data from the point classification csv