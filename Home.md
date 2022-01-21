# Welcome to the TransactionMgnt.

I created this project with the following frameworks and tech. 

* > Dotnet core 3.1
* > Postgres sql
* > Entity Framework 5.0.13
* > CsvHelper (27.2.1)
* > Odata (8.0.6)


## How to upload the csv file and how to call odata api

1. To upload the csv file, go to the "Upload Transaction" Menu. Browse your csv file and click "Upload" btn.
2. Get all transactions api =>  /odata/GetTransaction?$filter=TransactionId eq 'Invoice0000001'


### Notes
My project can't validate incorrect csv file and can't process xml files.