This repository contains the data for my term paper in the course “Digital Humanities Research Methods” (4DH410) at Linnaeus University in 2026.

The workflow for the term paper began with data collection using the Wikidata Query Service, followed by data cleaning with OpenRefine and analysis with QGIS and Gephi. In addition, Google Colab was used to edit CSV files.

The “Data Collection” folder contains the SPARQL query and the raw data set, which was returned as a CSV file.

The “Data Cleaning” folder contains the latest version of the cleaned CSV file as well as the OpenRefine history.

The “Analysis” folder contains the layer files from QGIS as well as the edge table with Japanese prefecture names created there. It also contains the Google Colab notebook for prefecture translation, the English edge table created there, and a CSV file providing information about authors who were born and died in the same prefecture. It also contains the Gephi project and the node table with the metrics generated there. Finally, it contains the second Colab notebook for role assignment and, as a result, the final node table for network visualization.

The “Figures” folder contains the screenshots, the maps and the graph included in this term paper.

The SPARQL query was run on November 4, 2026. Since Wikidata is constantly being edited, the same query may yield different results today.

The GIS file containing the administrative boundaries is not included here. It was downloaded from the National Land Numerical Information (Kokudo Sūchi Jōhō) of the Japanese Ministry of Land, Infrastructure, Transport and Tourism (MLIT), dataset N03, version 2024-01-01.
https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N03-2024.html

The data from Wikidata is licensed under the CC0 1.0 license. All other data in this repository is licensed under CC BY 4.0.
