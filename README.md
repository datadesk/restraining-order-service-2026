## About this repository

This repository contains the PDF files received by the Los Angeles Times in response to public records requests for service of restraining orders. 

The Times initially sent a detailed request to the Los Angeles Sheriff's Department which provides service for certain kinds of restraining orders for free. This service is recommended by the court and several locations have a service window near the courthouse. So, it is a convenient option that many use. However, in the course of the reporting, many sources shared frustrations about their inability to get deputies to serve respondents. 

The Times' analysis of this data informed the project [Unrestrained: Inside L.A. County’s system for issuing and enforcing restraining orders](https://www.latimes.com/california/story/2026-09-16/unrestrained-la-county-restraining-orders). 

## Using this repository

Clone the repository then install the required libraries.

```bash
git clone git@github.com:datadesk/restraining-order-service.git
```

```bash
pipenv install
```

## Extracting the data

The LASD service detail files are large PDF exports of a spreadsheet with each request on a row. Most pages include a clean text layer and can be easily extracted using pdfplumber. But about a third of the pages in each document are redacted and then saved as images without the detailed text layer. For these we used the [Gemini 3 Flash preview](https://aistudio.google.com/docs/models/gemini-3-flash-preview) model.

Visit [openrouter.ai](https://openrouter.ai/) to get an API key that can be used for hundreds of models. The cost to run the model against the LASD files was $8.37. 

Run the `extract-lasd-service-requests.ipynb` notebook to extract LASD data from the PDFs. Already extracted data files are in the `data/processed` folder saved as `lasd_service_requests.csv`.

## Analyzing the data

The `analyze-lasd-service-requests.ipynb` notebook does some light cleaning of inconsistent values as well as some grouping and summarizing by year, status, and branch. The grouped data is saved in the `data/processed` folder.

## Other counties

Data and notebooks that can be used for analysis of Orange County and San Diego County service requests are also included. The Alameda County and Sacramento County Sheriff's Departments provided overall counts by status, and they both documented a high number of open requests. The Times is following up with these agencies to better understand why so many requests remain open. 


The following counties said they did not have responsive data:
- The Kern County Sheriff's Office responded to say they received 1,358 TROs in 2025 but did not have a breakdown of status for each request. Anyone interested in pursuing further could try requesting individual records for each request rather than a grouped status summary. 
- The Riverside County Sheriff's Office said they do not have a method to filter through the calls for service to provide the status of each request and also cannot provide to total number of requests.
