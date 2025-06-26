Suitelets that offer a convenient interface for normally inconvenient or tedious
operation.

# Next &gt;&gt; Mass PDF Utility

A utility for mass-downloading PDF renders for transactions.

## Location

Script ID: `customscript_next_mass_pdf_render_sl`  
Deployment ID: `customdeploy_next_mass_pdf_render_sl`

## Prerequisites

One or more Transaction Saved Searches which should appear in the application
should be created, named in the format
**"[MASS PDF] &lt;your chosen name&gt;"**. The application searches for
transaction searches with that prefix only &mdash; searches may not be added
through any other means.

## Usage Steps

1. Select 1-5 searches
2. (Optional) Input your desired file cabinet folder path for render storage
3. (Optional) Select your desired number of PDFs to be saved to each downloaded .ZIP archive
4. Click the "GO!" submit button
5. View the search result preview and render queue to ensure the expected data was retrieved
6. Click the "Render to FC" OR the "Download" button. "Render to FC" renders the PDFs and saves them to the file cabinet only, while "Download" both renders the PDFs and downloads them

Renders occur asynchronously via a Map/Reduce script; exiting the Suitelet will
not terminate rendering. Exercise caution that the mass render you request is
the one you want.

A maximum of 10000 (ten thousand) PDFs will be rendered per request. Take care
that your PC does not go to sleep during long-lived download-renders, as
unexpected client behavior may arise (the server will not be affected).

***
