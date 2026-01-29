# Create Hybrid Search With Vertex AI Vector Search  
  
## Overview:  
  
## Task:  
1.	Open the notebook in Vertex AI Workbench and choose the kernel.  
  
2.	Install packages, and configure the notebook for your project:  
* Use the Google Gen AI SDK to work with the text embeddings model through the Developer API and Vertex AI.   
* Install Python libraries and reference them throughout the lab.  
* Configure the notebook to have access to resources in your project, like the Cloud Storage bucket.  
  
3.	Prepare the dataset:  
Download the dataset .csv file.  
  
4.	Use Token-based Search:  
Train a vectorizer, a model that generates sparse embeddings from text and then apply it to the dataset.  
  
5.	Create an index endpoint:  
Create an index endpoint.  
  
6.	Create the hybrid query index and deploy it to the endpoint:  
Use the 'text-embedding-005' model to generate dense embeddings for your dataset items. Deploy the hybrid index to your endpoint.  
  
7.	Run the hybrid query:  
Create the HybridQuery object to encapsulate the sparse embedding of the query text, and then run the query.