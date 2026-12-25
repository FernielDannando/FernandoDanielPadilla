# DataDash Studio | Spreadsheet Analytics

**Project type:** local analytics prototype  
**Status:** tested prototype; commercial distribution has not launched.

## Goal

Give users a lightweight way to explore CSV and Excel data, identify quality issues and produce useful summaries without relying on a hosted data-processing service.

## Features

- CSV/XLSX import, filters and a searchable data explorer.
- Numerical and categorical summaries and visualizations.
- Missing-value, duplicate and IQR outlier reports.
- CSV export of filtered data and quality results.
- Exploratory linear regression with evaluation metrics.

## Implementation

A FastAPI/Python backend using pandas, NumPy, scikit-learn and OpenPyXL; a native HTML/CSS/JavaScript interface. The tested demo uses synthetic sales records. No external API key is required at runtime.

The project includes automated backend tests and local usage documentation. It was developed as an AI-assisted prototype; it is not intended as a production financial decision or prediction system without additional validation.

## Repository

This is a public portfolio overview only. The distributable source code and commercial package remain private.
