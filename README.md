![Header](https://capsule-render.vercel.app/api?type=rounded&height=300&color=29465B&section=header&reversal=false&text=ATMS-596-Capstone-Project&textBg=false&fontColor=F2F5F7&fontSize=55&fontAlign=50&fontAlignY=50&rotate=0&strokeWidth=0&descSize=20&descAlign=50&descAlignY=60)

## Project Overview
The overarching goal of this two-semester study is to investigate what meteorological conditions favor transported wildfire smoke reaching the surface and contributing to elevated PM2.5 concentrations in Illinois. 

The objective of this first semester is to evaluate whether regional boundary layer height (BLH) patterns are associated with elevated surface PM2.5 concentrations on days affected by transported wildfire smoke. By comparing days with widespread smoke aloft that do and do not coincide with elevated surface PM2.5 concentrations, this first phase of the study aims to identify regional BLH patterns that may influence the likelihood of surface air-quality impacts.

---

## Repository Contents

This repository includes the following workbooks:

### 00_Download_of_EPA_AirData_Using_AQS_API: 
This workbook provides a script to download raw PM2.5 monitoring data from US EPA's web server.

### 01_PM_Data_Processing: 
The purpose of this workbook is to import, clean, and process raw PM2.5 data, determine thresholds, and identify High Surface PM2.5 days. 

### 02_Smoke_Data_Processing: 
The purpose of this workbook is to import, clean, and process raw smoke plume data from NOAA, and identify Smoke Aloft days. 

### 03_Data_Analysis: 
This purpose of this workbook is to combine the processed PM2.5 and Smoke Plume datasets, and investigate example dates from each category (Smoke Aloft, High Surface PM2.5, and Smoke Aloft + High Surface PM2.5).

### 04_PYSPLIT: 
This workbook provides a script to systematically run NOAA's HYSPLIT software using the PySPLIT package. The purpose of this workbook is to investigate where the air masses came from on the example dates per each category.

### 05_SOM_Analysis: 
This workbook provides a script to import boundary layer data and use the MiniSom package to identify regional patterns in boundary layer height anomalies on Smoke Aloft Days. The purpose of this exercise is to use a self-organizing map (SOM) analysis to determine if any identified patterns correspond with the Smoke Aloft + High Surface PM2.5 category dates.
