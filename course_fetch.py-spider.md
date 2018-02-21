crawler/course_fetcher/spider/course_fetch.py does the following:

- extracts the department urls in http://www.boun.edu.tr/en-US/Content/Academic/Undergraduate_Catalogue.

- extracts all the lesson codes and name from the department url that is extracted in the previous step.

- downloads all uploaded pdf's and saves to the syllabi/ folder