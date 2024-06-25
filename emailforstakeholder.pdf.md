# Subject: Data Modelling and Analysis for Fetch Rewards 
I hope this message finds you well. I've conducted a detailed data modeling and analysis exercise as part of our ongoing efforts to enhance the Fetch Rewards system. This analysis focuses on the relationships between brand names and receipt rewards, specifically aiming to compare various metrics for receipts with different reward statuses.
## Overview of the project:
Let’s See the Data Transformation Cycle Diagram

![image](https://github.com/DatanerdJ/Fetch_OA/assets/173595988/ca809008-c91d-4cdb-8fb1-44e04dc175f4)
 
From the diagram, we can see, the data was initially generated in Json structure, then we transformed the data into a Python to perform the Exploratory Data analysis and performed the queries in my SQL.

Currently, data is structured in JSON format across three main files: brands, receipts, and users. Due to the inherent complexity of analyzing data directly from JSON, I propose creating a data warehouse to organize this data into tables. This approach will facilitate easier and faster generation of reports and analytics. Please refer to the attached data model diagram for your review. Feel free to message me with any questions.

## Clarifications and Concerns:
## JSON Files:
**Brand-Receipt Mapping**: Currently, there's no direct link between brands and receipts in the JSON files, except for the `cpg_id` (rewards product partner ID) stored in the receipts file's item list. Can we establish a mapping between these two tables to directly associate the brand of an item scanned in receipts?

**Brand Code Consistency**: I noticed discrepancies where the `brandCode` in the receipts item list does not match the `brandCode` in the Brands table. Are these discrepancies intentional, or should we work towards aligning them for consistency?
## Data Quality Issues:
**Missing Values**: There are numerous columns in the data with missing or null values. These columns need further investigation to determine their relevance for current and future analyses. If critical, we should devise methods to populate these missing values.  

**Duplicate Records**: About half of the entries in the Users table appear to be duplicated. I recommend removing these duplicate rows before inserting data into the data warehouse to maintain data integrity.

**Receipt Status Distribution**: There are no receipts with 'Accepted' status in the dataset, and other receipt statuses are unevenly distributed. This imbalance could pose challenges for future analytics and predictive modeling. Collecting more data is advisable to address these quality issues.

## Other Considerations:
**Receipt Item Lists**:Currently, each receipt stores its item list within its own data structure. To streamline processing, could we separate this information into a different JSON file?
Overall, resolving these issues will pave the way for implementing a robust data warehouse system that serves as the cornerstone for our analytics efforts.

**Integration of Brand Details**:
Incorporating detailed brand information will enhance analysis quality and accuracy, leading to better insights and informed decision-making.

**Optimizing Query Performance**:
Overall, resolving these issues will pave the way for implementing a robust data warehouse system that serves as the cornerstone for our analytics efforts.

## Anticipated Challenges:
**Scaling and Performance**: As we refine our datasets and integrate more complex analyses, maintaining performance and scalability in production environments will be crucial. Implementing more efficient data processing pipelines and considering cloud-based solutions for data storage and computation could be vital steps. I would love to discuss these points further and schedule a time to dive deeper into these observations. 
Thank you for your time and attention to these matters. I look forward to your guidance and any further questions you may have.

