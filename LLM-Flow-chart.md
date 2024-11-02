showcases the flow of our LLM application 
- Right now it is shows the general flow of the app 
- will be eventually add prompts and make this more precise to form a fully functional prompt eng flow chart
![flowhchart](https://github.com/user-attachments/assets/df5ad61f-d09a-4370-b9d9-e26bfa01f870)


Plan for Generating Risk assessment score 
- Once Summary is generated and validation check is passed 
- we will make LLLM generate the risk scores for the categories of Data collection, Data sharing and Security practices 
- we generate the scores above for at least 50 user agreements and set up our data and normalize it 
- after normalizing the data we run it through HDBSCAN clustering algorithm to cluster low, moderate and high risk user agreements into their respective clusters 
- we will run the HDBSCAN clustering algorithm every time a new user agreement is fed into the model, hence making our clustering algorithm better every time a new user agreement is passed in
